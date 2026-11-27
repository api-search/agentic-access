---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 7
api_specs:
- filename: nashboard-ai-flywheel-api-openapi.yml
  format: yaml
  label: Nashboard Flywheel API
  slug: nashboard-ai-flywheel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nashboard-ai/openapi/nashboard-ai-flywheel-api-openapi.yml
- filename: nashboard-ai-key-management-api-openapi.yml
  format: yaml
  label: Nashboard Key Management API
  slug: nashboard-ai-key-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nashboard-ai/openapi/nashboard-ai-key-management-api-openapi.yml
- filename: nashboard-ai-merchant-enrichment-api-openapi.yml
  format: yaml
  label: Nashboard Merchant Enrichment API
  slug: nashboard-ai-merchant-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nashboard-ai/openapi/nashboard-ai-merchant-enrichment-api-openapi.yml
- filename: nashboard-ai-public-api-openapi.yml
  format: yaml
  label: Nashboard Public API
  slug: nashboard-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nashboard-ai/openapi/nashboard-ai-public-api-openapi.yml
- filename: nashboard-ai-receipt-ocr-api-openapi.yml
  format: yaml
  label: Nashboard Receipt OCR API
  slug: nashboard-ai-receipt-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nashboard-ai/openapi/nashboard-ai-receipt-ocr-api-openapi.yml
- filename: nashboard-ai-self-serve-api-openapi.yml
  format: yaml
  label: Nashboard Self Serve API
  slug: nashboard-ai-self-serve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nashboard-ai/openapi/nashboard-ai-self-serve-api-openapi.yml
- filename: nashboard-ai-usage-sla-api-openapi.yml
  format: yaml
  label: Nashboard Usage & SLA API
  slug: nashboard-ai-usage-sla-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nashboard-ai/openapi/nashboard-ai-usage-sla-api-openapi.yml
- filename: nashboard-ai-webhooks-api-openapi.yml
  format: yaml
  label: Nashboard Webhooks API
  slug: nashboard-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nashboard-ai/openapi/nashboard-ai-webhooks-api-openapi.yml
consequence_counts:
  read: 7
  safety-critical: 1
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Nashboard Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/keys/{id}
operation_count: 19
overview: 'Nashboard exposes 19 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 11 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nashboard
provider_slug: nashboard-ai
slug: nashboard-ai-agentic-access
source_filename: nashboard-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nashboard-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    acting: 12\n    connected: 7\n  by_consequence:\n    write: 11\n    read: 7\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/b2b/signup\n  method: post\n  operationId: b2bSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/enrich/transaction\n  method: post\n  operationId: enrichTransaction\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/enrich/bulk\n  method: post\n  operationId: enrichBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/receipts\n  method: post\n  operationId: uploadReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/receipts\n  method: get\n  operationId: listReceipts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipts/{id}\n  method: get\n  operationId: getReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipts/{id}\n  method: delete\n  operationId: deleteReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/receipts:parse\n  method: post\n  operationId: resolveReceiptLineItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}\n  method: patch\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}\n\
  \  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys\n  method: post\n  operationId: createKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys\n  method: get\n  operationId: listKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/{id}\n  method: delete\n  operationId: revokeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/corrections\n  method: post\n  operationId: submitCorrection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/sla\n  method: get\n  operationId: getSla\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/benchmarks\n  method: get\n  operationId: getBenchmarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nashboard-ai/agentic-access/nashboard-ai-agentic-access.yml
summary_line: 19 operations · 12 acting · 1 human-in-the-loop
tags:
- Finance
- Personal Finance
- iOS
- Artificial Intelligence
- Privacy
---
