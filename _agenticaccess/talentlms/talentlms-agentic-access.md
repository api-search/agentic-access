---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 32
api_specs:
- filename: 2sAY548Kou
  format: yaml
  label: TalentLMS API
  slug: talentlms-api
  spec_type: Postman
  url: https://documenter.getpostman.com/view/31867199/2sAY548Kou
- filename: talentlms-batch-actions-api-openapi.yml
  format: yaml
  label: TalentLMS Batch Actions API
  slug: talentlms-batch-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-batch-actions-api-openapi.yml
- filename: talentlms-branch-api-openapi.yml
  format: yaml
  label: TalentLMS Branch API
  slug: talentlms-branch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-branch-api-openapi.yml
- filename: talentlms-category-api-openapi.yml
  format: yaml
  label: TalentLMS Category API
  slug: talentlms-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-category-api-openapi.yml
- filename: talentlms-course-api-openapi.yml
  format: yaml
  label: TalentLMS Course API
  slug: talentlms-course-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-course-api-openapi.yml
- filename: talentlms-group-api-openapi.yml
  format: yaml
  label: TalentLMS Group API
  slug: talentlms-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-group-api-openapi.yml
- filename: talentlms-learning-paths-api-openapi.yml
  format: yaml
  label: TalentLMS Learning Paths API
  slug: talentlms-learning-paths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-learning-paths-api-openapi.yml
- filename: talentlms-portal-api-openapi.yml
  format: yaml
  label: TalentLMS Portal API
  slug: talentlms-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-portal-api-openapi.yml
- filename: talentlms-task-api-openapi.yml
  format: yaml
  label: TalentLMS Task API
  slug: talentlms-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-task-api-openapi.yml
- filename: talentlms-timeline-api-openapi.yml
  format: yaml
  label: TalentLMS Timeline API
  slug: talentlms-timeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-timeline-api-openapi.yml
- filename: talentlms-unit-api-openapi.yml
  format: yaml
  label: TalentLMS Unit API
  slug: talentlms-unit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-unit-api-openapi.yml
- filename: talentlms-user-api-openapi.yml
  format: yaml
  label: TalentLMS User API
  slug: talentlms-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-user-api-openapi.yml
consequence_counts:
  physical: 2
  read: 32
  safety-critical: 2
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: TalentLMS Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v2/course-progress
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v2/password-reset
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v2/categories/:id/purchase
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v2/courses/:id/purchase
operation_count: 63
overview: 'TalentLMS exposes 63 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read, 27 write, 2 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TalentLMS
provider_slug: talentlms
slug: talentlms-agentic-access
source_filename: talentlms-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/talentlms-batch-actions-api-openapi.yml, openapi/talentlms-branch-api-openapi.yml,\n  openapi/talentlms-category-api-openapi.yml, openapi/talentlms-course-api-openapi.yml, openapi/talentlms-group-api-openapi.yml,\n  openapi/talentlms-learning-paths-api-openapi.yml, openapi/talentlms-portal-api-openapi.yml,\n  openapi/talentlms-task-api-openapi.yml, openapi/talentlms-timeline-api-openapi.yml, openapi/talentlms-unit-api-openapi.yml,\n  openapi/talentlms-user-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 63\n  by_action_class:\n    acting: 31\n    connected: 32\n  by_consequence:\n    write: 27\n    read: 32\n    physical: 2\n    safety-critical: 2\n  human_in_the_loop_required:\
  \ 2\noperations:\n- path: /api/v2/batch/courses\n  method: post\n  operationId: postApiV2BatchCourses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/batch/enrollments\n  method: post\n  operationId: postApiV2BatchEnrollments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/batch/users\n  method: post\n  operationId: postApiV2BatchUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/branches\n  method: get\n  operationId: getApiV2Branches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/branches\n  method: post\n  operationId: postApiV2Branches\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/branches/:id\n  method: get\n  operationId: getApiV2Branches:id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/branches/:id\n  method: delete\n  operationId: deleteApiV2Branches:id\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/branch-users\n  method: post\n  operationId: postApiV2BranchUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/branch-users\n  method: delete\n  operationId: deleteApiV2BranchUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/branch-courses\n\
  \  method: post\n  operationId: postApiV2BranchCourses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/branch-courses\n  method: delete\n  operationId: deleteApiV2BranchCourses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/branches/{id}/status\n  method: put\n  operationId: updateBranchStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/categories\n  method: get\n  operationId: getApiV2Categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/categories/:id\n  method: get\n  operationId: getApiV2Categories:id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/categories/:id/purchase\n  method: post\n  operationId: postApiV2Categories:idPurchase\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/courses\n  method: get\n  operationId:\
  \ getApiV2Courses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/courses\n  method: post\n  operationId: postApiV2Courses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/courses/:id\n  method: get\n  operationId: getApiV2Courses:id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/courses/:id\n  method: delete\n  operationId: deleteApiV2Courses:id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/enrollments\n  method: post\n  operationId: postApiV2Enrollments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/enrollments\n  method: delete\n  operationId: deleteApiV2Enrollments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/courses/:course_id/users/:user_id/goto\n  method: get\n  operationId: getApiV2Courses:courseIdUsers:userIdGoto\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/course-fields\n  method: get\n  operationId: getApiV2CourseFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/courses/:id/purchase\n  method: post\n  operationId: postApiV2Courses:idPurchase\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/groups\n  method: get\n  operationId: getApiV2Groups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/groups\n  method: post\n  operationId:\
  \ postApiV2Groups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/groups/:id\n  method: get\n  operationId: getApiV2Groups:id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/groups/:id\n  method: delete\n  operationId: deleteApiV2Groups:id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/group-memberships\n  method: post\n  operationId: postApiV2GroupMemberships\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/group-memberships\n  method: delete\n  operationId: deleteApiV2GroupMemberships\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/group-courses\n  method: post\n  operationId: postApiV2GroupCourses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/group-courses\n\
  \  method: delete\n  operationId: deleteApiV2GroupCourses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/groups/{id}/courses\n  method: get\n  operationId: getGroupCourses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/learning-paths\n  method: get\n  operationId: getApiV2LearningPaths\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/learning-paths/:id\n  method: get\n  operationId: getApiV2LearningPaths:id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /api/v2/learning-paths/enrollments\n  method: post\n  operationId: postApiV2LearningPathsEnrollments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/learning-paths/enrollments\n  method: delete\n  operationId: deleteApiV2LearningPathsEnrollments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/statistics\n  method: get\n  operationId: getApiV2Statistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v2/health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tasks/:id\n  method: get\n  operationId: getApiV2Tasks:id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/timeline\n  method: get\n  operationId: getApiV2Timeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/results\n  method: get\n  operationId: getApiV2Results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/units/:id/sessions\n  method: get\n  operationId: getApiV2Units:idSessions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/users\n  method: get\n  operationId: getUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/users\n  method: post\n  operationId: postApiV2Users\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/users/{id}\n  method: get\n  operationId: getUserById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/users/{id}\n  method: patch\n  operationId: patchApiV2UsersById\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/users/{id}\n  method: delete\n  operationId: deleteApiV2UsersById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/course-progress\n  method: get\n  operationId: getApiV2CourseProgress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/course-progress\n  method: delete\n  operationId: deleteApiV2CourseProgress\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/user-fields\n  method: get\n  operationId: getApiV2UserFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/unit-progress\n  method: get\n  operationId: getApiV2UnitProgress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/users/:id/login\n  method: get\n  operationId: getApiV2Users:idLogin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/users/:id/logout\n  method:\
  \ post\n  operationId: postApiV2Users:idLogout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/users/:id/online-status\n  method: get\n  operationId: getApiV2Users:idOnlineStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/password-reset\n  method: post\n  operationId: postApiV2PasswordReset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/users/:email/username-recovery\n\
  \  method: post\n  operationId: postApiV2Users:emailUsernameRecovery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/users/{id}/groups\n  method: get\n  operationId: getUserGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/users/{id}/branches\n  method: get\n  operationId: getUserBranches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/users/{id}/courses\n  method: get\n  operationId: getUserCourses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v2/users/{id}/resources\n  method: get\n  operationId: getUserResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/users/{id}/gamification\n  method: get\n  operationId: getUserGamification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/users/{id}/certificates\n  method: get\n  operationId: getUserCertificates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/talentlms/agentic-access/talentlms-agentic-access.yml
summary_line: 63 operations · 31 acting · 2 human-in-the-loop
tags:
- LMS
- E-Learning
- Training
- Courses
- User
- Enrollment
- Education
- Human Resources
- Cloud
---
