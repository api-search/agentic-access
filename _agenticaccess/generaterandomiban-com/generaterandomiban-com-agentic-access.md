---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 7
api_specs:
- filename: generaterandomiban-com-countries-api-openapi.yml
  format: yaml
  label: Random IBAN Generator Countries API
  slug: generaterandomiban-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generaterandomiban-com/openapi/generaterandomiban-com-countries-api-openapi.yml
- filename: generaterandomiban-com-generation-api-openapi.yml
  format: yaml
  label: Random IBAN Generator Generation API
  slug: generaterandomiban-com-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generaterandomiban-com/openapi/generaterandomiban-com-generation-api-openapi.yml
- filename: generaterandomiban-com-service-api-openapi.yml
  format: yaml
  label: Random IBAN Generator Service API
  slug: generaterandomiban-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generaterandomiban-com/openapi/generaterandomiban-com-service-api-openapi.yml
- filename: generaterandomiban-com-validation-api-openapi.yml
  format: yaml
  label: Random IBAN Generator Validation API
  slug: generaterandomiban-com-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generaterandomiban-com/openapi/generaterandomiban-com-validation-api-openapi.yml
consequence_counts:
  read: 7
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Random IBAN Generator Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Random IBAN Generator exposes 8 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Random IBAN Generator
provider_slug: generaterandomiban-com
slug: generaterandomiban-com-agentic-access
source_filename: generaterandomiban-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/generaterandomiban-com-countries-api-openapi.yml, openapi/generaterandomiban-com-generation-api-openapi.yml,\n  openapi/generaterandomiban-com-service-api-openapi.yml, openapi/generaterandomiban-com-validation-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 7\n    acting: 1\n  by_consequence:\n    read: 7\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /countries\n  method: get\n  operationId: listCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /countries/{code}\n  method: get\n  operationId: getCountry\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /generate/{country}\n  method: get\n  operationId: generateIbans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /generate\n  method: post\n  operationId: generateIbansBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: getServiceIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /validate/{iban}\n  method: get\n  operationId: validateIban\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /validate\n  method: post\n  operationId: validateIbanBody\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/generaterandomiban-com/agentic-access/generaterandomiban-com-agentic-access.yml
summary_line: 8 operations · 1 acting
tags:
- Finance
- Testing
- Utilities
- Open Source
---
