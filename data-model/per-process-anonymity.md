---
title: "Per-Process Anonymity: The Schema"
author: Ivan Willig
date: 2026-12-11
description: How the process_pseudonyms table makes anonymity a per-decision choice, and what reads and writes it.
---

<style>
.columns { display: flex; gap: 2rem; align-items: flex-start; }
.columns .column { min-width: 0; }
</style>

# The problem

Today anonymity is a property of the account.

- One person makes one choice, and it applies to every decision process.
- A steward runs "Participatory Budget 2026" under their own name.
- The same person wants to join "Neighborhood Safety Fund" as a participant
  number.
- The account flag cannot hold both choices.

Stack: [#2817](https://github.com/oneprojectorg/common/pull/2817) (schema) →
[#2427](https://github.com/oneprojectorg/common/pull/2427) (readers and writers) →
[#3044](https://github.com/oneprojectorg/common/pull/3044) (admin setting) →
[#3089](https://github.com/oneprojectorg/common/pull/3089) (engagement replay) →
[#3090](https://github.com/oneprojectorg/common/pull/3090) (hide unclaimed accounts) →
[#3091](https://github.com/oneprojectorg/common/pull/3091) (refactor)

::: handout
Open on the steward. Everyone in the room has seen a steward who also
participates somewhere else. The account flag forces one answer for both.
:::

# Per-process anonymity {.dark}

# What it is

The choice is a row in a new table, `process_pseudonyms`: one row per
decision and account.

- Each decision process instance has its own profile.
- The row joins that profile to one `auth.users` account.
- The row holds the participant number and whether the person is anonymous
  in that process.
- `profile_users` does not change. A choice grants no membership and no
  permission.

# Where the choice lives

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
left to right direction
skinparam class {
  BackgroundColor<<new>> #D7EBEF
  BorderColor<<new>> #387582
  FontColor<<new>> #142426
  AttributeFontColor<<new>> #142426
  BackgroundColor<<existing>> #FAFBFB
  BorderColor<<existing>> #DEE0E1
  FontColor<<existing>> #9AA3AF
  AttributeFontColor<<existing>> #AAB0B1
}

entity "process_pseudonyms" as pp <<new>> {
  * id : uuid <<PK>>
  --
  * profile_id : uuid <<FK, cascade>>
  * auth_user_id : uuid <<FK, cascade>>
  * number : int
  * is_anonymous : bool  (default true)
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

au ||--o{ pp : chooses
p ||--o{ pp : in process
dpi |o--|| p : its own profile
@enduml
```

# The migration

```sql
CREATE TABLE IF NOT EXISTS "process_pseudonyms" (
  "id" uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  "profile_id" uuid NOT NULL,
  "auth_user_id" uuid NOT NULL,
  "number" integer NOT NULL,
  "is_anonymous" boolean DEFAULT true NOT NULL,
  -- created_at, updated_at, deleted_at: timestamptz
  CONSTRAINT "process_pseudonyms_profile_auth_user_unique"
    UNIQUE ("profile_id", "auth_user_id"),
  CONSTRAINT "process_pseudonyms_profile_number_unique"
    UNIQUE ("profile_id", "number")
);
ALTER TABLE "process_pseudonyms" ENABLE ROW LEVEL SECURITY;
-- FKs to profiles(id) and auth.users(id), ON DELETE CASCADE
-- One policy: "service-role", FOR ALL TO service_role
```

A new table with no backfill. Only the service role reads or writes it.

::: handout
Every statement is idempotent, so the migration can run again safely.
Someone will ask about existing anonymous visitors. They stay anonymous
through `auth.users.is_anonymous` until they claim the account and choose.
:::

# Two flags, two meanings

| Column | Scope | Set by | Means |
|---|---|---|---|
| `auth.users.is_anonymous` | the account | Supabase anonymous sign-in | an unclaimed visitor, anonymous everywhere |
| `process_pseudonyms.is_anonymous` | one decision | `decision.setProcessVisibility` | a claimed member, anonymous in this process only |

A proposal author is anonymous when **either** flag is true
(`isAnonymousAuthor`).

# What a row holds

| auth_user_id | profile_id | number | is_anonymous |
|---|---|---|---|
| `a1…` (Jordan) | safety-fund | 4821 | true |
| `a1…` (Jordan) | budget-2026 | 317 | false |
| `b2…` (Sam) | safety-fund | 90553 | true |

- Jordan shows as "Participant 4821" in the safety fund and by name in the
  budget.
- A member who chooses "Show my name" keeps the row, with
  `is_anonymous = false`.
- The number stays with the member. A later "Stay anonymous" gets the same
  number back.
- No row means the member never chose. They show by name.

# Assigning a number

:::: {.columns}

::: {.column style="flex: 1 1 55%"}

```sql
-- 1. Reuse the member's number.
update process_pseudonyms
set is_anonymous = true
where profile_id = $1 and auth_user_id = $2
returning number;

-- 2. Otherwise insert a random number.
insert into process_pseudonyms
  (profile_id, auth_user_id, number, is_anonymous)
values ($1, $2, $3, true)
on conflict do nothing
returning number;
```

:::

::: {.column style="flex: 1 1 45%"}

```json
{
  "$1": "2b3c4d5e-…",
  "$2": "a1f0c2d3-…",
  "$3": 4821
}
```

- `$3` comes from `randomInt(100, 100_000)` in `node:crypto`.
- A taken number hits the unique constraint, and the insert returns no row.
  The writer tries again, up to 10 times.
- The number does not show the join order or the size of the process.

:::

::::

# Reading authors in one query

```sql
select auth_user_id, number
from process_pseudonyms
where profile_id = $1
  and auth_user_id = any($2)
  and is_anonymous = true;
```

```json
{
  "$1": "2b3c4d5e-6f70-4a81-92b3-c4d5e6f70819",
  "$2": ["a1f0…", "b2e1…", "c3d2…"]
}
```

- `getProcessPseudonymIndex` runs this once per page of proposals and
  returns a map from account to number.
- `encodeProposalAuthor` then replaces the name with the number and clears
  the slug, avatar, bio, email and website.
- Proposal lists, proposal pages, reviews and revision requests all read
  through it.

# Member lists

`listProfileUsers` and `getProfileUserWithRelations` apply the same rows to
members of a decision profile.

```sql
-- isNotPseudonymousMember: a name or email search skips anonymous members
not exists (
  select 1 from process_pseudonyms pp
  where pp.profile_id = profile_users.profile_id
    and pp.auth_user_id = profile_users.auth_user_id
    and pp.is_anonymous
)
```

- `applyMemberPseudonyms` reads the numbers for a page of members in one
  query.
- An anonymous member comes back with no name, email, bio or profile, and
  with `participantNumber` set.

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
- An unclaimed visitor cannot choose "Show my name". They claim the account
  first.

# Unclaimed accounts stay hidden

[#3090](https://github.com/oneprojectorg/common/pull/3090) adds no table. It
filters on `auth.users.is_anonymous` through `users.auth_user_id`.

| Read | Rule |
|---|---|
| `getProfile` | 404 for an unclaimed account's profile, except to its owner |
| `listProfiles` | `not exists` an unclaimed account on the profile |
| `searchProfiles` | `is_anonymous is not true` on the joined account |

::: handout
A visitor who clicks Like gets an anonymous account and a profile named
"Participant N" from the signup trigger. Before #3090 that profile showed up
in search and on its own page.
:::

# Engagement replay

[#3089](https://github.com/oneprojectorg/common/pull/3089) adds no schema.
The pending action lives in the browser until the account exists.

- The redirect after the claim carries `resume=like:<proposal id>` or
  `resume=follow:<proposal id>`.
- A proof in `sessionStorage` must match the same action and page, and
  expires after 30 minutes.
- On the proposal page the app runs the Like or Follow as the claimed
  account. The normal relationship tables store it.

# Open questions

| Question | Options |
|---|---|
| The signup trigger names unclaimed visitors "Participant N" from a global sequence. After the claim the person sees that name, while others see their process number. | Show the process number to its owner, or rename the trigger's label |
| `phasePeople` reads `users.email` for every member, so admins see the email behind a number. `listProfileUsers` hides it. | Hide it there too, or decide that admins may see it |
| Comments still show the author's profile, not the process number. | Extend the redaction to comments, or accept it for now |

# What to do next

Review [#2817](https://github.com/oneprojectorg/common/pull/2817), the schema
change. It adds one table with no backfill, and it is safe to merge first.

Then review #2427 through #3091 in stack order, and decide the open
questions.
