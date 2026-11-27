---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 6
api_specs:
- filename: evidujzdarma-cz-account-api-openapi.yml
  format: yaml
  label: EvidujZdarma Account API
  slug: evidujzdarma-cz-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidujzdarma-cz/openapi/evidujzdarma-cz-account-api-openapi.yml
- filename: evidujzdarma-cz-closings-api-openapi.yml
  format: yaml
  label: EvidujZdarma Closings API
  slug: evidujzdarma-cz-closings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidujzdarma-cz/openapi/evidujzdarma-cz-closings-api-openapi.yml
- filename: evidujzdarma-cz-oauth-api-openapi.yml
  format: yaml
  label: EvidujZdarma OAuth API
  slug: evidujzdarma-cz-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidujzdarma-cz/openapi/evidujzdarma-cz-oauth-api-openapi.yml
- filename: evidujzdarma-cz-sales-api-openapi.yml
  format: yaml
  label: EvidujZdarma Sales API
  slug: evidujzdarma-cz-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidujzdarma-cz/openapi/evidujzdarma-cz-sales-api-openapi.yml
- filename: evidujzdarma-cz-units-api-openapi.yml
  format: yaml
  label: EvidujZdarma Units API
  slug: evidujzdarma-cz-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidujzdarma-cz/openapi/evidujzdarma-cz-units-api-openapi.yml
- filename: evidujzdarma-cz-webhooks-api-openapi.yml
  format: yaml
  label: EvidujZdarma Webhooks API
  slug: evidujzdarma-cz-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidujzdarma-cz/openapi/evidujzdarma-cz-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 6
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: EvidujZdarma Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/sales/{id}/refund
operation_count: 12
overview: 'EvidujZdarma exposes 12 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 5 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EvidujZdarma
provider_slug: evidujzdarma-cz
slug: evidujzdarma-cz-agentic-access
source_filename: evidujzdarma-cz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/evidujzdarma-cz-account-api-openapi.yml, openapi/evidujzdarma-cz-closings-api-openapi.yml,\n  openapi/evidujzdarma-cz-oauth-api-openapi.yml, openapi/evidujzdarma-cz-sales-api-openapi.yml,\n  openapi/evidujzdarma-cz-units-api-openapi.yml, openapi/evidujzdarma-cz-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 6\n    acting: 6\n  by_consequence:\n    read: 6\n    write: 5\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/closings\n  method: get\n  operationId: listClosings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/oauth/token\n  method: post\n  operationId: oauthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sales\n  method: post\n  operationId: createSales\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sales\n  method: get\n  operationId: listSales\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sales/{id}\n  method: get\n  operationId: getSale\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sales/{id}/refund\n  method: post\n  operationId: refundSale\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/units\n  method: get\n  operationId: listUnits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: createWebhook\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/evidujzdarma-cz/agentic-access/evidujzdarma-cz-agentic-access.yml
summary_line: 12 operations · 6 acting
tags:
- Finance
- Czech Republic
- EET
---
