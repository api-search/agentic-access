---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 9
api_specs:
- filename: sellraze-account-api-openapi.yml
  format: yaml
  label: SellRaze Account API
  slug: sellraze-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-account-api-openapi.yml
- filename: sellraze-analysis-api-openapi.yml
  format: yaml
  label: SellRaze Analysis API
  slug: sellraze-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-analysis-api-openapi.yml
- filename: sellraze-api-keys-api-openapi.yml
  format: yaml
  label: SellRaze API keys API
  slug: sellraze-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-api-keys-api-openapi.yml
- filename: sellraze-billing-api-openapi.yml
  format: yaml
  label: SellRaze Billing API
  slug: sellraze-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-billing-api-openapi.yml
- filename: sellraze-credits-api-openapi.yml
  format: yaml
  label: SellRaze Credits API
  slug: sellraze-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-credits-api-openapi.yml
- filename: sellraze-platform-api-openapi.yml
  format: yaml
  label: SellRaze Platform API
  slug: sellraze-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-platform-api-openapi.yml
- filename: sellraze-usage-api-openapi.yml
  format: yaml
  label: SellRaze Usage API
  slug: sellraze-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-usage-api-openapi.yml
consequence_counts:
  physical: 4
  read: 9
  safety-critical: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: SellRaze Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/keys/{key_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/account
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/payment-method
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/top-up/{attempt_id}/recovery-sessions
operation_count: 18
overview: 'SellRaze exposes 18 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 4 write, 4 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SellRaze
provider_slug: sellraze
slug: sellraze-agentic-access
source_filename: sellraze-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/sellraze-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 9\n    acting: 9\n  by_consequence:\n    read: 9\n    physical: 4\n    write: 4\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/account\n  method: get\n  operationId: get-platform-account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: post\n  operationId: provision-platform-account\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analyze\n  method: post\n  operationId: analyze-product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing\n  method: get\n  operationId: get-platform-billing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/invoices\n  method: get\n  operationId: get-platform-invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/billing/packs\n  method: get\n  operationId: get-platform-credit-packs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/payment-method\n  method: post\n  operationId: create-platform-payment-method-session\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/portal-sessions\n  method: post\n  operationId: create-platform-billing-portal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/billing/purchases/{purchase_id}\n  method: get\n  operationId: get-platform-purchase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/sessions\n  method: post\n  operationId: create-platform-checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/top-up\n  method: patch\n  operationId: configure-platform-top-up\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/top-up/{attempt_id}/recovery-sessions\n  method: post\n  operationId: recover-platform-top-up\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credits\n  method: get\n  operationId: get-platform-credits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: get\n  operationId: list-platform-api-keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: create-platform-api-key\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{key_id}\n  method: delete\n  operationId: revoke-platform-api-key\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/status\n  method: get\n  operationId: get-platform-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: get-platform-usage\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sellraze/agentic-access/sellraze-agentic-access.yml
summary_line: 18 operations · 9 acting · 1 human-in-the-loop
tags:
- Company
- Reselling
- E-Commerce
- Marketplace
- Crosslisting
- Product Recognition
- Pricing
- Computer Vision
- Artificial Intelligence
---
