---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 28
api_specs:
- filename: adaptyv-experiments-api-openapi.yml
  format: yaml
  label: Adaptyv Experiments API
  slug: adaptyv-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-experiments-api-openapi.yml
- filename: adaptyv-feedback-api-openapi.yml
  format: yaml
  label: Adaptyv Feedback API
  slug: adaptyv-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-feedback-api-openapi.yml
- filename: adaptyv-info-api-openapi.yml
  format: yaml
  label: Adaptyv Info API
  slug: adaptyv-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-info-api-openapi.yml
- filename: adaptyv-invoices-api-openapi.yml
  format: yaml
  label: Adaptyv Invoices API
  slug: adaptyv-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-invoices-api-openapi.yml
- filename: adaptyv-quotes-api-openapi.yml
  format: yaml
  label: Adaptyv Quotes API
  slug: adaptyv-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-quotes-api-openapi.yml
- filename: adaptyv-results-api-openapi.yml
  format: yaml
  label: Adaptyv Results API
  slug: adaptyv-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-results-api-openapi.yml
- filename: adaptyv-sequences-api-openapi.yml
  format: yaml
  label: Adaptyv Sequences API
  slug: adaptyv-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-sequences-api-openapi.yml
- filename: adaptyv-targets-api-openapi.yml
  format: yaml
  label: Adaptyv Targets API
  slug: adaptyv-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-targets-api-openapi.yml
- filename: adaptyv-tokens-api-openapi.yml
  format: yaml
  label: Adaptyv Tokens API
  slug: adaptyv-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-tokens-api-openapi.yml
- filename: adaptyv-updates-api-openapi.yml
  format: yaml
  label: Adaptyv Updates API
  slug: adaptyv-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-updates-api-openapi.yml
- filename: adaptyv-webhooks-api-openapi.yml
  format: yaml
  label: Adaptyv Webhooks API
  slug: adaptyv-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-webhooks-api-openapi.yml
- filename: adaptyv-whoami-api-openapi.yml
  format: yaml
  label: Adaptyv Whoami API
  slug: adaptyv-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-whoami-api-openapi.yml
consequence_counts:
  physical: 2
  read: 28
  safety-critical: 1
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Adaptyv Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/tokens/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/experiments/{experiment_id}/quote/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/invoices/{invoice_id}/pay
operation_count: 43
overview: 'Adaptyv exposes 43 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read, 12 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Adaptyv
provider_slug: adaptyv
slug: adaptyv-agentic-access
source_filename: adaptyv-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: generated\nsource: openapi/adaptyv-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    connected: 28\n    acting: 15\n  by_consequence:\n    read: 28\n    write: 12\n    physical: 2\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/experiments\n  method: get\n  operationId: list_experiments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/experiments\n  method: post\n  operationId: create_exp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/experiments/cost-estimate\n  method: post\n  operationId: cost_estimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/experiments/{experiment_id}\n  method: get\n  operationId: get_exp_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/experiments/{experiment_id}\n  method: patch\n  operationId: modify_exp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/experiments/{experiment_id}/invoice\n\
  \  method: get\n  operationId: get_invoice_metadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/experiments/{experiment_id}/quote\n  method: get\n  operationId: get_quote_metadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/experiments/{experiment_id}/quote/confirm\n  method: post\n  operationId: confirm_experiment_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/experiments/{experiment_id}/quote/pdf\n  method: get\n  operationId: get_quote_pdf\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/experiments/{experiment_id}/results\n  method: get\n  operationId: get_experiment_results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/experiments/{experiment_id}/sequences\n  method: get\n  operationId: get_experiment_sequences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/experiments/{experiment_id}/submit\n  method: post\n  operationId: submit_experiment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/experiments/{experiment_id}/updates\n  method: get\n  operationId: get_experiment_updates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feedback/submit\n  method: post\n  operationId: submit_feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/info/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/info/health-db\n  method: get\n  operationId: health_db\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invoices\n  method: get\n  operationId: list_invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invoices/{invoice_id}\n  method: get\n  operationId: get_invoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invoices/{invoice_id}/pay\n  method: post\n  operationId: pay_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/invoices/{invoice_id}/pdf\n  method: get\n  operationId: get_invoice_pdf\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quotes\n  method: get\n  operationId: list_quotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quotes/{quote_id}\n  method: get\n  operationId: get_quote_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quotes/{quote_id}/confirm\n  method: post\n  operationId: confirm_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quotes/{quote_id}/reject\n  method:\
  \ post\n  operationId: reject_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/results\n  method: get\n  operationId: list_results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/results/{result_id}\n  method: get\n  operationId: get_result_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sequences\n  method: get\n  operationId: list_sequences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sequences\n\
  \  method: post\n  operationId: add_sequences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sequences/{sequence_id}\n  method: get\n  operationId: get_sequence_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/targets\n  method: get\n  operationId: list_targets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/targets/request-custom\n  method: get\n  operationId: list_custom_target_requests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/targets/request-custom\n  method: post\n  operationId: create_custom_target_request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/targets/request-custom/{request_id}\n  method: get\n  operationId: get_custom_target_request\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/targets/{target_id}\n  method: get\n  operationId: get_target_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tokens\n  method: get\n  operationId: list_tokens\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tokens/attenuate\n  method: post\n  operationId: attenuate_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tokens/revoke\n  method: post\n  operationId: revoke_token\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/updates\n  method: get\n  operationId: list_updates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: get\n  operationId: list_webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: create_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{webhook_id}\n  method: delete\n  operationId: delete_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/webhooks/{webhook_id}\n  method: patch\n  operationId: update_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/whoami\n  method: get\n  operationId: whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/adaptyv/agentic-access/adaptyv-agentic-access.yml
summary_line: 43 operations · 15 acting · 1 human-in-the-loop
tags:
- Company
- Biotechnology
- Artificial Intelligence
- Protein Design
- Automation
---
