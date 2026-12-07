---
title: SMS Voting
author: Ivan Willig
date: 2026-12-07
description: The SMS voting work since the 16 November playtest — what shipped, what is in flight, with pull requests and tasks.
---

# What the playtest found

- We ran the playtest on 16 November.
- Replies crossed several Inngest invocations and arrived seconds late. Testers reported it as silence.
- App-dev reply latency: p50 9.0 s, p95 14.1 s. Only ~200 ms of it was compute.
- The JOIN step had to go — [task](https://app.asana.com/1/1108348036672214/project/1215095416548883/task/1220618005883957)
- The reply copy confused voters — [task](https://app.asana.com/1/1108348036672214/project/1215095416548883/task/1220572889365502)

# What shipped since {.dark}

# Auto join

- A stranger's first text creates a confirmed account at once. No JOIN, no confirmation step.
- The welcome carries the Terms of Service and the STOP wording. Consent is stamped at creation.
- A first text that was a command re-enters the pipeline and gets its answer.
- [#2603](https://github.com/oneprojectorg/common/pull/2603) — [task](https://app.asana.com/1/1108348036672214/project/1215095416548883/task/1220618005883957)

```plantuml
@startuml
actor Member
participant "Twilio webhook" as W
participant "Signup handler" as U
participant "Command pipeline" as C
Member -> W : first text ("VOTE")
W -> U : sms/inbound.received
U -> U : create confirmed account\nstamp consent
U -> Member : welcome (Terms + STOP)
U -> C : replay the first text
C -> Member : VOTE answer
@enduml
```

# Where the reply time went

- Each `step.run` boundary is one Inngest re-invocation: ~150 ms scheduler tick, seconds on a cold start. Reply latency is (steps + 1) × that cost — [#2857](https://github.com/oneprojectorg/common/pull/2857)
- Each feature-flag check paid one PostHog round trip, up to 3 s on a stall — [#2785](https://github.com/oneprojectorg/common/pull/2785)
- Ballot mutations ran sequential database roundtrips at ~58 ms each — [#2787](https://github.com/oneprojectorg/common/pull/2787)
- The webhook awaited up to four sequential PostHog flushes, each capped at 1 s — [#2932](https://github.com/oneprojectorg/common/pull/2932)

# The latency fixes

- Read the SMS flags through the shared cache: one PostHog read per minute serves all traffic — [#2785](https://github.com/oneprojectorg/common/pull/2785)
- Batch the ballot mutations' reads and writes — [#2787](https://github.com/oneprojectorg/common/pull/2787)
- Fold the ballot scope and draft reads: ~120–180 ms off every mutation and summary — [#2883](https://github.com/oneprojectorg/common/pull/2883)
- Cut every command to 2–3 Inngest step boundaries — [#2857](https://github.com/oneprojectorg/common/pull/2857)
- Answer read-only commands from the webhook: 2–8 ms of compute against the pipeline's ~550 ms floor — [#2858](https://github.com/oneprojectorg/common/pull/2858)
- Acknowledge a slow command at once: "Just a moment..." — [#2788](https://github.com/oneprojectorg/common/pull/2788)
- [task](https://app.asana.com/1/1108348036672214/project/1213315744811204/task/1221038260965873)

# The two reply paths

```plantuml
@startuml
participant Twilio
participant "Webhook (apps/api)" as W
participant "Inngest pipeline" as I
Twilio -> W : SHOW / LIST / INFO ...
W -> W : prepareSmsCommand\ncomposeSmsCommandReply
W --> Twilio : TwiML reply, no event
Twilio -> W : pick / VOTE / SUBMIT
W --> Twilio : "Just a moment..."
W -> I : sms/inbound.received
I -> Twilio : real reply
@enduml
```

- Both paths share the same composers, so they send identical copy.
- The pipeline stays the fallback: kill switch off, no prepared data, any sync-path error.

# Measured

- Signed Twilio webhook requests against a local instance, 30 samples per run. Webhook response ms, p50/p95.
- From the open deferred-analytics-flush PR — [#2932](https://github.com/oneprojectorg/common/pull/2932)

| Dataset | Command | baseline (dev) | this PR |
| --- | --- | --- | --- |
| 8 proposals | SHOW | 388 / 566 | 21 / 28 |
| 1,008 proposals, 20k voters | SHOW | 379 / 565 | 23 / 31 |
| 10,008 proposals, 20k voters | SHOW | 385 / 560 | 34 / 47 |
| 10,008 proposals, 20k voters | INFO | 383 / 578 | 22 / 30 |
| 100,008 proposals, 30k voters | SHOW | 422 / 613 | 71 / 77 |
| 100,008 proposals, 30k voters | INFO | 387 / 568 | 23 / 42 |

- The baseline is flat at every size: the ~380 ms was PostHog round-trips.

# Copy fixes from playtest feedback

- Decision names appear bare, not quoted — [#2835](https://github.com/oneprojectorg/common/pull/2835)
- Every reply says number, not code — [#2836](https://github.com/oneprojectorg/common/pull/2836)
- Every browse page says how to pick — [#2837](https://github.com/oneprojectorg/common/pull/2837)
- The pick reply repeats the PROPOSALS hint — [#2838](https://github.com/oneprojectorg/common/pull/2838)
- The submit confirmation congratulates the voter — [#2839](https://github.com/oneprojectorg/common/pull/2839)
- An unrecognized text is acknowledged, and the help fits the line's context — [#2840](https://github.com/oneprojectorg/common/pull/2840)
- [task](https://app.asana.com/1/1108348036672214/project/1215095416548883/task/1220572889365502)

# Analytics

- One PostHog event per SMS pipeline stage, from the webhook and the Inngest functions.
- An unknown sender is an HMAC pseudonym, aliased to the account at signup. A raw phone number never reaches PostHog.
- Without the HMAC secret the capture fails closed: the event is dropped.
- The PostHog dashboard is part 2 of the task.
- [#2852](https://github.com/oneprojectorg/common/pull/2852) — [task](https://app.asana.com/1/1108348036672214/project/1215095416548883/task/1221109805133799)

# Abuse controls

- The webhook replies only while the sender's budget holds: 100 messages per number per hour, the same numbers the pipeline limiter uses.
- Over budget, the webhook goes quiet and the pipeline's own limiter drops the excess.
- Admin number blocking stays open.
- [#2882](https://github.com/oneprojectorg/common/pull/2882) — [task](https://app.asana.com/1/1108348036672214/project/1215095416548883/task/1220525484520921)

# From the concurrency review — open

- Key the pipeline throttle per sender, not one shared bucket — [#2950](https://github.com/oneprojectorg/common/pull/2950) — [task](https://app.asana.com/1/1108348036672214/project/1215095416548883/task/1221224228924070)
- Give the pipeline rate limit headroom over the webhook budget — [#2951](https://github.com/oneprojectorg/common/pull/2951) — [task](https://app.asana.com/1/1108348036672214/project/1215095416548883/task/1221224228942466)
- Do not forward a consumed confirmation code as a command — [#2952](https://github.com/oneprojectorg/common/pull/2952) — [task](https://app.asana.com/1/1108348036672214/project/1215095416548883/task/1221224228942338)
- Record the pipeline's ordering and single-writer invariants — [#2953](https://github.com/oneprojectorg/common/pull/2953) — [task](https://app.asana.com/1/1108348036672214/project/1215095416548883/task/1221221671145586)

# In flight {.dark}

# Language selection

- The signup welcome offers a numbered language menu. One digit picks the language.
- [#2845](https://github.com/oneprojectorg/common/pull/2845) — draft
- A one-digit reply is a language choice every time, and a bare LANGUAGE keyword re-sends the menu.
- [#2861](https://github.com/oneprojectorg/common/pull/2861) — draft — [task](https://app.asana.com/0/1215095416548883/1221099678102474)

# The voting assistant

- ADR 0023 proposes channel-agnostic conversation storage: `conversations`, typed `conversation_items`, an `sms_messages` transport log. Review of the PR is the decision meeting — [#2639](https://github.com/oneprojectorg/common/pull/2639) — [task](https://app.asana.com/1/1108348036672214/project/1215095416548883/task/1220686869650183)
- The assistant is rebuilt on that storage. It replays the last ten stored turns, and every run persists its messages, tool calls and answer — [#2652](https://github.com/oneprojectorg/common/pull/2652)
- A local REPL runs the exact SMS `ask` sequence without the SMS stack — [#2654](https://github.com/oneprojectorg/common/pull/2654)

```bash
pnpm w:workflows assistant:cli \
  --email ivan@oneproject.org --decision sms-voting-test
```

# Demo: the whole flow

Text each line in order.

1. Any first text — auto join: a confirmed account, a welcome with the Terms and STOP.
2. `SHOW` — the decisions you belong to.
3. `VOTE` — start voter registration; the system asks for your address.
4. `90 W Broad St, Columbus, OH 43215` — City Hall; resolves to District 7.
5. `AGREE` — affirm the attestation; the reply confirms your budget.
6. `PROPOSALS` — the first page of your district ballot; `MORE` — the next page.
7. `INFO <number>` — one proposal's title, cost, and summary.
8. Text a proposal's number — adds it to your ballot.
9. `LIST` — your draft in rank order, with the unspent amount.
10. `DONE` — review the full ballot.
11. `SUBMIT` — cast it.

# Demo: query the state

- Shows how far the test phone number got: signup, registration, draft, cast ballot.
- No row means the number is fully reset; a null column means that step has not happened.

```sql
SELECT
  au.id        AS auth_user_id,
  u.profile_id,
  e.enrolled_at,
  d.id         AS draft_id,
  s.id         AS submission_id
FROM auth.users au
LEFT JOIN users u ON u.auth_user_id = au.id
LEFT JOIN decision_voter_enrolments e ON e.profile_id = u.profile_id
LEFT JOIN decisions_vote_drafts d ON d.profile_id = u.profile_id
LEFT JOIN decisions_vote_submissions s ON s.submitted_by_profile_id = u.profile_id
WHERE au.phone = '1<your 10 digits>';
```

# Demo: reset

- Removes the test phone number's account and ballot data so the flow starts over.
- Run against staging before each demo run.

```sql
-- 1. Delete the personal profile.
DELETE FROM profiles
WHERE id = (
  SELECT u.profile_id
  FROM users u
  JOIN auth.users au ON au.id = u.auth_user_id
  WHERE au.phone = '1<your 10 digits>'
);

-- 2. Delete the auth account.
DELETE FROM auth.users
WHERE phone = '1<your 10 digits>';
```
