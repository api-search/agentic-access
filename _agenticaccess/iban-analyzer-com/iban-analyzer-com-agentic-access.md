---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 5
api_specs:
- filename: iban-analyzer-com-free-api-openapi.yml
  format: yaml
  label: IBAN Analyzer Free API
  slug: iban-analyzer-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iban-analyzer-com/openapi/iban-analyzer-com-free-api-openapi.yml
- filename: iban-analyzer-com-lookup-api-openapi.yml
  format: yaml
  label: IBAN Analyzer Lookup API
  slug: iban-analyzer-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iban-analyzer-com/openapi/iban-analyzer-com-lookup-api-openapi.yml
- filename: iban-analyzer-com-reference-api-openapi.yml
  format: yaml
  label: IBAN Analyzer Reference API
  slug: iban-analyzer-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iban-analyzer-com/openapi/iban-analyzer-com-reference-api-openapi.yml
consequence_counts:
  read: 5
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: IBAN Analyzer Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'IBAN Analyzer exposes 7 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: IBAN Analyzer
provider_slug: iban-analyzer-com
slug: iban-analyzer-com-agentic-access
source_filename: iban-analyzer-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/iban-analyzer-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 2\n    connected: 5\n  by_consequence:\n    write: 2\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/analyze\n  method: post\n  operationId: analyzeIbans\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/validate\n  method: post\n  operationId: validateIbans\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bic/{bic}\n  method: get\n  operationId: getBankByBic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/countries\n  method: get\n  operationId: listCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/countries/{code}\n  method: get\n  operationId: getCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/analyze\n  method: post\n  operationId: publicAnalyze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/supported-countries\n  method: get\n  operationId: publicSupportedCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/iban-analyzer-com/agentic-access/iban-analyzer-com-agentic-access.yml
summary_line: 7 operations · 2 acting
tags:
- Finance
- Banking
- Validation
- API
- Open-Source
---
