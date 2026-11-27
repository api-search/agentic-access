---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 6
api_specs:
- filename: listnr-agent-api-openapi.yml
  format: yaml
  label: Listnr Agent API
  slug: listnr-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listnr/openapi/listnr-agent-api-openapi.yml
- filename: listnr-billing-api-openapi.yml
  format: yaml
  label: Listnr Billing API
  slug: listnr-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listnr/openapi/listnr-billing-api-openapi.yml
- filename: listnr-catalog-api-openapi.yml
  format: yaml
  label: Listnr Catalog API
  slug: listnr-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listnr/openapi/listnr-catalog-api-openapi.yml
consequence_counts:
  read: 6
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Listnr Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Listnr exposes 8 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Listnr
provider_slug: listnr
slug: listnr-agentic-access
source_filename: listnr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/listnr-agent-api-openapi.yml, openapi/listnr-billing-api-openapi.yml, openapi/listnr-catalog-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 6\n    acting: 2\n  by_consequence:\n    read: 6\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getApiRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos\n  method: get\n  operationId: listStudioVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:write\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: exchangeStudioToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /handoffs\n  method: post\n  operationId: createStudioHandoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pricing\n  method: get\n  operationId: getStudioPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools\n  method: get\n  operationId:\
  \ listStudioTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/{toolId}\n  method: get\n  operationId: getStudioTool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pages\n  method: get\n  operationId: listStudioPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/listnr/agentic-access/listnr-agentic-access.yml
summary_line: 8 operations · 2 acting
tags:
- Artificial Intelligence
- Text-to-Speech
- Voice
- Speech Synthesis
- Audio
- Voiceover
---
