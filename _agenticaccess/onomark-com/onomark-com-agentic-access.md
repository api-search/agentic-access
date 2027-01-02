---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 6
api_specs:
- filename: onomark-com-bundles-api-openapi.yml
  format: yaml
  label: ONOMARK Bundles API
  slug: onomark-com-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-bundles-api-openapi.yml
- filename: onomark-com-companies-api-openapi.yml
  format: yaml
  label: ONOMARK Companies API
  slug: onomark-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-companies-api-openapi.yml
- filename: onomark-com-compliance-api-openapi.yml
  format: yaml
  label: ONOMARK Compliance API
  slug: onomark-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-compliance-api-openapi.yml
- filename: onomark-com-procurement-api-openapi.yml
  format: yaml
  label: ONOMARK Procurement API
  slug: onomark-com-procurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-procurement-api-openapi.yml
- filename: onomark-com-trademarks-api-openapi.yml
  format: yaml
  label: ONOMARK Trademarks API
  slug: onomark-com-trademarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-trademarks-api-openapi.yml
- filename: onomark-com-validation-api-openapi.yml
  format: yaml
  label: ONOMARK Validation API
  slug: onomark-com-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-validation-api-openapi.yml
consequence_counts:
  read: 6
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ONOMARK Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'ONOMARK exposes 10 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ONOMARK
provider_slug: onomark-com
slug: onomark-com-agentic-access
source_filename: onomark-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/onomark-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 6\n    acting: 4\n  by_consequence:\n    read: 6\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/validate/vat\n  method: post\n  operationId: validateVat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/validate/iban\n  method: post\n  operationId: validateIban\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/validate/email\n  method:\
  \ post\n  operationId: validateEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bundle/sme\n  method: post\n  operationId: bundleSme\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trademarks/search\n  method: post\n  operationId: searchTrademarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trademarks/check\n  method: post\n  operationId: checkTrademarks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trademarks/logo-check\n  method: post\n  operationId: checkTrademarkLogo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/uk-lookup\n  method: post\n  operationId: lookupUkCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/procurement/co-tenders\n  method: post\n  operationId: searchCoTenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compliance/pe-sanctions\n  method: post\n  operationId: checkPeSanctions\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/onomark-com/agentic-access/onomark-com-agentic-access.yml
summary_line: 10 operations · 4 acting
tags:
- Trademarks
- Brand Protection
- VAT Validation
- IBAN Validation
- Email Verification
- Name Check
- VIES
- Europe
---
