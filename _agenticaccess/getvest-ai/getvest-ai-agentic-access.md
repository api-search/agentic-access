---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 6
api_specs:
- filename: getvest-ai-claim-api-openapi.yml
  format: yaml
  label: Vest Claim API
  slug: getvest-ai-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getvest-ai/openapi/getvest-ai-claim-api-openapi.yml
- filename: getvest-ai-estimate-api-openapi.yml
  format: yaml
  label: Vest Estimate API
  slug: getvest-ai-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getvest-ai/openapi/getvest-ai-estimate-api-openapi.yml
- filename: getvest-ai-stack-api-openapi.yml
  format: yaml
  label: Vest Stack API
  slug: getvest-ai-stack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getvest-ai/openapi/getvest-ai-stack-api-openapi.yml
- filename: getvest-ai-submit-tool-api-openapi.yml
  format: yaml
  label: Vest Submit Tool API
  slug: getvest-ai-submit-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getvest-ai/openapi/getvest-ai-submit-tool-api-openapi.yml
- filename: getvest-ai-tools-api-openapi.yml
  format: yaml
  label: Vest Tools API
  slug: getvest-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getvest-ai/openapi/getvest-ai-tools-api-openapi.yml
- filename: getvest-ai-wallet-api-openapi.yml
  format: yaml
  label: Vest Wallet API
  slug: getvest-ai-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getvest-ai/openapi/getvest-ai-wallet-api-openapi.yml
consequence_counts:
  read: 6
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vest Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Vest exposes 8 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vest
provider_slug: getvest-ai
slug: getvest-ai-agentic-access
source_filename: getvest-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/getvest-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 6\n    acting: 2\n  by_consequence:\n    read: 6\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/tools\n  method: get\n  operationId: searchTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/{slug}\n  method: get\n  operationId: getTool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/{slug}/link\n  method:\
  \ post\n  operationId: getVestLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/estimate\n  method: get\n  operationId: getCashbackEstimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/wallet\n  method: get\n  operationId: getWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stack\n  method: get\n  operationId: getStack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/submit-tool\n  method: post\n  operationId: submitTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/claim\n  method: post\n  operationId: claimAnonSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/getvest-ai/agentic-access/getvest-ai-agentic-access.yml
summary_line: 8 operations · 2 acting
tags:
- Partnerships
- Growth Platform
- Channel Management
- Marketplace Integration
---
