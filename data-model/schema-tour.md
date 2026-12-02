---
title: PostgreSQL Schema Tour
author: Ivan Willig
date: 2026-12-02
description: The Postgres data model, one section per slide, as entity diagrams, with a table index up front.
---

# The sections

| Section | Table | Holds |
| --- | --- | --- |
| Identity | `auth.users` | one Supabase account per sign-in identity, email or phone |
| | `auth.sessions` | Supabase sessions; a read-only mirror |
| | `users` | app-level settings and the current-profile pointer |
| | `profile_users` | one person's membership in one profile |
| | `organization_users` | one person's membership in one organization |
| Profiles | `profiles` | the shared entity: org, individual, decision, proposal, phase |
| | `individuals` | the fields unique to individual profiles |
| | `organizations` | the fields unique to organization profiles |
| | `links` | an organization's outbound links |
| | `projects` | an organization's projects |
| Access control | `access_roles` | a named role, global or scoped to a profile |
| | `access_zones` | a named permission area of the app |
| | `access_role_permissions_on_access_zones` | the CRUD bitfield per role and zone |
| | `profileUser_to_access_roles` | the roles granted to a profile member |
| | `organizationUser_to_access_roles` | the roles granted to an org member |
| Invites & connections | `profile_invites` | pending invitations, by email, carrying a role |
| | `profile_requests` | requests from one profile to join another |
| | `profile_relationships` | follows and likes between profiles |
| | `organization_relationships` | org-to-org relationships |
| Decision processes | `decision_processes` | the reusable process template |
| | `decision_process_instances` | one running decision: state, budget, phase dates |
| | `decision_process_phases` | the instance's ordered phases |
| | `decision_process_transitions` | the scheduled state changes |
| Proposals | `decision_proposals` | one proposal and its template-shaped data |
| | `decision_proposal_history` | every past version of a proposal row |
| | `decision_proposal_relationships` | merged / developed edges between proposals |
| | `decision_categories` | proposal → taxonomy term |
| Proposal review | `decision_proposal_review_assignments` | a reviewer's queue row per proposal and phase |
| | `decision_proposal_reviews` | the rubric evaluation for one assignment |
| | `decision_proposal_review_requests` | revision requests and the author's responses |
| | `decision_category_reviewers` | which reviewer covers which category |
| Voting | `decisions_vote_drafts` | a voter's ballot in progress |
| | `decisions_vote_draft_proposals` | the proposals on that draft, ranked |
| | `decisions_vote_submissions` | one final ballot per voter |
| | `decisions_vote_proposals` | the proposals on that ballot, ranked |
| Results & transitions | `decision_process_results` | one tally run and its outcome |
| | `decision_process_result_selections` | the proposals the tally selected |
| | `decision_transition_history` | what transition happened, when, by whom |
| | `decision_transition_proposals` | the exact proposal versions a transition carried |
| SMS participation | `decision_phone_numbers` | the decision's inbound SMS / WhatsApp line |
| | `decision_chat_sessions` | one SMS conversation per participant |
| | `decision_voter_enrolments` | who may vote, with an optional district |
| Forms & surveys | `decision_form_schemas` | proposal templates per instance, as JSON Schema |
| | `custom_forms` | a reusable form attached to a profile |
| | `custom_form_submissions` | one submission of a custom form |
| | `decision_process_survey_responses` | anonymous survey answers |
| | `decision_process_survey_submitters` | who answered, kept apart from the answers |
| Posts & reactions | `posts` | posts, comments, and replies, one thread tree |
| | `post_reactions` | one reaction per person, post, and type |
| | `posts_to_profiles` | the profile feeds a post appears in |
| | `posts_to_organizations` | the organization feeds a post appears in |
| Attachments & storage | `storage.buckets` | Supabase storage buckets |
| | `storage.objects` | Supabase storage objects; every stored file |
| | `attachments` | file metadata over a storage object |
| | `decision_proposal_attachments` | the attachments on a proposal |
| Resources | `resources` | a shared link or document |
| | `resource_collections` | a named set of resources |
| | `resource_collection_items` | the resources in a collection, ordered |
| | `resource_collection_profiles` | the profiles a collection is shown on |
| Taxonomies | `taxonomies` | a named vocabulary |
| | `taxonomyTerms` | the vocabulary's terms, as a tree |
| | `organizations_terms` | organization → term |
| | `individuals_terms` | individual → term |
| | `organizations_strategies` | organization → strategy term |
| Geography | `locations` | a Google place with a point geometry |
| | `profiles_locations` | profile → location |
| | `organizations_where_we_work` | where an organization works |
| | `decision_boundaries` | named district polygons per decision |
| Moderation | `moderation_flags` | one open flag per item, with its review state |
| | `moderation_submissions` | per-task provider submissions and verdicts |
| Platform | `allowList` | the emails allowed to sign in; optional auto-join org |
| | `modules` | the feature modules |
| | `profile_modules` | the modules enabled per profile |
| | `content_translations` | cached translations, keyed by content and locale |

# Identity

```plantuml
!include src/identity.plantuml
```

# Profiles

```plantuml
!include src/profiles.plantuml
```

# Access control

```plantuml
!include src/access-control.plantuml
```

# Invites & connections

```plantuml
!include src/invites-connections.plantuml
```

# Decision processes

```plantuml
!include src/decision-processes.plantuml
```

# Proposals

```plantuml
!include src/proposals.plantuml
```

# Proposal review

```plantuml
!include src/proposal-review.plantuml
```

# Voting

```plantuml
!include src/voting.plantuml
```

# Results & transitions

```plantuml
!include src/results-transitions.plantuml
```

# SMS participation

```plantuml
!include src/sms-participation.plantuml
```

# Forms & surveys

```plantuml
!include src/forms-surveys.plantuml
```

# Posts & reactions

```plantuml
!include src/posts-reactions.plantuml
```

# Attachments & storage

```plantuml
!include src/attachments-storage.plantuml
```

# Resources

```plantuml
!include src/resources.plantuml
```

# Taxonomies

```plantuml
!include src/taxonomies.plantuml
```

# Geography

```plantuml
!include src/geography.plantuml
```

# Moderation

```plantuml
!include src/moderation.plantuml
```

# Platform

```plantuml
!include src/platform.plantuml
```
