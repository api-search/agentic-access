---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 5
api_specs:
- filename: flatmark-dev-account-api-openapi.yml
  format: yaml
  label: flatmark Account API
  slug: flatmark-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flatmark-dev/openapi/flatmark-dev-account-api-openapi.yml
- filename: flatmark-dev-convert-api-openapi.yml
  format: yaml
  label: flatmark Convert API
  slug: flatmark-dev-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flatmark-dev/openapi/flatmark-dev-convert-api-openapi.yml
- filename: flatmark-dev-jobs-api-openapi.yml
  format: yaml
  label: flatmark Jobs API
  slug: flatmark-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flatmark-dev/openapi/flatmark-dev-jobs-api-openapi.yml
- filename: flatmark-dev-webhooks-api-openapi.yml
  format: yaml
  label: flatmark Webhooks API
  slug: flatmark-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flatmark-dev/openapi/flatmark-dev-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: flatmark Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhooks/{endpoint_id}/test
operation_count: 10
overview: 'flatmark exposes 10 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: flatmark
provider_slug: flatmark-dev
slug: flatmark-dev-agentic-access
source_filename: flatmark-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-08'\nmethod: generated\nsource: openapi/flatmark-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 5\n    acting: 5\n  by_consequence:\n    read: 5\n    write: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me\n  method: get\n  operationId: get_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: get_job\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: get\n  operationId:\
  \ list_jobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: get\n  operationId: list_webhook_endpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: create_webhook_endpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{endpoint_id}\n  method: delete\n  operationId: delete_webhook_endpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{endpoint_id}/test\n  method: post\n  operationId: send_webhook_test_event\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert\n  method: post\n  operationId: convert_document\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert/jobs\n  method: post\n  operationId: submit_conversion_job\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert/jobs/{job_id}/result\n  method: get\n  operationId: get_conversion_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/flatmark-dev/agentic-access/flatmark-dev-agentic-access.yml
summary_line: 10 operations · 5 acting
tags:
- PDF
- Markdown
- Conversion
- RAG
---
