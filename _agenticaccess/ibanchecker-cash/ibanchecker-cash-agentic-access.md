---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: ibanchecker-cash-extract-api-openapi.yml
  format: yaml
  label: IBAN Checker Extract API
  slug: ibanchecker-cash-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibanchecker-cash/openapi/ibanchecker-cash-extract-api-openapi.yml
- filename: ibanchecker-cash-formats-api-openapi.yml
  format: yaml
  label: IBAN Checker Formats API
  slug: ibanchecker-cash-formats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibanchecker-cash/openapi/ibanchecker-cash-formats-api-openapi.yml
- filename: ibanchecker-cash-swift-api-openapi.yml
  format: yaml
  label: IBAN Checker Swift API
  slug: ibanchecker-cash-swift-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibanchecker-cash/openapi/ibanchecker-cash-swift-api-openapi.yml
- filename: ibanchecker-cash-validate-api-openapi.yml
  format: yaml
  label: IBAN Checker Validate API
  slug: ibanchecker-cash-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibanchecker-cash/openapi/ibanchecker-cash-validate-api-openapi.yml
consequence_counts:
  read: 4
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: IBAN Checker Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'IBAN Checker exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: IBAN Checker
provider_slug: ibanchecker-cash
slug: ibanchecker-cash-agentic-access
source_filename: ibanchecker-cash-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/ibanchecker-cash-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 4\n    acting: 1\n  by_consequence:\n    read: 4\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /validate\n  method: post\n  operationId: validateIban\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /validate/bulk\n  method: post\n  operationId: validateIbansBulk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extract\n  method: post\n\
  \  operationId: extractIbans\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /formats/{country}\n  method: get\n  operationId: getIbanFormat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /swift/{bic}\n  method: get\n  operationId: lookupBic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ibanchecker-cash/agentic-access/ibanchecker-cash-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Company
- Finance
- Banking
- Validation
---
