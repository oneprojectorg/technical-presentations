---
title: PG Schema Tour
author: Ivan Willig
date: 2026-12-02
description: The whole Postgres data model, one subsystem per slide, as entity diagrams.
---

# The whole schema

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
hide members
hide stereotype
left to right direction
skinparam packageStyle rectangle
skinparam class {
  BackgroundColor #D7EBEF
  BorderColor #387582
  FontColor #142426
}
skinparam package {
  FontColor #142426
  BorderColor #387582
}

package "Identity" {
  entity "auth.users" as auth_users
  entity "auth.sessions" as auth_sessions
  entity "users" as users
  entity "profile_users" as profile_users
  entity "organization_users" as organization_users
  entity "allowList" as allow_list
}

package "Profiles" {
  entity "profiles" as profiles
  entity "individuals" as individuals
  entity "organizations" as organizations
  entity "links" as links
  entity "projects" as projects
}

package "Access control" {
  entity "access_roles" as access_roles
  entity "access_zones" as access_zones
  entity "access_role_permissions_on_access_zones" as arpoaz
  entity "profileUser_to_access_roles" as pu_roles
  entity "organizationUser_to_access_roles" as ou_roles
  entity "profile_invites" as profile_invites
  entity "profile_requests" as profile_requests
}

package "Social graph" {
  entity "profile_relationships" as profile_relationships
  entity "organization_relationships" as organization_relationships
  entity "posts" as posts
  entity "post_reactions" as post_reactions
  entity "posts_to_profiles" as posts_to_profiles
  entity "posts_to_organizations" as posts_to_organizations
}

package "Decision processes" {
  entity "decision_processes" as decision_processes
  entity "decision_process_instances" as process_instances
  entity "decision_process_phases" as process_phases
  entity "decision_process_transitions" as process_transitions
  entity "decision_transition_history" as transition_history
  entity "decision_transition_proposals" as transition_proposals
}

package "Proposals" {
  entity "decision_proposals" as proposals
  entity "decision_proposal_history" as proposal_history
  entity "decision_proposal_relationships" as proposal_relationships
  entity "decision_categories" as decision_categories
  entity "decision_proposal_attachments" as proposal_attachments
}

package "Review" {
  entity "decision_proposal_review_assignments" as review_assignments
  entity "decision_proposal_reviews" as proposal_reviews
  entity "decision_proposal_review_requests" as review_requests
  entity "decision_category_reviewers" as category_reviewers
}

package "Voting" {
  entity "decision_voter_enrolments" as voter_enrolments
  entity "decisions_vote_drafts" as vote_drafts
  entity "decisions_vote_draft_proposals" as vote_draft_proposals
  entity "decisions_vote_submissions" as vote_submissions
  entity "decisions_vote_proposals" as vote_proposals
  entity "decision_process_results" as process_results
  entity "decision_process_result_selections" as result_selections
}

package "SMS" {
  entity "decision_phone_numbers" as phone_numbers
  entity "decision_chat_sessions" as chat_sessions
}

package "Forms & surveys" {
  entity "decision_form_schemas" as form_schemas
  entity "custom_forms" as custom_forms
  entity "custom_form_submissions" as custom_form_submissions
  entity "decision_process_survey_responses" as survey_responses
  entity "decision_process_survey_submitters" as survey_submitters
}

package "Files" {
  entity "storage.buckets" as buckets
  entity "storage.objects" as storage_objects
  entity "attachments" as attachments
  entity "resources" as resources
  entity "resource_collections" as resource_collections
  entity "resource_collection_items" as collection_items
  entity "resource_collection_profiles" as collection_profiles
}

package "Metadata" {
  entity "taxonomies" as taxonomies
  entity "taxonomyTerms" as taxonomy_terms
  entity "organizations_terms" as organizations_terms
  entity "individuals_terms" as individuals_terms
  entity "organizations_strategies" as organizations_strategies
  entity "locations" as locations
  entity "profiles_locations" as profiles_locations
  entity "organizations_where_we_work" as where_we_work
  entity "decision_boundaries" as decision_boundaries
  entity "content_translations" as content_translations
}

package "Platform" {
  entity "moderation_flags" as moderation_flags
  entity "moderation_submissions" as moderation_submissions
  entity "modules" as modules
  entity "profile_modules" as profile_modules
}

users }o--|| auth_users
profile_users }o--|| auth_users
users }o--o| profiles
profile_users }o--|| profiles
organization_users }o--|| organizations
organizations ||--|| profiles
individuals ||--|| profiles
pu_roles }o--|| profile_users
profile_invites }o--|| profiles
posts }o--o| profiles
process_instances }o--o| profiles
proposals }o--|| process_instances
review_assignments }o--|| proposals
vote_submissions }o--|| process_instances
vote_proposals }o--|| proposals
chat_sessions }o--|| process_instances
form_schemas }o--|| process_instances
custom_forms }o--|| profiles
attachments }o--|| storage_objects
proposal_attachments }o--|| attachments
profiles_locations }o--|| profiles
organizations_terms }o--|| taxonomy_terms
profile_modules }o--|| profiles
moderation_flags .. proposals
@enduml
```

# Identity

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "auth.users (Supabase)" as auth_users <<focus>> {
  * id : uuid <<PK>>
  --
  email : varchar
  phone : text <<unique>>
  email_confirmed_at : timestamptz
  phone_confirmed_at : timestamptz
  last_sign_in_at : timestamptz
  * is_anonymous : bool
}

entity "users" as users <<focus>> {
  * id : uuid <<PK>>
  --
  * auth_user_id : uuid <<FK, cascade>>
  username : varchar
  name : varchar
  email : varchar <<unique>>
  about : text
  title : varchar
  avatar_image_id : uuid <<FK storage.objects>>
  last_org_id : uuid <<FK, set null>>
  profile_id : uuid <<FK, set null>>
  current_profile_id : uuid <<FK, set null>>
  tos : bool
  privacy : bool
  tos_accepted_on : timestamptz
  privacy_accepted_on : timestamptz
  onboarded_at : timestamptz
  notification_preferences : jsonb
}

entity "profile_users" as profile_users <<focus>> {
  * id : uuid <<PK>>
  --
  * auth_user_id : uuid <<FK, cascade>>
  name : varchar
  email : varchar
  about : text
  * is_owner : bool
  * profile_id : uuid <<FK, cascade>>
}

entity "organization_users" as organization_users <<focus>> {
  * id : uuid <<PK>>
  --
  * auth_user_id : uuid <<FK, cascade>>
  name : varchar
  * email : varchar
  about : text
  * organization_id : uuid <<FK, cascade>>
}

entity "auth.sessions" as auth_sessions <<context>>
entity "profiles" as profiles <<context>>
entity "organizations" as organizations <<context>>
entity "storage.objects" as storage_objects <<context>>
entity "allowList" as allow_list <<context>>

auth_users ||--o| users : one app user
auth_users ||--o{ profile_users : memberships
auth_users ||--o{ organization_users : memberships
auth_users ||--o{ auth_sessions
users }o--o| profiles : profile / current profile
users }o--o| organizations : last org
users }o--o| storage_objects : avatar
profile_users }o--|| profiles : member of
organization_users }o--|| organizations : member of
allow_list }o--o| organizations : login gate
@enduml
```

# Profiles

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "profiles" as profiles <<focus>> {
  * id : uuid <<PK>>
  --
  * entity_type : org | individual |\n    proposal | decision | phase
  * name : varchar
  * slug : varchar <<unique>>
  bio : text
  mission : text
  email : varchar
  phone : varchar
  website : varchar
  address, city, state, postal_code
  header_image_id : uuid <<FK storage.objects>>
  avatar_image_id : uuid <<FK storage.objects>>
  * search : tsvector <<generated>>
}

entity "individuals" as individuals <<focus>> {
  * id : uuid <<PK>>
  --
  * profile_id : uuid <<FK, cascade>>
  pronouns : varchar
}

entity "organizations" as organizations <<focus>> {
  * id : uuid <<PK>>
  --
  * profile_id : uuid <<FK, cascade>>
  domain : varchar
  is_verified : bool
  network_organization : bool
  is_offering_funds : bool
  is_receiving_funds : bool
  accepting_applications : bool
  * org_type : nonprofit | forprofit |\n    government | other
}

entity "users" as users <<context>>
entity "profile_users" as profile_users <<context>>
entity "decision_process_instances" as process_instances <<context>>
entity "decision_proposals" as proposals <<context>>
entity "posts" as posts <<context>>
entity "storage.objects" as storage_objects <<context>>
entity "links" as links <<context>>
entity "projects" as projects <<context>>

profiles ||--o| individuals : individual profile
profiles ||--o| organizations : org profile
profiles ||--o| process_instances : decision profile
profiles ||--o{ proposals : proposal profile
profiles ||--o{ posts : authors
profiles }o--o| storage_objects : avatar, header
profiles ||--o{ profile_users : members
users }o--o| profiles : current profile
organizations ||--o{ links
organizations ||--o{ projects
@enduml
```

# Access control

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "access_roles" as access_roles <<focus>> {
  * id : uuid <<PK>>
  --
  * name : varchar
  description : varchar
  profile_id : uuid <<FK, cascade>>\n    null = global role
  --
  unique (name, profile_id)
}

entity "access_zones" as access_zones <<focus>> {
  * id : uuid <<PK>>
  --
  * name : varchar <<unique>>
  description : varchar
}

entity "access_role_permissions_on_access_zones" as arpoaz <<focus>> {
  * id : uuid <<PK>>
  --
  * access_role_id : uuid <<FK, cascade>>
  * access_zone_id : uuid <<FK, cascade>>
  * permission : int\n    bitfield C=8 R=4 U=2 D=1
  profile_id : uuid <<FK, cascade>>\n    null = global, set = override
  --
  unique (role, zone, profile)
}

entity "profileUser_to_access_roles" as pu_roles <<focus>> {
  * profile_user_id : uuid <<PK, FK, cascade>>
  * access_role_id : uuid <<PK, FK, cascade>>
}

entity "organizationUser_to_access_roles" as ou_roles <<context>>
entity "profile_users" as profile_users <<context>>
entity "organization_users" as organization_users <<context>>
entity "profiles" as profiles <<context>>
entity "profile_invites" as profile_invites <<context>>

access_roles ||--o{ arpoaz : permissions
access_zones ||--o{ arpoaz : per zone
access_roles ||--o{ pu_roles : granted
access_roles ||--o{ ou_roles : granted
access_roles }o--o| profiles : scoped to
arpoaz }o--o| profiles : override for
pu_roles }o--|| profile_users
ou_roles }o--|| organization_users
profile_invites }o--|| access_roles : invites with role
@enduml
```

# Invites & connections

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "profile_invites" as profile_invites <<focus>> {
  * id : uuid <<PK>>
  --
  * email : varchar
  * profile_id : uuid <<FK, cascade>>
  * profile_entity_type : entity_type\n    denormalized
  * access_role_id : uuid <<FK, cascade>>
  invitee_profile_id : uuid <<FK, set null>>
  * invited_by : uuid <<FK, cascade>>
  message : text
  notified_at : timestamptz
  accepted_on : timestamptz\n    null = pending
  --
  unique (email, profile) where pending
}

entity "profile_requests" as profile_requests <<focus>> {
  * id : uuid <<PK>>
  --
  * request_profile_id : uuid <<FK, cascade>>
  * target_profile_id : uuid <<FK, cascade>>
  * status : pending | approved | rejected
  --
  unique (request, target)
}

entity "profile_relationships" as profile_relationships <<focus>> {
  * id : uuid <<PK>>
  --
  * source_profile_id : uuid <<FK, cascade>>
  * target_profile_id : uuid <<FK, cascade>>
  * relationship_type : following | likes
  pending : bool
  metadata : jsonb
  --
  unique (source, target, type)
}

entity "organization_relationships" as organization_relationships <<focus>> {
  * id : uuid <<PK>>
  --
  * source_organization_id : uuid <<FK, cascade>>
  * target_organization_id : uuid <<FK, cascade>>
  * relationship_type : varchar
  pending : bool
  metadata : jsonb
  --
  unique (source, target, type)
}

entity "profiles" as profiles <<context>>
entity "organizations" as organizations <<context>>
entity "access_roles" as access_roles <<context>>

profile_invites }o--|| profiles : to join
profile_invites }o--|| access_roles : with role
profile_invites }o--o| profiles : invitee
profile_requests }o--|| profiles : requester
profile_requests }o--|| profiles : target
profile_relationships }o--|| profiles : source
profile_relationships }o--|| profiles : target
organization_relationships }o--|| organizations : source
organization_relationships }o--|| organizations : target
@enduml
```

# Decision processes

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "decision_processes" as decision_processes <<focus>> {
  * id : uuid <<PK>>
  --
  * name : varchar
  description : text
  * process_schema : jsonb\n    phases, config, proposal template
  * created_by_profile_id : uuid <<FK, cascade>>
}

entity "decision_process_instances" as process_instances <<focus>> {
  * id : uuid <<PK>>
  --
  process_id : uuid <<FK, set null>>
  * name : varchar
  description : text
  * instance_data : jsonb\n    budget, field values, phase dates
  current_state_id : varchar
  * owner_profile_id : uuid <<FK, cascade>>
  steward_profile_id : uuid <<FK, set null>>
  profile_id : uuid <<FK, cascade>>
  status : draft | published |\n    completed | cancelled
  * next_short_code : int
  * search : tsvector <<generated>>
}

entity "decision_process_phases" as process_phases <<focus>> {
  * id : uuid <<PK>>
  --
  * process_instance_id : uuid <<FK, cascade>>
  * sort_order : int
  * profile_id : uuid <<FK, cascade>>
  * data : jsonb
}

entity "decision_process_transitions" as process_transitions <<focus>> {
  * id : uuid <<PK>>
  --
  * process_instance_id : uuid <<FK, cascade>>
  from_state_id : varchar
  * to_state_id : varchar
  from_phase_id : uuid <<FK, set null>>
  to_phase_id : uuid <<FK, set null>>
  * scheduled_date : timestamptz
  completed_at : timestamptz
}

entity "profiles" as profiles <<context>>
entity "decision_proposals" as proposals <<context>>
entity "decision_transition_history" as transition_history <<context>>
entity "decisions_vote_submissions" as vote_submissions <<context>>

decision_processes ||--o{ process_instances : template for
process_instances }o--|| profiles : owner, steward
process_instances ||--o| profiles : own profile
process_instances ||--o{ process_phases : phases
process_phases }o--|| profiles : own profile
process_instances ||--o{ process_transitions : scheduled
process_transitions }o--o| process_phases : from / to
process_instances ||--o{ proposals
process_instances ||--o{ transition_history
process_instances ||--o{ vote_submissions
@enduml
```

# Proposals

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "decision_proposals" as proposals <<focus>> {
  * id : uuid <<PK>>
  --
  * process_instance_id : uuid <<FK, cascade>>
  * proposal_data : jsonb
  status : draft | submitted | shortlisted |\n    under_review | approved | rejected |\n    duplicate | selected
  * visibility : visible | hidden
  * submitted_by_profile_id : uuid <<FK, cascade>>
  * profile_id : uuid <<FK, cascade>>
  last_edited_by_profile_id : uuid <<FK>>
  short_code : int
  form_schema_id : uuid <<FK, restrict>>
  deleted_at : timestamptz
  moderation_detached_at : timestamptz
  --
  unique (process_instance_id, id)
  unique (process_instance_id, short_code)
}

entity "decision_proposal_history" as proposal_history <<focus>> {
  * history_id : uuid <<PK>>
  --
  * id : uuid — the proposal
  ... every proposal column ...
  * valid_during : tstzrange
  * history_created_at : timestamptz
  --
  unique (process, id, history_id)
}

entity "decision_proposal_relationships" as proposal_relationships <<focus>> {
  * id : uuid <<PK>>
  --
  * process_instance_id : uuid
  * source_proposal_id : uuid
  * target_proposal_id : uuid
  * relationship_type : merged | developed
  note : text
  deleted_at : timestamptz
  --
  <<FK (process, source) → proposals>>
  <<FK (process, target) → proposals>>
  check source <> target
  unique (source, target, type) live
  unique (process, source) live merged
}

entity "decision_categories" as decision_categories <<focus>> {
  * proposal_id : uuid <<PK, FK, cascade>>
  * taxonomy_term_id : uuid <<PK, FK, cascade>>
}

entity "decision_process_instances" as process_instances <<context>>
entity "profiles" as profiles <<context>>
entity "decision_form_schemas" as form_schemas <<context>>
entity "taxonomyTerms" as taxonomy_terms <<context>>
entity "decision_proposal_attachments" as proposal_attachments <<context>>
entity "decision_proposal_review_assignments" as review_assignments <<context>>
entity "decisions_vote_proposals" as vote_proposals <<context>>

proposals }o--|| process_instances
proposals }o--|| profiles : submitted by
proposals ||--|| profiles : own profile
proposals }o--o| form_schemas : template
proposals ||--o{ proposal_history : row versions
proposals ||--o{ proposal_relationships : source / target
proposals ||--o{ decision_categories
decision_categories }o--|| taxonomy_terms
proposals ||--o{ proposal_attachments
proposals ||--o{ review_assignments
proposals ||--o{ vote_proposals
@enduml
```

# Proposal review

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "decision_proposal_review_assignments" as review_assignments <<focus>> {
  * id : uuid <<PK>>
  --
  * process_instance_id : uuid <<FK, cascade>>
  * proposal_id : uuid <<FK, cascade>>
  * reviewer_profile_id : uuid <<FK, cascade>>
  * phase_id : varchar
  assigned_proposal_history_id : uuid\n    <<FK history, set null>>
  * status : pending | in_progress |\n    awaiting_author_revision |\n    ready_for_re_review | completed
  assigned_at : timestamptz
  completed_at : timestamptz
  --
  unique (process, proposal, reviewer, phase)
}

entity "decision_proposal_reviews" as proposal_reviews <<focus>> {
  * id : uuid <<PK>>
  --
  * assignment_id : uuid <<FK, cascade, unique>>
  * state : draft | submitted
  * review_data : jsonb — rubric scores
  overall_comment : text
  submitted_at : timestamptz
  reviewed_proposal_history_id : uuid\n    <<FK history, set null>>
}

entity "decision_proposal_review_requests" as review_requests <<focus>> {
  * id : uuid <<PK>>
  --
  * assignment_id : uuid <<FK, cascade>>
  * state : requested | resubmitted |\n    resolved | cancelled
  * request_comment : text
  response_comment : text
  requested_proposal_history_id : uuid\n    <<FK history, set null>>
  responded_proposal_history_id : uuid\n    <<FK history, set null>>
  requested_at, responded_at, resolved_at
}

entity "decision_category_reviewers" as category_reviewers <<focus>> {
  * id : uuid <<PK>>
  --
  * process_instance_id : uuid <<FK, cascade>>
  * taxonomy_term_id : uuid <<FK, cascade>>
  * reviewer_profile_id : uuid <<FK, cascade>>
  phase_id : varchar — null = instance-wide
  * data : jsonb
  --
  unique (process, term, reviewer, phase)
}

entity "decision_proposals" as proposals <<context>>
entity "decision_proposal_history" as proposal_history <<context>>
entity "decision_process_instances" as process_instances <<context>>
entity "profiles" as profiles <<context>>
entity "taxonomyTerms" as taxonomy_terms <<context>>

review_assignments }o--|| process_instances
review_assignments }o--|| proposals
review_assignments }o--|| profiles : reviewer
review_assignments }o--o| proposal_history : pinned version
review_assignments ||--o| proposal_reviews : one rubric
review_assignments ||--o{ review_requests : revision loop
proposal_reviews }o--o| proposal_history : reviewed version
review_requests }o--o| proposal_history : requested, responded
category_reviewers }o--|| process_instances
category_reviewers }o--|| taxonomy_terms
category_reviewers }o--|| profiles : reviewer
@enduml
```

# Voting

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "decisions_vote_drafts" as vote_drafts <<focus>> {
  * id : uuid <<PK>>
  --
  * process_instance_id : uuid <<FK, cascade>>
  * profile_id : uuid <<FK, cascade>>
  --
  unique (instance, profile)
}

entity "decisions_vote_draft_proposals" as vote_draft_proposals <<focus>> {
  * vote_draft_id : uuid <<PK, FK, cascade>>
  * proposal_id : uuid <<PK, FK, cascade>>
  --
  rank : int
  --
  unique (draft, rank) where rank set
}

entity "decisions_vote_submissions" as vote_submissions <<focus>> {
  * id : uuid <<PK>>
  --
  * process_instance_id : uuid <<FK, cascade>>
  * submitted_by_profile_id : uuid <<FK, cascade>>
  * vote_data : jsonb\n    selections, costs, signature data
  custom_data : jsonb
  signature : text
  --
  unique (instance, submitted_by)
}

entity "decisions_vote_proposals" as vote_proposals <<focus>> {
  * vote_submission_id : uuid <<PK, FK, cascade>>
  * proposal_id : uuid <<PK, FK, cascade>>
  --
  rank : int — null when unranked
  --
  unique (submission, rank) where rank set
}

entity "decision_process_instances" as process_instances <<context>>
entity "decision_proposals" as proposals <<context>>
entity "profiles" as profiles <<context>>
entity "decision_voter_enrolments" as voter_enrolments <<context>>

vote_drafts }o--|| process_instances
vote_drafts }o--|| profiles : one per voter
vote_drafts ||--o{ vote_draft_proposals : ballot in progress
vote_draft_proposals }o--|| proposals
vote_submissions }o--|| process_instances
vote_submissions }o--|| profiles : one per voter
vote_submissions ||--o{ vote_proposals : final ballot
vote_proposals }o--|| proposals
voter_enrolments }o--|| process_instances : who may vote
voter_enrolments }o--|| profiles
@enduml
```

# Results & transitions

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "decision_process_results" as process_results <<focus>> {
  * id : uuid <<PK>>
  --
  * process_instance_id : uuid <<FK, cascade>>
  executed_at : timestamptz
  * success : bool
  error_message : text
  * selected_count : int
  * voter_count : int
  pipeline_config : jsonb
}

entity "decision_process_result_selections" as result_selections <<focus>> {
  * id : uuid <<PK>>
  --
  * process_result_id : uuid <<FK, cascade>>
  * proposal_id : uuid <<FK, cascade>>
  selection_rank : int
  allocated : numeric
  --
  unique (result, proposal)
}

entity "decision_transition_history" as transition_history <<focus>> {
  * id : uuid <<PK>>
  --
  * process_instance_id : uuid <<FK, cascade>>
  from_state_id : varchar
  * to_state_id : varchar
  transition_data : jsonb
  selection_confirmed_at : timestamptz
  triggered_by_profile_id : uuid <<FK, set null>>
  * transitioned_at : timestamptz
  --
  unique (process_instance_id, id)
}

entity "decision_transition_proposals" as transition_proposals <<focus>> {
  * id : uuid <<PK>>
  --
  * process_instance_id : uuid <<FK, cascade>>
  * transition_history_id : uuid
  * proposal_id : uuid
  * proposal_history_id : uuid
  metadata : jsonb — points, position, cost
  --
  <<FK (process, transition) → history>>
  <<FK (process, proposal) → proposals>>
  <<FK (process, proposal, version) →\n    proposal_history>>
  unique (transition, proposal)
}

entity "decision_process_instances" as process_instances <<context>>
entity "decision_proposals" as proposals <<context>>
entity "decision_proposal_history" as proposal_history <<context>>
entity "profiles" as profiles <<context>>

process_results }o--|| process_instances : tally runs
process_results ||--o{ result_selections : winners
result_selections }o--|| proposals
transition_history }o--|| process_instances : what happened
transition_history }o--o| profiles : triggered by
transition_history ||--o{ transition_proposals : carried forward
transition_proposals }o--|| proposals
transition_proposals }o--|| proposal_history : exact version
@enduml
```

# SMS participation

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "decision_phone_numbers" as phone_numbers <<focus>> {
  * id : uuid <<PK>>
  --
  * process_instance_id : uuid <<FK, cascade>>
  * phone_number : varchar — E.164 check
  * channel : sms | whatsapp
  --
  unique (instance, channel)
  unique (number, channel)
}

entity "decision_chat_sessions" as chat_sessions <<focus>> {
  * id : uuid <<PK>>
  --
  * process_instance_id : uuid <<FK, cascade>>
  * profile_id : uuid <<FK, cascade>>
  phone_number_id : uuid <<FK, set null>>
  page_cursor : int
  reopened_at : timestamptz
  --
  unique (instance, profile)
}

entity "decision_voter_enrolments" as voter_enrolments <<focus>> {
  * id : uuid <<PK>>
  --
  * process_instance_id : uuid <<FK, cascade>>
  * profile_id : uuid <<FK, cascade>>
  taxonomy_term_id : uuid <<FK, set null>>
  enrolled_at : timestamptz
  --
  unique (instance, profile)
}

entity "decision_process_instances" as process_instances <<context>>
entity "profiles" as profiles <<context>>
entity "taxonomyTerms" as taxonomy_terms <<context>>
entity "auth.users" as auth_users <<context>>

phone_numbers }o--|| process_instances : inbound line
chat_sessions }o--|| process_instances
chat_sessions }o--|| profiles : participant
chat_sessions }o--o| phone_numbers : via line
voter_enrolments }o--|| process_instances
voter_enrolments }o--|| profiles
voter_enrolments }o--o| taxonomy_terms : district
profiles .. auth_users : SMS users sign in by phone
@enduml
```

# Forms & surveys

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "decision_form_schemas" as form_schemas <<focus>> {
  * id : uuid <<PK>>
  --
  * process_instance_id : uuid <<FK, cascade>>
  * name : varchar
  * schema : jsonb — JSON Schema
}

entity "custom_forms" as custom_forms <<focus>> {
  * id : uuid <<PK>>
  --
  * profile_id : uuid <<FK, cascade>>
  * name : varchar
  * schema : jsonb — JSON Schema
}

entity "custom_form_submissions" as custom_form_submissions <<focus>> {
  * id : uuid <<PK>>
  --
  * custom_form_id : uuid <<FK, cascade>>
  * profile_id : uuid <<FK, cascade>>\n    target entity's profile
  * data : jsonb
}

entity "decision_process_survey_responses" as survey_responses <<focus>> {
  * id : uuid <<PK>>
  --
  * process_instance_id : uuid <<FK, cascade>>
  * internal_data : jsonb\n    no submitter FK — anonymous
}

entity "decision_process_survey_submitters" as survey_submitters <<focus>> {
  * id : uuid <<PK>>
  --
  * process_instance_id : uuid <<FK, cascade>>
  * submitted_by_profile_id : uuid <<FK, cascade>>
  --
  unique (instance, profile)
}

entity "decision_process_instances" as process_instances <<context>>
entity "decision_proposals" as proposals <<context>>
entity "profiles" as profiles <<context>>

form_schemas }o--|| process_instances : proposal templates
proposals }o--o| form_schemas : filled against
custom_forms }o--|| profiles : attached to
custom_forms ||--o{ custom_form_submissions
custom_form_submissions }o--|| profiles : about
survey_responses }o--|| process_instances : answers
survey_submitters }o--|| process_instances : who answered
survey_submitters }o--|| profiles
survey_responses .. survey_submitters : deliberately unlinked
@enduml
```

# Posts & reactions

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "posts" as posts <<focus>> {
  * id : uuid <<PK>>
  --
  * content : text
  parent_post_id : uuid <<FK posts, cascade>>
  root_post_id : uuid <<FK posts, cascade>>\n    top of the thread
  profile_id : uuid <<FK, cascade>> — author
  root_profile_id : uuid <<FK, cascade>>\n    read-access gate
}

entity "post_reactions" as post_reactions <<focus>> {
  * id : uuid <<PK>>
  --
  * post_id : uuid <<FK, cascade>>
  * profile_id : uuid <<FK, cascade>>
  * reaction_type : varchar
  --
  unique (post, profile, type)
}

entity "posts_to_profiles" as posts_to_profiles <<focus>> {
  * post_id : uuid <<PK, FK, cascade>>
  * profile_id : uuid <<PK, FK, cascade>>
}

entity "posts_to_organizations" as posts_to_organizations <<focus>> {
  * organization_id : uuid <<PK, FK, cascade>>
  * post_id : uuid <<PK, FK, cascade>>
}

entity "profiles" as profiles <<context>>
entity "organizations" as organizations <<context>>
entity "attachments" as attachments <<context>>

posts }o--o| profiles : author
posts }o--o| profiles : gate profile
posts ||--o{ posts : replies
posts ||--o{ post_reactions
post_reactions }o--|| profiles
posts ||--o{ posts_to_profiles : feeds
posts_to_profiles }o--|| profiles
posts ||--o{ posts_to_organizations : org feeds
posts_to_organizations }o--|| organizations
posts ||--o{ attachments
@enduml
```

# Attachments & storage

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "storage.buckets (Supabase)" as buckets <<focus>> {
  * id : text <<PK>>
  --
  * name : text <<unique>>
  public : bool
  file_size_limit : bigint
  allowed_mime_types : text[]
}

entity "storage.objects (Supabase)" as storage_objects <<focus>> {
  * id : uuid <<PK>>
  --
  bucket_id : text
  name : text
  owner : uuid
  metadata : jsonb
  path_tokens : text[] <<generated>>
  version : text
  --
  unique (bucket_id, name)
}

entity "attachments" as attachments <<focus>> {
  * id : uuid <<PK>>
  --
  post_id : uuid <<FK, cascade>>
  * storage_object_id : uuid <<FK, cascade>>
  * file_name : text
  * mime_type : text
  file_size : bigint
  uploaded_by : uuid <<FK org_users, cascade>>
  profile_id : uuid <<FK, cascade>>
}

entity "decision_proposal_attachments" as proposal_attachments <<focus>> {
  * id : uuid <<PK>>
  --
  * proposal_id : uuid <<FK, cascade>>
  * attachment_id : uuid <<FK, cascade>>
  * uploaded_by : uuid <<FK profiles, cascade>>
  --
  unique (proposal, attachment)
}

entity "posts" as posts <<context>>
entity "decision_proposals" as proposals <<context>>
entity "profiles" as profiles <<context>>
entity "users" as users <<context>>
entity "resources" as resources <<context>>

buckets ||--o{ storage_objects
storage_objects ||--o{ attachments : file behind
attachments }o--o| posts : on a post
proposal_attachments }o--|| proposals
proposal_attachments }o--|| attachments
proposal_attachments }o--|| profiles : uploader
users }o--o| storage_objects : avatar
profiles }o--o| storage_objects : avatar, header
resources }o--o| attachments : document payload
@enduml
```

# Resources

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "resources" as resources <<focus>> {
  * id : uuid <<PK>>
  --
  * title : text
  description : text
  attachment_id : uuid <<FK, restrict>>
  link_url : text
  * type : document | link <<generated>>
  added_by_profile_id : uuid <<FK, set null>>
  --
  check attachment XOR link
}

entity "resource_collections" as resource_collections <<focus>> {
  * id : uuid <<PK>>
  --
  * name : text
  added_by_profile_id : uuid <<FK, set null>>
}

entity "resource_collection_items" as collection_items <<focus>> {
  * id : uuid <<PK>>
  --
  * collection_id : uuid <<FK, cascade>>
  * resource_id : uuid <<FK, cascade>>
  * sort_key : ascii text
  added_by_profile_id : uuid <<FK, set null>>
  --
  unique (collection, resource) live
  unique (collection, sort_key) live
}

entity "resource_collection_profiles" as collection_profiles <<focus>> {
  * id : uuid <<PK>>
  --
  * collection_id : uuid <<FK, cascade>>
  * profile_id : uuid <<FK, cascade>>
  * sort_key : ascii text
  added_by_profile_id : uuid <<FK, set null>>
  --
  unique (profile, collection) live
  unique (profile, sort_key) live
}

entity "attachments" as attachments <<context>>
entity "profiles" as profiles <<context>>

resources }o--o| attachments : document payload
resources }o--o| profiles : added by
resource_collections ||--o{ collection_items : ordered
collection_items }o--|| resources
resource_collections ||--o{ collection_profiles : shown on
collection_profiles }o--|| profiles
@enduml
```

# Taxonomies

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "taxonomies" as taxonomies <<focus>> {
  * id : uuid <<PK>>
  --
  * name : varchar <<unique>>
  description : text
  namespace_uri : varchar
}

entity "taxonomyTerms" as taxonomy_terms <<focus>> {
  * id : uuid <<PK>>
  --
  taxonomy_id : uuid <<FK>>
  * term_uri : varchar
  facet : varchar
  * label : varchar
  definition : text
  parent_id : uuid <<FK self>>
  data : jsonb
  --
  unique (taxonomy, term_uri)
}

entity "organizations_terms" as organizations_terms <<focus>> {
  * organization_id : uuid <<PK, FK, cascade>>
  * taxonomy_term_id : uuid <<PK, FK, cascade>>
}

entity "individuals_terms" as individuals_terms <<focus>> {
  * individual_id : uuid <<PK, FK, cascade>>
  * taxonomy_term_id : uuid <<PK, FK, cascade>>
}

entity "organizations" as organizations <<context>>
entity "individuals" as individuals <<context>>
entity "organizations_strategies" as organizations_strategies <<context>>
entity "decision_categories" as decision_categories <<context>>
entity "decision_boundaries" as decision_boundaries <<context>>
entity "decision_voter_enrolments" as voter_enrolments <<context>>

taxonomies ||--o{ taxonomy_terms
taxonomy_terms ||--o{ taxonomy_terms : parent
taxonomy_terms ||--o{ organizations_terms
organizations_terms }o--|| organizations
taxonomy_terms ||--o{ individuals_terms
individuals_terms }o--|| individuals
taxonomy_terms ||--o{ organizations_strategies
taxonomy_terms ||--o{ decision_categories : proposal categories
taxonomy_terms ||--o{ decision_boundaries : district category
taxonomy_terms ||--o{ voter_enrolments : voter district
@enduml
```

# Geography

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "locations" as locations <<focus>> {
  * id : uuid <<PK>>
  --
  name : varchar
  * place_id : varchar <<unique>> — Google
  address : text
  plus_code : varchar
  location : geometry(point, 4326)
  country_code : varchar(2)
  country_name : varchar
  metadata : jsonb
}

entity "profiles_locations" as profiles_locations <<focus>> {
  * profile_id : uuid <<PK, FK, cascade>>
  * location_id : uuid <<PK, FK, cascade>>
}

entity "organizations_where_we_work" as where_we_work <<focus>> {
  * organization_id : uuid <<PK, FK, cascade>>
  * location_id : uuid <<PK, FK, cascade>>
}

entity "decision_boundaries" as decision_boundaries <<focus>> {
  * id : uuid <<PK>>
  --
  profile_id : uuid <<FK, cascade>>\n    the decision's profile
  * name : varchar — district name
  taxonomy_term_id : uuid <<FK, set null>>
  * boundary : multipolygon <<gist>>
  metadata : jsonb
  --
  unique (profile, lower(name))
}

entity "profiles" as profiles <<context>>
entity "organizations" as organizations <<context>>
entity "taxonomyTerms" as taxonomy_terms <<context>>

locations ||--o{ profiles_locations
profiles_locations }o--|| profiles
locations ||--o{ where_we_work
where_we_work }o--|| organizations
decision_boundaries }o--o| profiles : scoped to decision
decision_boundaries }o--o| taxonomy_terms : auto-tags category
@enduml
```

# Moderation

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "moderation_flags" as moderation_flags <<focus>> {
  * id : uuid <<PK>>
  --
  * item_type : proposal | post | user
  * item_id : uuid <<no FK, polymorphic>>
  * status : pending | flagged | confirmed |\n    dismissed | disputed
  * source : automated | manual
  scores : jsonb — per category, 0-1
  reason : text
  external_record_id : text
  flagged_by_profile_id : uuid <<FK, set null>>
  reviewed_at : timestamptz
  --
  unique open flag per (item_type, item_id)
}

entity "moderation_submissions" as moderation_submissions <<focus>> {
  * id : uuid <<PK>>
  --
  * item_type : proposal | post | user
  * item_id : uuid <<no FK, polymorphic>>
  * round_id : uuid — submission round
  * media_id : text — 'text' or\n    attachment index
  * verdict : pending | flagged | clear
  scores : jsonb
  reason : text
  external_record_id : text
  --
  unique (item_type, item_id, media_id)
}

entity "decision_proposals" as proposals <<context>>
entity "posts" as posts <<context>>
entity "users" as users <<context>>
entity "profiles" as profiles <<context>>

moderation_flags .. proposals : item_id, no FK
moderation_flags .. posts : item_id, no FK
moderation_flags .. users : item_id, no FK
moderation_flags }o--o| profiles : flagged by
moderation_submissions .. proposals : item_id, no FK
moderation_submissions .. posts : item_id, no FK
@enduml
```

# Platform

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
skinparam linetype ortho
hide stereotype
skinparam class {
  BackgroundColor<<focus>> #D7EBEF
  BorderColor<<focus>> #387582
  FontColor<<focus>> #142426
  AttributeFontColor<<focus>> #142426
  BackgroundColor<<context>> #FAFBFB
  BorderColor<<context>> #DEE0E1
  FontColor<<context>> #9AA3AF
  AttributeFontColor<<context>> #AAB0B1
}

entity "allowList" as allow_list <<focus>> {
  * id : uuid <<PK>>
  --
  * email : varchar
  metadata : jsonb
  organization_id : uuid <<FK, set null>>
  --
  unique (email, organization)
}

entity "modules" as modules <<focus>> {
  * id : uuid <<PK>>
  --
  * slug : varchar <<unique>>
  * name : varchar
  description : text
  * is_active : bool
  metadata : jsonb
}

entity "profile_modules" as profile_modules <<focus>> {
  * profile_id : uuid <<PK, FK, cascade>>
  * module_id : uuid <<PK, FK, cascade>>
  --
  * enabled_at : timestamptz
  enabled_by : uuid <<no FK>>
  config : jsonb
}

entity "content_translations" as content_translations <<focus>> {
  * id : uuid <<PK>>
  --
  * content_key : varchar\n    'proposal:<id>:title', 'post:<id>'
  * content_hash : varchar — sha-256 prefix
  source_locale : varchar
  * target_locale : varchar
  * translated : text
  --
  unique (key, hash, target_locale)
}

entity "organizations" as organizations <<context>>
entity "profiles" as profiles <<context>>
entity "decision_proposals" as proposals <<context>>
entity "posts" as posts <<context>>

allow_list }o--o| organizations : auto-join
modules ||--o{ profile_modules : enabled per profile
profile_modules }o--|| profiles
content_translations .. proposals : content_key, no FK
content_translations .. posts : content_key, no FK
@enduml
```

# The whole schema, again

```plantuml
@startuml
skinparam backgroundColor transparent
hide circle
hide members
hide stereotype
left to right direction
skinparam packageStyle rectangle
skinparam class {
  BackgroundColor #D7EBEF
  BorderColor #387582
  FontColor #142426
}
skinparam package {
  FontColor #142426
  BorderColor #387582
}

package "Identity" {
  entity "auth.users" as auth_users
  entity "auth.sessions" as auth_sessions
  entity "users" as users
  entity "profile_users" as profile_users
  entity "organization_users" as organization_users
  entity "allowList" as allow_list
}

package "Profiles" {
  entity "profiles" as profiles
  entity "individuals" as individuals
  entity "organizations" as organizations
  entity "links" as links
  entity "projects" as projects
}

package "Access control" {
  entity "access_roles" as access_roles
  entity "access_zones" as access_zones
  entity "access_role_permissions_on_access_zones" as arpoaz
  entity "profileUser_to_access_roles" as pu_roles
  entity "organizationUser_to_access_roles" as ou_roles
  entity "profile_invites" as profile_invites
  entity "profile_requests" as profile_requests
}

package "Social graph" {
  entity "profile_relationships" as profile_relationships
  entity "organization_relationships" as organization_relationships
  entity "posts" as posts
  entity "post_reactions" as post_reactions
  entity "posts_to_profiles" as posts_to_profiles
  entity "posts_to_organizations" as posts_to_organizations
}

package "Decision processes" {
  entity "decision_processes" as decision_processes
  entity "decision_process_instances" as process_instances
  entity "decision_process_phases" as process_phases
  entity "decision_process_transitions" as process_transitions
  entity "decision_transition_history" as transition_history
  entity "decision_transition_proposals" as transition_proposals
}

package "Proposals" {
  entity "decision_proposals" as proposals
  entity "decision_proposal_history" as proposal_history
  entity "decision_proposal_relationships" as proposal_relationships
  entity "decision_categories" as decision_categories
  entity "decision_proposal_attachments" as proposal_attachments
}

package "Review" {
  entity "decision_proposal_review_assignments" as review_assignments
  entity "decision_proposal_reviews" as proposal_reviews
  entity "decision_proposal_review_requests" as review_requests
  entity "decision_category_reviewers" as category_reviewers
}

package "Voting" {
  entity "decision_voter_enrolments" as voter_enrolments
  entity "decisions_vote_drafts" as vote_drafts
  entity "decisions_vote_draft_proposals" as vote_draft_proposals
  entity "decisions_vote_submissions" as vote_submissions
  entity "decisions_vote_proposals" as vote_proposals
  entity "decision_process_results" as process_results
  entity "decision_process_result_selections" as result_selections
}

package "SMS" {
  entity "decision_phone_numbers" as phone_numbers
  entity "decision_chat_sessions" as chat_sessions
}

package "Forms & surveys" {
  entity "decision_form_schemas" as form_schemas
  entity "custom_forms" as custom_forms
  entity "custom_form_submissions" as custom_form_submissions
  entity "decision_process_survey_responses" as survey_responses
  entity "decision_process_survey_submitters" as survey_submitters
}

package "Files" {
  entity "storage.buckets" as buckets
  entity "storage.objects" as storage_objects
  entity "attachments" as attachments
  entity "resources" as resources
  entity "resource_collections" as resource_collections
  entity "resource_collection_items" as collection_items
  entity "resource_collection_profiles" as collection_profiles
}

package "Metadata" {
  entity "taxonomies" as taxonomies
  entity "taxonomyTerms" as taxonomy_terms
  entity "organizations_terms" as organizations_terms
  entity "individuals_terms" as individuals_terms
  entity "organizations_strategies" as organizations_strategies
  entity "locations" as locations
  entity "profiles_locations" as profiles_locations
  entity "organizations_where_we_work" as where_we_work
  entity "decision_boundaries" as decision_boundaries
  entity "content_translations" as content_translations
}

package "Platform" {
  entity "moderation_flags" as moderation_flags
  entity "moderation_submissions" as moderation_submissions
  entity "modules" as modules
  entity "profile_modules" as profile_modules
}

users }o--|| auth_users
profile_users }o--|| auth_users
users }o--o| profiles
profile_users }o--|| profiles
organization_users }o--|| organizations
organizations ||--|| profiles
individuals ||--|| profiles
pu_roles }o--|| profile_users
profile_invites }o--|| profiles
posts }o--o| profiles
process_instances }o--o| profiles
proposals }o--|| process_instances
review_assignments }o--|| proposals
vote_submissions }o--|| process_instances
vote_proposals }o--|| proposals
chat_sessions }o--|| process_instances
form_schemas }o--|| process_instances
custom_forms }o--|| profiles
attachments }o--|| storage_objects
proposal_attachments }o--|| attachments
profiles_locations }o--|| profiles
organizations_terms }o--|| taxonomy_terms
profile_modules }o--|| profiles
moderation_flags .. proposals
@enduml
```
