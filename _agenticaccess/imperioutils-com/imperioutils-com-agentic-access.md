---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 16
api_specs:
- filename: imperioutils-com-demo-pubblica-api-openapi.yml
  format: yaml
  label: Imperio Demo pubblica API
  slug: imperioutils-com-demo-pubblica-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperioutils-com/openapi/imperioutils-com-demo-pubblica-api-openapi.yml
- filename: imperioutils-com-health-api-openapi.yml
  format: yaml
  label: Imperio Health API
  slug: imperioutils-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperioutils-com/openapi/imperioutils-com-health-api-openapi.yml
- filename: imperioutils-com-mcp-api-openapi.yml
  format: yaml
  label: Imperio MCP API
  slug: imperioutils-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperioutils-com/openapi/imperioutils-com-mcp-api-openapi.yml
- filename: imperioutils-com-registry-api-openapi.yml
  format: yaml
  label: Imperio Registry API
  slug: imperioutils-com-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperioutils-com/openapi/imperioutils-com-registry-api-openapi.yml
- filename: imperioutils-com-tool-api-openapi.yml
  format: yaml
  label: Imperio Tool API
  slug: imperioutils-com-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperioutils-com/openapi/imperioutils-com-tool-api-openapi.yml
- filename: imperioutils-com-webhookcapture-api-openapi.yml
  format: yaml
  label: Imperio Webhook Capture API
  slug: imperioutils-com-webhookcapture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperioutils-com/openapi/imperioutils-com-webhookcapture-api-openapi.yml
consequence_counts:
  physical: 2
  read: 16
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Imperio Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /python/italian/iva/reverse-charge
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /python/italian/iva/split-payment
operation_count: 39
overview: 'Imperio exposes 39 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 21 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Imperio
provider_slug: imperioutils-com
slug: imperioutils-com-agentic-access
source_filename: imperioutils-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/imperioutils-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    connected: 16\n    acting: 23\n  by_consequence:\n    read: 16\n    write: 21\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /status\n  method: get\n  operationId: HealthController_getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: HealthController_getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /metrics\n  method: get\n  operationId: HealthController_getMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /registry/tools\n  method: get\n  operationId: RegistryController_listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /registry/tools/{slug}\n  method: get\n  operationId: RegistryController_getTool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /registry/demo/{slug}\n  method: post\n  operationId: runPublicDemo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: McpController_rpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: McpController_sse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: delete\n  operationId: McpController_chiusuraSessione\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wh/{binId}\n  method: get\n  operationId: WebhookCaptureController_captureWebhook_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wh/{binId}\n  method: post\n  operationId: WebhookCaptureController_captureWebhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wh/{binId}\n  method: put\n  operationId: WebhookCaptureController_captureWebhook_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wh/{binId}\n  method: delete\n  operationId: WebhookCaptureController_captureWebhook_delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wh/{binId}\n  method: patch\n  operationId: WebhookCaptureController_captureWebhook_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wh/{binId}\n  method: options\n  operationId: WebhookCaptureController_captureWebhook_options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wh/{binId}\n  method: head\n  operationId: WebhookCaptureController_captureWebhook_head\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /python/italian/codice-fiscale/validate\n  method: post\n  operationId: validate_codice_fiscale\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /python/italian/codice-fiscale/generate\n  method: post\n  operationId: generate_codice_fiscale\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /python/italian/partita-iva/validate\n  method: post\n  operationId: validate_partita_iva\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /python/italian/iban/validate\n  method: post\n  operationId: validate_iban\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /python/italian/cap/lookup\n  method: post\n  operationId: lookup_cap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /python/italian/pec/validate\n  method: post\n  operationId: validate_pec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /python/italian/ateco/lookup\n  method: post\n  operationId: lookup_ateco\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /python/italian/ateco/search\n  method: post\n  operationId: search_ateco\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /python/italian/forfettario/calculate\n  method: post\n  operationId: calc_forfettario\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /python/italian/fattura-pa/parse\n  method: post\n  operationId: parse_fatturapa\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /python/italian/fattura-pa/parse-verify\n  method: post\n  operationId: parse_verify_fatturapa\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /python/italian/iva/calcola\n  method: post\n  operationId: calc_iva\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /python/italian/iva/reverse-charge\n  method: post\n  operationId: calc_reverse_charge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /python/italian/iva/split-payment\n  method: post\n  operationId: calc_split_payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /python/italian/imu/calculate\n  method: post\n  operationId: calc_imu\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /python/italian/f24/compose\n  method: post\n  operationId: compose_f24\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /python/italian/intrastat/periodicity\n  method: post\n  operationId: intrastat_periodicity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /python/italian/intrastat/compose\n  method: post\n  operationId: intrastat_compose\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /python/italian/intrastat/reference\n  method: post\n  operationId: intrastat_reference\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /python/italian/nis2/tipologie\n  method: post\n  operationId: nis2_tipologie\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /python/italian/nis2/valuta\n  method: post\n  operationId: nis2_ambito\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /python/italian/nis2/reference\n  method: post\n  operationId: nis2_reference\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /python/trust/verify-payee\n  method: post\n  operationId: verify_payee\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/imperioutils-com/agentic-access/imperioutils-com-agentic-access.yml
summary_line: 39 operations · 23 acting
tags:
- Finance
- Tax
- Fraud Prevention
- Italy
---
