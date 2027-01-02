---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 7
api_specs:
- filename: latch-access-management-api-openapi.yml
  format: yaml
  label: Latch Access Management API
  slug: latch-access-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-access-management-api-openapi.yml
- filename: latch-buildings-api-openapi.yml
  format: yaml
  label: Latch Buildings API
  slug: latch-buildings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-buildings-api-openapi.yml
- filename: latch-doors-and-keys-api-openapi.yml
  format: yaml
  label: Latch Doors and Keys API
  slug: latch-doors-and-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-doors-and-keys-api-openapi.yml
- filename: latch-partner-authentication-api-openapi.yml
  format: yaml
  label: Latch Partner Authentication API
  slug: latch-partner-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-partner-authentication-api-openapi.yml
- filename: latch-user-authentication-api-openapi.yml
  format: yaml
  label: Latch User Authentication API
  slug: latch-user-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-user-authentication-api-openapi.yml
- filename: latch-users-api-openapi.yml
  format: yaml
  label: Latch Users API
  slug: latch-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-users-api-openapi.yml
consequence_counts:
  read: 7
  safety-critical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Latch Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/users/{userUuid}/doors/{doorUuid}
operation_count: 15
overview: 'Latch exposes 15 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 7 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Latch
provider_slug: latch
slug: latch-agentic-access
source_filename: latch-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: generated\nsource: openapi/latch-authentication-api-openapi.yml, openapi/latch-partner-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 8\n    connected: 7\n  by_consequence:\n    write: 7\n    read: 7\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /passwordless/start\n  method: post\n  operationId: startPasswordlessLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oauth/token#m2m\n  method:\
  \ post\n  operationId: authenticatePartner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oauth/token#passwordless\n  method: post\n  operationId: completeAuthentication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oauth/token#refresh\n  method: post\n  operationId: refreshToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/buildings\n  method: get\n  operationId: listBuildings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/buildings/{buildingUuid}/residents\n  method: get\n  operationId: listBuildingResidents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/doors\n  method: get\n  operationId: listDoors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: get\n  operationId: listKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/{keyUuid}/accesses\n  method: get\n  operationId: listKeyAccesses\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users\n  method: post\n  operationId: grantAccessToUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/{userUuid}\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/{userUuid}/doors/{doorUuid}\n  method: patch\n  operationId: updateUserAccess\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/{userUuid}/doors/{doorUuid}\n  method: delete\n  operationId: revokeUserAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/users\n  method: post\n  operationId: grantAccessToUserV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n"
source_yaml_url: https://artifacts.apis.io/latch/agentic-access/latch-agentic-access.yml
summary_line: 15 operations · 8 acting · 1 human-in-the-loop
tags:
- Company
- Smart-Access
- IoT
- Property Management
- Security
---
