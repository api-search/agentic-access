---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 16
api_specs:
- filename: patchwell-io-account-api-openapi.yml
  format: yaml
  label: Patchwell Account API
  slug: patchwell-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-account-api-openapi.yml
- filename: patchwell-io-batches-api-openapi.yml
  format: yaml
  label: Patchwell Batches API
  slug: patchwell-io-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-batches-api-openapi.yml
- filename: patchwell-io-clean-data-api-openapi.yml
  format: yaml
  label: Patchwell Clean Data API
  slug: patchwell-io-clean-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-clean-data-api-openapi.yml
- filename: patchwell-io-clip-api-openapi.yml
  format: yaml
  label: Patchwell Clip API
  slug: patchwell-io-clip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-clip-api-openapi.yml
- filename: patchwell-io-credits-api-openapi.yml
  format: yaml
  label: Patchwell Credits API
  slug: patchwell-io-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-credits-api-openapi.yml
- filename: patchwell-io-export-api-openapi.yml
  format: yaml
  label: Patchwell Export API
  slug: patchwell-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-export-api-openapi.yml
- filename: patchwell-io-jobs-api-openapi.yml
  format: yaml
  label: Patchwell Jobs API
  slug: patchwell-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-jobs-api-openapi.yml
- filename: patchwell-io-me-api-openapi.yml
  format: yaml
  label: Patchwell Me API
  slug: patchwell-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-me-api-openapi.yml
- filename: patchwell-io-presets-api-openapi.yml
  format: yaml
  label: Patchwell Presets API
  slug: patchwell-io-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-presets-api-openapi.yml
- filename: patchwell-io-quotes-api-openapi.yml
  format: yaml
  label: Patchwell Quotes API
  slug: patchwell-io-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-quotes-api-openapi.yml
- filename: patchwell-io-rename-api-openapi.yml
  format: yaml
  label: Patchwell Rename API
  slug: patchwell-io-rename-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-rename-api-openapi.yml
- filename: patchwell-io-research-api-openapi.yml
  format: yaml
  label: Patchwell Research API
  slug: patchwell-io-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-research-api-openapi.yml
- filename: patchwell-io-run-api-openapi.yml
  format: yaml
  label: Patchwell Run API
  slug: patchwell-io-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-run-api-openapi.yml
- filename: patchwell-io-status-api-openapi.yml
  format: yaml
  label: Patchwell Status API
  slug: patchwell-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-status-api-openapi.yml
- filename: patchwell-io-tools-api-openapi.yml
  format: yaml
  label: Patchwell Tools API
  slug: patchwell-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-tools-api-openapi.yml
- filename: patchwell-io-transcribe-api-openapi.yml
  format: yaml
  label: Patchwell Transcribe API
  slug: patchwell-io-transcribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-transcribe-api-openapi.yml
- filename: patchwell-io-webhooks-api-openapi.yml
  format: yaml
  label: Patchwell Webhooks API
  slug: patchwell-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 16
  safety-critical: 3
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Patchwell Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/batches/{bid}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/clean_data/only_new/{state}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/jobs/{job_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhooks/deliveries/{delivery_id}/redeliver
operation_count: 32
overview: 'Patchwell exposes 32 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 12 write, 1 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Patchwell
provider_slug: patchwell-io
slug: patchwell-io-agentic-access
source_filename: patchwell-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/patchwell-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 16\n    acting: 16\n  by_consequence:\n    read: 16\n    write: 12\n    safety-critical: 3\n    physical: 1\n  human_in_the_loop_required: 3\noperations:\n- path: /v1/tools\n  method: get\n  operationId: list_tools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/{tool}\n  method: get\n  operationId: describe_tool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/run/{tool}\n  method: post\n  operationId: run_tool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credits/trial\n  method: post\n  operationId: create_trial_key\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/privacy\n  method: get\n  operationId: get_privacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/privacy\n  method: post\n  operationId: set_privacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credits/balance\n  method: get\n  operationId: get_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: get_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status/feed\n  method: get\n  operationId: get_status_feed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transcribe\n  method: post\n  operationId: transcribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/research\n  method: post\n  operationId: research\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clip\n  method: post\n  operationId: listen_clip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: get_job\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/batches\n  method: get\n  operationId: list_batches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batches\n  method: post\n  operationId: create_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batches/{bid}\n  method: get\n  operationId: get_batch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batches/{bid}/cancel\n  method: post\n  operationId: cancel_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/batches/{bid}/results\n  method: get\n  operationId: get_batch_results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quotes\n  method: post\n  operationId: quote_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}/cancel\n  method: post\n  operationId: cancel_job\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/me\n  method: get\n  operationId: me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clean_data\n  method: post\n  operationId: clean_data\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clean_data/only_new/{state}\n  method: delete\n  operationId: reset_only_new\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n- path: /v1/presets/{name}\n  method: put\n  operationId: put_preset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/presets/{name}\n  method: get\n  operationId: get_preset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/presets/{name}\n  method: delete\n  operationId: delete_preset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/presets\n  method:\
  \ get\n  operationId: list_presets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/webhook-secret\n  method: get\n  operationId: get_webhook_secret\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/deliveries\n  method: get\n  operationId: list_webhook_deliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/deliveries/{delivery_id}/redeliver\n  method: post\n  operationId: redeliver_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rename\n  method: post\n  operationId: rename_speakers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/export\n  method: post\n  operationId: export\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/patchwell-io/agentic-access/patchwell-io-agentic-access.yml
summary_line: 32 operations · 16 acting · 3 human-in-the-loop
tags:
- Company
- Transcription
- Speech-to-Text
- Research
- Data Cleaning
- MCP
- AI Agents
- x402
- Pay-per-call
---
