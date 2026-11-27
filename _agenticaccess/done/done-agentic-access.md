---
acting_count: 20
action_class_counts:
  acting: 20
api_specs:
- filename: done-asn-lookup-api-openapi.yml
  format: yaml
  label: _done asn lookup API
  slug: done-asn-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-asn-lookup-api-openapi.yml
- filename: done-data-api-openapi.yml
  format: yaml
  label: _done Data API
  slug: done-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-data-api-openapi.yml
- filename: done-directory-submission-api-openapi.yml
  format: yaml
  label: _done directory submission API
  slug: done-directory-submission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-directory-submission-api-openapi.yml
- filename: done-dmarc-api-openapi.yml
  format: yaml
  label: _done Dmarc API
  slug: done-dmarc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-dmarc-api-openapi.yml
- filename: done-ens-api-openapi.yml
  format: yaml
  label: _done Ens API
  slug: done-ens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-ens-api-openapi.yml
- filename: done-hacker-news-api-openapi.yml
  format: yaml
  label: _done hacker news API
  slug: done-hacker-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-hacker-news-api-openapi.yml
- filename: done-http-request-api-openapi.yml
  format: yaml
  label: _done http request API
  slug: done-http-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-http-request-api-openapi.yml
- filename: done-json-api-openapi.yml
  format: yaml
  label: _done JSON API
  slug: done-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-json-api-openapi.yml
- filename: done-leetspeak-api-openapi.yml
  format: yaml
  label: _done Leetspeak API
  slug: done-leetspeak-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-leetspeak-api-openapi.yml
- filename: done-mortgage-calculator-api-openapi.yml
  format: yaml
  label: _done mortgage calculator API
  slug: done-mortgage-calculator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-mortgage-calculator-api-openapi.yml
- filename: done-ocr-api-openapi.yml
  format: yaml
  label: _done Ocr API
  slug: done-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-ocr-api-openapi.yml
- filename: done-port-scanner-api-openapi.yml
  format: yaml
  label: _done port scanner API
  slug: done-port-scanner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-port-scanner-api-openapi.yml
- filename: done-qr-code-api-openapi.yml
  format: yaml
  label: _done qr code API
  slug: done-qr-code-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-qr-code-api-openapi.yml
- filename: done-seo-api-openapi.yml
  format: yaml
  label: _done Seo API
  slug: done-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-seo-api-openapi.yml
- filename: done-sha256-hash-api-openapi.yml
  format: yaml
  label: _done sha256 hash API
  slug: done-sha256-hash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-sha256-hash-api-openapi.yml
- filename: done-shopify-rank-api-openapi.yml
  format: yaml
  label: _done shopify rank API
  slug: done-shopify-rank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-shopify-rank-api-openapi.yml
- filename: done-validation-api-openapi.yml
  format: yaml
  label: _done Validation API
  slug: done-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-validation-api-openapi.yml
- filename: done-website-screenshot-api-openapi.yml
  format: yaml
  label: _done website screenshot API
  slug: done-website-screenshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-website-screenshot-api-openapi.yml
- filename: done-network-api-openapi.yml
  format: yaml
  label: _done Network API
  slug: done-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/done/openapi/done-network-api-openapi.yml
consequence_counts:
  physical: 4
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: _done Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /calculate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /status
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /submit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /verify
operation_count: 20
overview: '_done exposes 20 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 write and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: _done
provider_slug: done
slug: done-agentic-access
source_filename: done-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/done-asn-lookup-api-openapi.yml, openapi/done-data-api-openapi.yml, openapi/done-directory-submission-api-openapi.yml,\n  openapi/done-dmarc-api-openapi.yml, openapi/done-ens-api-openapi.yml, openapi/done-hacker-news-api-openapi.yml,\n  openapi/done-http-request-api-openapi.yml, openapi/done-json-api-openapi.yml, openapi/done-leetspeak-api-openapi.yml,\n  openapi/done-mortgage-calculator-api-openapi.yml, openapi/done-network-api-openapi.yml, openapi/done-ocr-api-openapi.yml,\n  openapi/done-port-scanner-api-openapi.yml, openapi/done-qr-code-api-openapi.yml, openapi/done-seo-api-openapi.yml,\n  openapi/done-sha256-hash-api-openapi.yml, openapi/done-shopify-rank-api-openapi.yml, openapi/done-validation-api-openapi.yml,\n  openapi/done-website-screenshot-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing\
  \ this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    acting: 20\n  by_consequence:\n    write: 16\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /lookup\n  method: post\n  operationId: handler_lookup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cpi\n  method: post\n  operationId: handler_cpi_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /submit\n  method: post\n  operationId:\
  \ handler_submit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /status\n  method: post\n  operationId: status_handler_status_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dmarc-lookup\n  method: post\n  operationId: handler_dmarc_lookup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /resolve\n  method: post\n  operationId: handler_resolve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fetch\n  method: post\n  operationId: handler_fetch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /curl\n  method: post\n  operationId: handler_curl_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /json\n  method: post\n  operationId: handler_json_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /translate\n  method: post\n  operationId: handler_translate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calculate\n  method: post\n  operationId: handler_calculate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify\n  method: post\n  operationId: verify_email_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /read\n  method: post\n  operationId: handler_read_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /scan\n  method: post\n  operationId: scan_scan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate\n  method: post\n  operationId: generate_generate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extract\n  method: post\n  operationId: handler_extract_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /hash\n  method: post\n  operationId: handler_hash_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rank\n  method: post\n  operationId: handler_rank_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /check\n  method: post\n  operationId: handler_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /capture\n  method: post\n  operationId: handler_capture_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/done/agentic-access/done-agentic-access.yml
summary_line: 20 operations · 20 acting
tags:
- Developer Tools
- Utility APIs
- AI Agents
- Agent-Native
- x402
- Pay-per-call
- Web3
- Crypto Payments
- DNS
- Domains
- Email Security
- Network Security
- SEO
- OCR
- Data
- fintech-calculators
---
