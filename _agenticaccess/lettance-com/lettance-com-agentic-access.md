---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: lettance-com-openapi.json
  format: json
  label: Lettance Public API
  slug: lettance-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lettance-com/openapi/lettance-com-openapi.json
- filename: lettance-com-address-check-api-openapi.yml
  format: yaml
  label: lettance-com Address check API
  slug: lettance-com-address-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lettance-com/openapi/lettance-com-address-check-api-openapi.yml
- filename: lettance-com-compare-and-market-api-openapi.yml
  format: yaml
  label: lettance-com Compare and market API
  slug: lettance-com-compare-and-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lettance-com/openapi/lettance-com-compare-and-market-api-openapi.yml
- filename: lettance-com-councils-api-openapi.yml
  format: yaml
  label: lettance-com Councils API
  slug: lettance-com-councils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lettance-com/openapi/lettance-com-councils-api-openapi.yml
- filename: lettance-com-rental-plan-api-openapi.yml
  format: yaml
  label: lettance-com Rental plan API
  slug: lettance-com-rental-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lettance-com/openapi/lettance-com-rental-plan-api-openapi.yml
- filename: lettance-com-rules-api-openapi.yml
  format: yaml
  label: lettance-com Rules API
  slug: lettance-com-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lettance-com/openapi/lettance-com-rules-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: lettance-com Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'lettance-com exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: lettance-com
provider_slug: lettance-com
slug: lettance-com-agentic-access
source_filename: lettance-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-10-30'\nmethod: generated\nsource: openapi/lettance-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/check\n  method: get\n  operationId: checkAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/plan\n  method: get\n  operationId: planRental\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/plan/calendar\n  method: get\n  operationId: planRentalCalendar\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare\n  method: get\n  operationId: compareAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/area-market\n  method: get\n  operationId: getAreaMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/councils\n  method: get\n  operationId: listCouncils\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/councils/{slug}\n  method: get\n  operationId: getCouncilLicensing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /api/v1/rules\n  method: get\n  operationId: searchRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rules/{id}\n  method: get\n  operationId: getRule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lettance-com/agentic-access/lettance-com-agentic-access.yml
summary_line: 9 operations
tags:
- Company
- Leasing
- Subscription
- Automation
---
