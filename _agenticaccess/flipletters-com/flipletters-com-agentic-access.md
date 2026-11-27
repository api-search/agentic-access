---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 7
api_specs:
- filename: flipletters-com-discovery-api-openapi.yml
  format: yaml
  label: FlipLetters Discovery API
  slug: flipletters-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipletters-com/openapi/flipletters-com-discovery-api-openapi.yml
- filename: flipletters-com-keys-api-openapi.yml
  format: yaml
  label: FlipLetters Keys API
  slug: flipletters-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipletters-com/openapi/flipletters-com-keys-api-openapi.yml
- filename: flipletters-com-postiz-api-openapi.yml
  format: yaml
  label: FlipLetters Postiz API
  slug: flipletters-com-postiz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipletters-com/openapi/flipletters-com-postiz-api-openapi.yml
- filename: flipletters-com-render-api-openapi.yml
  format: yaml
  label: FlipLetters Render API
  slug: flipletters-com-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipletters-com/openapi/flipletters-com-render-api-openapi.yml
- filename: flipletters-com-teams-api-openapi.yml
  format: yaml
  label: FlipLetters Teams API
  slug: flipletters-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipletters-com/openapi/flipletters-com-teams-api-openapi.yml
- filename: flipletters-com-workspaces-api-openapi.yml
  format: yaml
  label: FlipLetters Workspaces API
  slug: flipletters-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipletters-com/openapi/flipletters-com-workspaces-api-openapi.yml
consequence_counts:
  read: 7
  safety-critical: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: FlipLetters Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/keys
operation_count: 17
overview: 'FlipLetters exposes 17 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 9 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FlipLetters
provider_slug: flipletters-com
slug: flipletters-com-agentic-access
source_filename: flipletters-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-08'\nmethod: generated\nsource: openapi/flipletters-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 7\n    acting: 10\n  by_consequence:\n    read: 7\n    write: 9\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/render\n  method: get\n  operationId: getRender\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/render\n\
  \  method: post\n  operationId: postRender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/render\n  method: delete\n  operationId: deleteRender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/team\n  method: post\n  operationId: postTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/keys\n  method: get\n  operationId: listKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/keys\n  method: post\n  operationId: createKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/keys\n  method: delete\n  operationId: revokeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/workspaces\n  method: get\n  operationId: listWorkspaces\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspaces\n  method: post\n  operationId: createOrSwitchWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{id}\n  method: get\n  operationId: getWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspaces/{id}\n  method: patch\n  operationId: renameWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{id}\n  method: delete\n  operationId: deleteWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{id}/destinations\n  method: get\n  operationId: listDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspaces/{id}/destinations\n  method: post\n  operationId: addDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/postiz/integrations\n  method: get\n  operationId: listPostizIntegrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/postiz/schedule\n  method: post\n  operationId: schedulePostiz\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/flipletters-com/agentic-access/flipletters-com-agentic-access.yml
summary_line: 17 operations · 10 acting · 1 human-in-the-loop
tags:
- Animation
- Web App
- Split-Flap
- Flip-Dot
- Free
- Premium
---
