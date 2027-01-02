---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 14
api_specs:
- filename: heimostudio-com-crypto-api-openapi.yml
  format: yaml
  label: Heimo Studio Crypto API
  slug: heimostudio-com-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-crypto-api-openapi.yml
- filename: heimostudio-com-demand-capture-api-openapi.yml
  format: yaml
  label: Heimo Studio Demand Capture API
  slug: heimostudio-com-demand-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-demand-capture-api-openapi.yml
- filename: heimostudio-com-due-diligence-api-openapi.yml
  format: yaml
  label: Heimo Studio Due Diligence API
  slug: heimostudio-com-due-diligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-due-diligence-api-openapi.yml
- filename: heimostudio-com-einvoice-api-openapi.yml
  format: yaml
  label: Heimo Studio Einvoice API
  slug: heimostudio-com-einvoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-einvoice-api-openapi.yml
- filename: heimostudio-com-eudr-api-openapi.yml
  format: yaml
  label: Heimo Studio Eudr API
  slug: heimostudio-com-eudr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-eudr-api-openapi.yml
- filename: heimostudio-com-financials-api-openapi.yml
  format: yaml
  label: Heimo Studio Financials API
  slug: heimostudio-com-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-financials-api-openapi.yml
- filename: heimostudio-com-iban-api-openapi.yml
  format: yaml
  label: Heimo Studio Iban API
  slug: heimostudio-com-iban-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-iban-api-openapi.yml
- filename: heimostudio-com-kyb-api-openapi.yml
  format: yaml
  label: Heimo Studio Kyb API
  slug: heimostudio-com-kyb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-kyb-api-openapi.yml
- filename: heimostudio-com-peppol-api-openapi.yml
  format: yaml
  label: Heimo Studio Peppol API
  slug: heimostudio-com-peppol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-peppol-api-openapi.yml
- filename: heimostudio-com-tenders-api-openapi.yml
  format: yaml
  label: Heimo Studio Tenders API
  slug: heimostudio-com-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-tenders-api-openapi.yml
- filename: heimostudio-com-vat-api-openapi.yml
  format: yaml
  label: Heimo Studio Vat API
  slug: heimostudio-com-vat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-vat-api-openapi.yml
- filename: heimostudio-com-x402-api-openapi.yml
  format: yaml
  label: Heimo Studio X402 API
  slug: heimostudio-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-x402-api-openapi.yml
consequence_counts:
  physical: 1
  read: 14
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Heimo Studio Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/validate_eu_vat_and_rules
operation_count: 33
overview: 'Heimo Studio exposes 33 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 18 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Heimo Studio
provider_slug: heimostudio-com
slug: heimostudio-com-agentic-access
source_filename: heimostudio-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: generated\nsource: openapi/eudr.json, openapi/kyb.json, openapi/peppol.json, openapi/risk.json, openapi/vat.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    acting: 19\n    connected: 14\n  by_consequence:\n    write: 18\n    read: 14\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /tools/check_eudr_coverage\n  method: post\n  operationId: check_eudr_coverage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/check_eudr_cn_scope\n\
  \  method: post\n  operationId: check_eudr_cn_scope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/get_eudr_country_risk\n  method: post\n  operationId: get_eudr_country_risk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/validate_eudr_geojson\n  method: post\n  operationId: validate_eudr_geojson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/eudr_preflight_assessment\n  method: post\n  operationId: eudr_preflight_assessment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/check_nordic_coverage\n  method: post\n  operationId: check_nordic_coverage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/search_nordic_companies\n  method: post\n  operationId: search_nordic_companies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/verify_nordic_company\n  method: post\n  operationId: verify_nordic_company\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/get_nordic_financials\n  method: post\n  operationId: get_nordic_financials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/full_due_diligence\n  method: post\n  operationId: full_due_diligence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/search_nordic_tenders\n  method: post\n  operationId: search_nordic_tenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /tools/preview_fi_company_batch\n  method: post\n  operationId: preview_fi_company_batch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/quote_fi_company_batch\n  method: post\n  operationId: quote_fi_company_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/resolve_fi_company_batch\n  method: post\n  operationId: resolve_fi_company_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/eu_supplier_onboarding_audit\n\
  \  method: post\n  operationId: eu_supplier_onboarding_audit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/quote_base_receipts\n  method: post\n  operationId: quote_base_receipts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/reconcile_base_x402_receipts\n  method: post\n  operationId: reconcile_base_x402_receipts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/check_peppol_coverage\n  method: post\n  operationId: check_peppol_coverage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/lookup_peppol_participant\n  method: post\n  operationId: lookup_peppol_participant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/validate_global_einvoice\n  method: post\n  operationId: validate_global_einvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/get_einvoice_mandate_route\n  method: post\n  operationId:\
  \ get_einvoice_mandate_route\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/request_custom_tool\n  method: post\n  operationId: request_custom_tool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/check_risk_coverage\n  method: post\n  operationId: check_risk_coverage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/get_funding_and_oi_snapshot\n  method: post\n  operationId: get_funding_and_oi_snapshot\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/evaluate_position_liquidation_risk\n  method: post\n  operationId: evaluate_position_liquidation_risk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/portfolio_risk_shield_audit\n  method: post\n  operationId: portfolio_risk_shield_audit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /tools/get_funding_arbitrage_scanner\n  method: post\n  operationId: get_funding_arbitrage_scanner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/get_perp_market_pulse\n  method: post\n  operationId: get_perp_market_pulse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/get_extreme_funding_alerts\n  method: post\n  operationId: get_extreme_funding_alerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/check_validator_coverage\n  method: post\n  operationId: check_validator_coverage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/validate_eu_vat_and_rules\n  method: post\n  operationId: validate_eu_vat_and_rules\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/validate_einvoice_xml\n  method: post\n  operationId: validate_einvoice_xml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/validate_nordic_payment_ids\n  method: post\n  operationId: validate_nordic_payment_ids\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/heimostudio-com/agentic-access/heimostudio-com-agentic-access.yml
summary_line: 33 operations · 19 acting
tags:
- Compliance
- Verification
- API
- AI
- Finance
---
