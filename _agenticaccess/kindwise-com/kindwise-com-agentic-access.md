---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: kindwise-com-health-assessment-api-openapi.yml
  format: yaml
  label: Kindwise Health Assessment API
  slug: kindwise-com-health-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kindwise-com/openapi/kindwise-com-health-assessment-api-openapi.yml
- filename: kindwise-com-identification-api-openapi.yml
  format: yaml
  label: Kindwise Identification API
  slug: kindwise-com-identification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kindwise-com/openapi/kindwise-com-identification-api-openapi.yml
- filename: kindwise-com-kb-api-openapi.yml
  format: yaml
  label: Kindwise Kb API
  slug: kindwise-com-kb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kindwise-com/openapi/kindwise-com-kb-api-openapi.yml
- filename: kindwise-com-usage-info-api-openapi.yml
  format: yaml
  label: Kindwise Usage Info API
  slug: kindwise-com-usage-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kindwise-com/openapi/kindwise-com-usage-info-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kindwise Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v3/identification/{access_token}/feedback
operation_count: 8
overview: 'Kindwise exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kindwise
provider_slug: kindwise-com
slug: kindwise-com-agentic-access
source_filename: kindwise-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/kindwise-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 4\n    connected: 4\n  by_consequence:\n    write: 3\n    read: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v3/identification\n  method: post\n  operationId: createIdentification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/health_assessment\n  method: post\n  operationId: healthAssessment\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/identification/{access_token}\n  method: get\n  operationId: retrieveIdentification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/identification/{access_token}\n  method: delete\n  operationId: deleteIdentification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/usage_info\n  method: get\n  operationId: obtainUsageInfo\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/identification/{access_token}/feedback\n  method: post\n  operationId: sendFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/kb/plants/name_search\n  method: get\n  operationId: plantsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/kb/plants/{access_token}\n  method: get\n  operationId: plantDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kindwise-com/agentic-access/kindwise-com-agentic-access.yml
summary_line: 8 operations · 4 acting
tags:
- Artificial Intelligence
- Identification
- Plant
- Insect
- Mushroom
- Agriculture
---
