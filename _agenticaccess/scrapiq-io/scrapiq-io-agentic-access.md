---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 6
api_specs:
- filename: scrapiq-io-analytics-api-openapi.yml
  format: yaml
  label: Scrapiq Analytics API
  slug: scrapiq-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapiq-io/openapi/scrapiq-io-analytics-api-openapi.yml
- filename: scrapiq-io-auth-api-openapi.yml
  format: yaml
  label: Scrapiq Auth API
  slug: scrapiq-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapiq-io/openapi/scrapiq-io-auth-api-openapi.yml
- filename: scrapiq-io-billing-api-openapi.yml
  format: yaml
  label: Scrapiq Billing API
  slug: scrapiq-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapiq-io/openapi/scrapiq-io-billing-api-openapi.yml
- filename: scrapiq-io-extraction-api-openapi.yml
  format: yaml
  label: Scrapiq Extraction API
  slug: scrapiq-io-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapiq-io/openapi/scrapiq-io-extraction-api-openapi.yml
- filename: scrapiq-io-info-api-openapi.yml
  format: yaml
  label: Scrapiq Info API
  slug: scrapiq-io-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapiq-io/openapi/scrapiq-io-info-api-openapi.yml
- filename: scrapiq-io-system-api-openapi.yml
  format: yaml
  label: Scrapiq System API
  slug: scrapiq-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapiq-io/openapi/scrapiq-io-system-api-openapi.yml
consequence_counts:
  read: 6
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Scrapiq Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Scrapiq exposes 10 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Scrapiq
provider_slug: scrapiq-io
slug: scrapiq-io-agentic-access
source_filename: scrapiq-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/scrapiq-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 6\n    acting: 4\n  by_consequence:\n    read: 6\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/extract\n  method: post\n  operationId: extract_endpoint_v1_extract_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signup\n  method: post\n  operationId: signup_v1_signup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: usage_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/checkout\n  method: get\n  operationId: billing_checkout_v1_billing_checkout_get\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/confirm\n  method: get\n  operationId: billing_confirm_v1_billing_confirm_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/webhook\n  method: post\n  operationId: billing_webhook_v1_billing_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events\n  method: post\n  operationId: events_v1_events_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/stats\n  method: get\n  operationId: stats_v1_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/scrapiq-io/agentic-access/scrapiq-io-agentic-access.yml
summary_line: 10 operations · 4 acting
tags:
- LLM
- RAG
- Open Source
- Extraction
---
