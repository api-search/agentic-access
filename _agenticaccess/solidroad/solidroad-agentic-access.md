---
acting_count: 0
action_class_counts:
  connected: 24
api_specs:
- filename: solidroad-assignments-api-openapi.yml
  format: yaml
  label: Solidroad Assignments API
  slug: solidroad-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-assignments-api-openapi.yml
- filename: solidroad-attempts-api-openapi.yml
  format: yaml
  label: Solidroad Attempts API
  slug: solidroad-attempts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-attempts-api-openapi.yml
- filename: solidroad-deletions-api-openapi.yml
  format: yaml
  label: Solidroad Deletions API
  slug: solidroad-deletions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-deletions-api-openapi.yml
- filename: solidroad-enrollments-api-openapi.yml
  format: yaml
  label: Solidroad Enrollments API
  slug: solidroad-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-enrollments-api-openapi.yml
- filename: solidroad-groups-api-openapi.yml
  format: yaml
  label: Solidroad Groups API
  slug: solidroad-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-groups-api-openapi.yml
- filename: solidroad-people-api-openapi.yml
  format: yaml
  label: Solidroad People API
  slug: solidroad-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-people-api-openapi.yml
- filename: solidroad-scorecards-api-openapi.yml
  format: yaml
  label: Solidroad Scorecards API
  slug: solidroad-scorecards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-scorecards-api-openapi.yml
- filename: solidroad-simulations-api-openapi.yml
  format: yaml
  label: Solidroad Simulations API
  slug: solidroad-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-simulations-api-openapi.yml
- filename: solidroad-whoami-api-openapi.yml
  format: yaml
  label: Solidroad Whoami API
  slug: solidroad-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-whoami-api-openapi.yml
consequence_counts:
  read: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Solidroad Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'Solidroad exposes 24 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Solidroad
provider_slug: solidroad
slug: solidroad-agentic-access
source_filename: solidroad-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/solidroad-v1-openapi.yml, openapi/solidroad-v2-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 24\n  by_consequence:\n    read: 24\n  human_in_the_loop_required: 0\noperations:\n- path: /simulations\n  method: get\n  operationId: listSimulations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /simulations/{id}\n  method: get\n  operationId: getSimulation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/assignments\n  method:\
  \ get\n  operationId: listAssignments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/assignments/{id}\n  method: get\n  operationId: getAssignment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/assignments/{id}/enrollments\n  method: get\n  operationId: listAssignmentEnrollments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/attempts\n  method: get\n  operationId: listAttempts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/attempts/{id}\n  method: get\n  operationId: getAttempt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/attempts/{id}/transcript\n  method: get\n  operationId: getAttemptTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/deletions\n  method: get\n  operationId: listDeletions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/enrollments\n  method: get\n  operationId: listEnrollments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/groups\n  method: get\n  operationId: listGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/groups/{id}\n  method: get\n  operationId:\
  \ getGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/groups/{id}/leads\n  method: get\n  operationId: listGroupLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/groups/{id}/members\n  method: get\n  operationId: listGroupMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/people\n  method: get\n  operationId: listPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/people/{id}\n  method: get\n  operationId: getPerson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v2/scorecards\n  method: get\n  operationId: listScorecards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/scorecards/{id}\n  method: get\n  operationId: getScorecard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/scorecards/{id}/versions\n  method: get\n  operationId: listScorecardVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/scorecards/{id}/versions/{versionId}\n  method: get\n  operationId: getScorecardVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/simulations\n  method: get\n  operationId: listSimulations\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/simulations/{id}\n  method: get\n  operationId: getSimulation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/simulations/{id}/versions\n  method: get\n  operationId: listSimulationVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/whoami\n  method: get\n  operationId: whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/solidroad/agentic-access/solidroad-agentic-access.yml
summary_line: 24 operations
tags:
- Company
- Artificial Intelligence
- Customer Experience
- Customer Service
- Training
- Learning and Development
- Simulation
- Coaching
---
