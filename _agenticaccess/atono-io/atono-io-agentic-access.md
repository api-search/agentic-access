---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 14
api_specs:
- filename: atono-io-bugs-api-openapi.yml
  format: yaml
  label: Atono Bugs API
  slug: atono-io-bugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-bugs-api-openapi.yml
- filename: atono-io-flags-api-openapi.yml
  format: yaml
  label: Atono Flags API
  slug: atono-io-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-flags-api-openapi.yml
- filename: atono-io-stories-api-openapi.yml
  format: yaml
  label: Atono Stories API
  slug: atono-io-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-stories-api-openapi.yml
- filename: atono-io-teams-api-openapi.yml
  format: yaml
  label: Atono Teams API
  slug: atono-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-teams-api-openapi.yml
- filename: atono-io-users-api-openapi.yml
  format: yaml
  label: Atono Users API
  slug: atono-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-users-api-openapi.yml
- filename: atono-io-workflow-steps-api-openapi.yml
  format: yaml
  label: Atono Workflow Steps API
  slug: atono-io-workflow-steps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-workflow-steps-api-openapi.yml
consequence_counts:
  read: 14
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Atono Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 28
overview: 'Atono exposes 28 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 14 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Atono
provider_slug: atono-io
slug: atono-io-agentic-access
source_filename: atono-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/atono-io-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 14\n    acting: 14\n  by_consequence:\n    read: 14\n    write: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/bugs\n  method: get\n  operationId: listBugs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bugs\n  method: post\n  operationId: createBug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/bugs/{id}\n  method: get\n  operationId: fetchBug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bugs/{id}\n  method: patch\n  operationId: updateBug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/bugs/{id}\n  method: delete\n  operationId: deleteBug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/flags\n\
  \  method: get\n  operationId: listFlags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/flags/{id}\n  method: get\n  operationId: fetchFlag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/flags/{id}/environments\n  method: get\n  operationId: listFlagConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/flags/{id}/environments/{environmentId}\n  method: get\n  operationId: fetchFlagEnvironmentConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/flags/{id}/environments/{environmentId}\n  method: patch\n  operationId:\
  \ updateFlagEnvironmentConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stories\n  method: get\n  operationId: listStories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stories\n  method: post\n  operationId: createStory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stories/{id}\n  method: get\n  operationId: fetchStory\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stories/{id}\n  method: patch\n  operationId: updateStory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stories/{id}\n  method: delete\n  operationId: deleteStory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams\n  method: get\n  operationId: listTeams_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/teams\n  method: post\n  operationId: createTeam_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{id}\n  method: get\n  operationId: fetchTeam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{id}\n  method: patch\n  operationId: updateTeam_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{id}\n  method: delete\n  operationId: deleteTeam_1\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users\n  method: get\n  operationId: listUsers_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users\n  method: post\n  operationId: createUser_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{id}\n  method: get\n  operationId: fetchUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/users/{id}\n  method: patch\n  operationId: updateUser_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{id}\n  method: delete\n  operationId: deleteUser_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{id}/invite\n  method: post\n  operationId: inviteUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workflow-steps\n  method: get\n  operationId: listWorkflowSteps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workflow-steps/{id}\n  method: get\n  operationId: fetchWorkflowStep\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/atono-io/agentic-access/atono-io-agentic-access.yml
summary_line: 28 operations · 14 acting
tags:
- Company
- Project Management
- Feature Flags
- Agile
- Product Management
- MCP
- Bug Tracking
---
