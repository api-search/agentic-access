---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 20
api_specs:
- filename: howtoromania-io-billing-api-openapi.yml
  format: yaml
  label: HowToRomania Billing API
  slug: howtoromania-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-billing-api-openapi.yml
- filename: howtoromania-io-bnr-rates-free-api-openapi.yml
  format: yaml
  label: HowToRomania BNR rates (free) API
  slug: howtoromania-io-bnr-rates-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-bnr-rates-free-api-openapi.yml
- filename: howtoromania-io-companies-api-openapi.yml
  format: yaml
  label: HowToRomania Companies API
  slug: howtoromania-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-companies-api-openapi.yml
- filename: howtoromania-io-courts-api-openapi.yml
  format: yaml
  label: HowToRomania Courts API
  slug: howtoromania-io-courts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-courts-api-openapi.yml
- filename: howtoromania-io-e-factura-api-openapi.yml
  format: yaml
  label: HowToRomania E Factura API
  slug: howtoromania-io-e-factura-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-e-factura-api-openapi.yml
- filename: howtoromania-io-keys-api-openapi.yml
  format: yaml
  label: HowToRomania Keys API
  slug: howtoromania-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-keys-api-openapi.yml
- filename: howtoromania-io-legislation-api-openapi.yml
  format: yaml
  label: HowToRomania Legislation API
  slug: howtoromania-io-legislation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-legislation-api-openapi.yml
- filename: howtoromania-io-me-api-openapi.yml
  format: yaml
  label: HowToRomania Me API
  slug: howtoromania-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-me-api-openapi.yml
- filename: howtoromania-io-pricing-api-openapi.yml
  format: yaml
  label: HowToRomania Pricing API
  slug: howtoromania-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-pricing-api-openapi.yml
- filename: howtoromania-io-validation-api-openapi.yml
  format: yaml
  label: HowToRomania Validation API
  slug: howtoromania-io-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-validation-api-openapi.yml
- filename: howtoromania-io-base-data-free-api-openapi.yml
  format: yaml
  label: HowToRomania Base data (free) API
  slug: howtoromania-io-base-data-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-base-data-free-api-openapi.yml
consequence_counts:
  physical: 3
  read: 20
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HowToRomania Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/efactura/generate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/efactura/parse
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/efactura/pdf
operation_count: 24
overview: 'HowToRomania exposes 24 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 1 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HowToRomania
provider_slug: howtoromania-io
slug: howtoromania-io-agentic-access
source_filename: howtoromania-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/howtoromania-io-bnr-rates-free-api-openapi.yml, openapi/howtoromania-io-companies-api-openapi.yml,\n  openapi/howtoromania-io-courts-api-openapi.yml, openapi/howtoromania-io-e-factura-api-openapi.yml,\n  openapi/howtoromania-io-keys-api-openapi.yml, openapi/howtoromania-io-legislation-api-openapi.yml,\n  openapi/howtoromania-io-me-api-openapi.yml, openapi/howtoromania-io-pricing-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 20\n    acting: 4\n  by_consequence:\n    read: 20\n    physical: 3\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/rates/fx\n  method: get\n  operationId: rates_fx\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rates/fx/history\n  method: get\n  operationId: rates_fx_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rates/robor\n  method: get\n  operationId: rates_robor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rates/robor/history\n  method: get\n  operationId: rates_robor_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rates/ircc\n  method: get\n  operationId: rates_ircc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/rates/ircc/history\n  method: get\n  operationId: rates_ircc_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company/{cui}\n  method: get\n  operationId: lookup_company\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company/{cui}/financials\n  method: get\n  operationId: get_company_financials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company/{cui}/representatives\n  method: get\n  operationId: get_company_representatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company/{cui}/risk-report\n  method: get\n  operationId:\
  \ get_company_risk_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company/{cui}/court-cases\n  method: get\n  operationId: get_company_court_cases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/court-cases/{caseNumber}\n  method: get\n  operationId: get_court_case\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/efactura/validate\n  method: post\n  operationId: validate_efactura\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/efactura/generate\n  method: post\n  operationId: generate_efactura\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/efactura/parse\n  method: post\n  operationId: parse_efactura\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/efactura/pdf\n  method: post\n  operationId: efactura_to_pdf\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys\n  method: post\n  operationId: create_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/legislation/search\n  method: get\n  operationId: search_legislation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/legislation/act/{id}\n  method: get\n  operationId: get_legal_act\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/legislation/act/{id}/article/{n}\n  method: get\n  operationId: get_legal_article\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/legislation/act/{id}/history\n  method: get\n  operationId: get_legal_act_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/legislation/new\n  method: get\n  operationId: get_new_legal_acts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pricing\n  method: get\n  operationId: pricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/howtoromania-io/agentic-access/howtoromania-io-agentic-access.yml
summary_line: 24 operations · 4 acting
tags:
- Company
- Data
- Finance
- Legal
- Artificial Intelligence
---
