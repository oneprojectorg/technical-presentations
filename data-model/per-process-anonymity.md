---
title: "Per-Process Anonymity: The Schema"
author: Ivan Willig
date: 2026-12-10
description: How one boolean on profile_users makes anonymity a per-decision choice, and what reads and writes it.
---

<style>
.columns { display: flex; gap: 2rem; align-items: flex-start; }
.columns .column { min-width: 0; }
</style>

# The problem

Today anonymity is a property of the account.

- One person makes one choice, and it applies to every decision process.
- A steward runs "Participatory Budget 2026" under their own name.
- The same person wants to join "Neighborhood Safety Fund" as "Participant 1".
- The account flag cannot hold both choices.

Stack: [#2817](https://github.com/oneprojectorg/common/pull/2817) (schema) →
[#2427](https://github.com/oneprojectorg/common/pull/2427) (readers and writers) →
[#3044](https://github.com/oneprojectorg/common/pull/3044) (admin setting)

::: handout
Open on the steward. Everyone in the room has seen a steward who also
participates somewhere else. The account flag forces one answer for both.
:::

# Per-process anonymity {.dark}

# What it is

The anonymity choice is a column on the member's `profile_users` row for the
decision's own profile.

- `profile_users` already joins a user to a profile.
- Each decision process instance has its own profile.
- So the row for (user, decision profile) is the natural place for a
  per-process choice.

# Where the choice lives

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<changed>> #D7EBEF
  BorderColor<<changed>> #387582
  FontColor<<changed>> #142426
  AttributeFontColor<<changed>> #142426
  BackgroundColor<<existing>> #FAFBFB
  BorderColor<<existing>> #DEE0E1
  FontColor<<existing>> #9AA3AF
  AttributeFontColor<<existing>> #AAB0B1
}

entity "profile_users" as pu <<changed>> {
  * id : uuid <<PK>>
  --
  * auth_user_id : uuid <<FK>>
  * profile_id : uuid <<FK>>
  name : varchar(256)
  email : varchar
  * is_owner : bool
  * **is_anonymous : bool  (NEW, default false)**
}

entity "auth.users" as au <<existing>> {
  * id : uuid <<PK>>
  --
  * is_anonymous : bool  (unclaimed visitor)
}

entity "profiles" as p <<existing>> {
  * id : uuid <<PK>>
  --
  * type : individual | org | decision | ...
}

entity "decision_process_instances" as dpi <<existing>> {
  * id : uuid <<PK>>
  --
  profile_id : uuid <<FK>>
  * instance_data : jsonb
}

entity "profileUser_to_access_roles" as roles <<existing>> {
  * profile_user_id : uuid <<FK>>
  * access_role_id : uuid <<FK>>
}

entity "profile_user_permissions_on_access_zones" as perms <<existing>> {
  * profile_user_id : uuid <<FK>>
  * access_zone_id : uuid <<FK>>
  * permission : int
}

au ||--o{ pu : member
p ||--o{ pu : of profile
dpi |o--|| p : its own profile
pu ||--o{ roles : grants
pu ||--o{ perms : grants
@enduml
```

# The migration

```sql
ALTER TABLE "profile_users"
  ADD COLUMN "is_anonymous" boolean DEFAULT false NOT NULL;
```

- One column. The constant default makes the change metadata-only in
  PostgreSQL 11 and later, so the table is not rewritten.
- There is no backfill. Every existing row becomes named.
- No account-level state carries into membership rows. A member makes the
  choice per process in the visibility step.
- The signup trigger does not change.

::: handout
Someone will ask about existing anonymous visitors. They stay anonymous
through `auth.users.is_anonymous` until they claim the account and choose.
:::

# Two flags, two meanings

| Column | Scope | Set by | Means |
|---|---|---|---|
| `auth.users.is_anonymous` | the account | Supabase anonymous sign-in | an unclaimed visitor, anonymous everywhere |
| `profile_users.is_anonymous` | one profile | `decision.setProcessVisibility` | a claimed member, anonymous in this process only |

A proposal author is anonymous when **either** flag is true.

# What a row holds

| auth_user_id | profile_id | is_anonymous | name | email |
|---|---|---|---|---|
| `a1…` (Jordan) | budget-2026 | false | Jordan Rivera | jordan@example.org |
| `a1…` (Jordan) | safety-fund | true | Participant 1 | NULL |
| `b2…` (Sam) | safety-fund | true | Participant 2 | NULL |

- An anonymous row holds the pseudonym in `name` and no `email`.
- `email` is NULL because member listings search and sort by it.
- A member can hold several rows on one profile (creator, invite, visibility).
  The write flips all of them together.

# Minting "Participant N"

:::: {.columns}

::: {.column style="flex: 1 1 55%"}

```sql
begin;

-- Serialize concurrent choices on one process.
select id
from decision_process_instances
where id = $1
for update;

select coalesce(max(
  (regexp_match(name, '^Participant (\d{1,9})$'))[1]::int
), 0) as top
from profile_users
where profile_id = $2
  and is_anonymous = true;

-- name = 'Participant ' || (top + 1)
commit;
```

:::

::: {.column style="flex: 1 1 45%"}

```json
{
  "$1": "9e8d7c6b-5a49-4382-b716-05f4e3d2c1b0",
  "$2": "2b3c4d5e-6f70-4a81-92b3-c4d5e6f70819"
}
```

- The writer mints from the rows in use. There is no counter column.
- The instance row lock stops two joins from taking the same number.
- The number is a display label, not an identifier. A member who shows
  their name frees it, and a later mint can reuse it.

:::

::::

# Reading authors in one query

```sql
select auth_user_id, is_anonymous, name
from profile_users
where profile_id = $1
  and auth_user_id = any($2);
```

```json
{
  "$1": "2b3c4d5e-6f70-4a81-92b3-c4d5e6f70819",
  "$2": ["a1f0…", "b2e1…", "c3d2…"]
}
```

- `getProcessMembershipIndex` runs this once per page of proposals.
- When a member has several rows, the anonymous row wins.
- `encodeProposalAuthor` then replaces the name with the pseudonym and clears
  the slug, avatar, bio, email and website.

# Visibility-only rows

A reader who chooses "Stay anonymous" gets a row with **no role and no zone
permission**. That row records a choice. It must not grant membership.

```sql
-- listCurrentPhaseRoles: only rows that carry a grant count
join profile_users pu
  on pu.profile_id = dpi.profile_id
 and pu.auth_user_id = $1
 and (
   exists (select 1 from "profileUser_to_access_roles" r
           where r.profile_user_id = pu.id)
   or
   exists (select 1 from profile_user_permissions_on_access_zones z
           where z.profile_user_id = pu.id)
 )
```

::: handout
Without this filter, any reader of a public process could choose "Stay
anonymous" and get the open phase's permissions, for example a vote. The
review of #2427 found this, and the fix is on the branch with a router test.
:::

# The admin setting

[#3044](https://github.com/oneprojectorg/common/pull/3044) makes the choice
opt-in per process. The setting lives in the instance's existing JSON. It
needs no migration.

```json
{
  "config": {
    "allowAnonymousParticipation": true
  }
}
```

- A missing value means off, so existing processes do not offer anonymity.
- "Stay anonymous" is refused when the setting is off.
- "Show my name" is always allowed, so a member can leave anonymity after the
  admin turns the setting off.

# Open questions

| Question | Options |
|---|---|
| The signup trigger names unclaimed visitors "Participant N" from a global sequence. A minted number can match one. | Count those names in the mint, or store the number in its own column |
| `phasePeople` reads `users.email` for every member, so admins see the email behind a pseudonym. `listProfileUsers` hides it. | Hide it there too, or decide that admins may see it |
| Comments still show the author's real profile. | Extend the redaction to comments, or accept it for now |

# What to do next

Review [#2817](https://github.com/oneprojectorg/common/pull/2817), the schema
change. It is one column with no backfill, and it is safe to merge first.

Then review #2427 and #3044 in stack order, and decide the open questions.
