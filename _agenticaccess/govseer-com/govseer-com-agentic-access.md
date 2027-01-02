---
acting_count: 2
action_class_counts:
  acting: 2
api_specs:
- filename: govseer-com-labels-api-openapi.yml
  format: yaml
  label: Govseer Labels API
  slug: govseer-com-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-labels-api-openapi.yml
- filename: govseer-com-marketplaces-api-openapi.yml
  format: yaml
  label: Govseer Marketplaces API
  slug: govseer-com-marketplaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-marketplaces-api-openapi.yml
- filename: govseer-com-shipping-api-openapi.yml
  format: yaml
  label: Govseer Shipping API
  slug: govseer-com-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-shipping-api-openapi.yml
- filename: govseer-com-sds-api-openapi.yml
  format: yaml
  label: Govseer Safety Data Sheets API
  slug: govseer-com-sds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-sds-api-openapi.yml
- filename: govseer-com-cpsc-certificates-api-openapi.yml
  format: yaml
  label: Govseer CPSC Certificates API
  slug: govseer-com-cpsc-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-cpsc-certificates-api-openapi.yml
- filename: govseer-com-upcoming-rules-api-openapi.yml
  format: yaml
  label: Govseer Upcoming Rules API
  slug: govseer-com-upcoming-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-upcoming-rules-api-openapi.yml
consequence_counts:
  safety-critical: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Govseer Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/check
operation_count: 2
overview: 'Govseer exposes 2 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 write and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Govseer
provider_slug: govseer-com
slug: govseer-com-agentic-access
source_filename: govseer-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/govseer-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 2\n  by_action_class:\n    acting: 2\n  by_consequence:\n    safety-critical: 1\n    write: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/check\n  method: post\n  operationId: checkSheet\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/marketplace-fields\n  method: post\n  operationId: marketplaceFields\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/govseer-com/agentic-access/govseer-com-agentic-access.yml
summary_line: 2 operations · 2 acting · 1 human-in-the-loop
tags:
- Company
- Compliance
- Packaging
- Hazard Labels
- Safety Data Sheets
- Shipping
- Product Safety
---
