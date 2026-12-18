---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: echoes-hq-deployments-api-openapi.yml
  format: yaml
  label: Echoes HQ Deployments API
  slug: echoes-hq-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echoes-hq/openapi/echoes-hq-deployments-api-openapi.yml
- filename: echoes-hq-efforts-api-openapi.yml
  format: yaml
  label: Echoes HQ Efforts API
  slug: echoes-hq-efforts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echoes-hq/openapi/echoes-hq-efforts-api-openapi.yml
- filename: echoes-hq-incidents-api-openapi.yml
  format: yaml
  label: Echoes HQ Incidents API
  slug: echoes-hq-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echoes-hq/openapi/echoes-hq-incidents-api-openapi.yml
- filename: echoes-hq-status-api-openapi.yml
  format: yaml
  label: Echoes HQ Status API
  slug: echoes-hq-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echoes-hq/openapi/echoes-hq-status-api-openapi.yml
- filename: echoes-hq-teams-api-openapi.yml
  format: yaml
  label: Echoes HQ Teams API
  slug: echoes-hq-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echoes-hq/openapi/echoes-hq-teams-api-openapi.yml
consequence_counts:
  physical: 2
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Echoes HQ Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: ''
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /{deploymentId}/status
operation_count: 8
overview: 'Echoes HQ exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 2 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Echoes HQ
provider_slug: echoes-hq
slug: echoes-hq-agentic-access
source_filename: echoes-hq-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/echoes-hq-delivery-openapi.yml, openapi/echoes-hq-deployments-openapi.yml, openapi/echoes-hq-efforts-openapi.yml,\n  openapi/echoes-hq-incidents-openapi.yml, openapi/echoes-hq-teams-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 4\n    acting: 4\n  by_consequence:\n    read: 4\n    physical: 2\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /deployments/weeklyPerContributors\n  method: get\n  operationId: get-ds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: ''\n  method: post\n  operationId: create-deployment\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{deploymentId}/status\n  method: post\n  operationId: post-deploymentId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: ''\n  method: get\n  operationId: get-ds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: ''\n  method: post\n  operationId: Create an incident\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{incidentId}\n  method: put\n  operationId: Update an incident\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{incidentId}\n  method: get\n  operationId: Get an incident\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: ''\n  method: get\n  operationId: List teams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/echoes-hq/agentic-access/echoes-hq-agentic-access.yml
summary_line: 8 operations · 4 acting
tags:
- Company
- Engineering Analytics
- Engineering Management
- Developer Productivity
- DevOps
- Y Combinator
---
