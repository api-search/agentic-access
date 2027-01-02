---
acting_count: 0
action_class_counts:
  connected: 3
api_specs:
- filename: intakra-com-accounts-api-openapi.yml
  format: yaml
  label: Intakra Accounts API
  slug: intakra-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intakra-com/openapi/intakra-com-accounts-api-openapi.yml
- filename: intakra-com-brief-api-openapi.yml
  format: yaml
  label: Intakra Brief API
  slug: intakra-com-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intakra-com/openapi/intakra-com-brief-api-openapi.yml
- filename: intakra-com-opportunities-api-openapi.yml
  format: yaml
  label: Intakra Opportunities API
  slug: intakra-com-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intakra-com/openapi/intakra-com-opportunities-api-openapi.yml
consequence_counts:
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Intakra Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'Intakra exposes 3 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Intakra
provider_slug: intakra-com
slug: intakra-com-agentic-access
source_filename: intakra-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/intakra-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 3\n  by_consequence:\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/brief\n  method: get\n  operationId: getBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/opportunities\n  method: get\n  operationId: listOpportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts\n  method: get\n  operationId: listAccounts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/intakra-com/agentic-access/intakra-com-agentic-access.yml
summary_line: 3 operations
tags:
- B2B
- Sales
- Marketing
- Account Monitoring
- Buying Signals
---
