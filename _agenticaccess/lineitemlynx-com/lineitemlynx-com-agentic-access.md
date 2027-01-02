---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 5
api_specs:
- filename: lineitemlynx-com-aws-api-openapi.yml
  format: yaml
  label: LineItemLynx Aws API
  slug: lineitemlynx-com-aws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-aws-api-openapi.yml
- filename: lineitemlynx-com-balance-api-openapi.yml
  format: yaml
  label: LineItemLynx Balance API
  slug: lineitemlynx-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-balance-api-openapi.yml
- filename: lineitemlynx-com-checkout-api-openapi.yml
  format: yaml
  label: LineItemLynx Checkout API
  slug: lineitemlynx-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-checkout-api-openapi.yml
- filename: lineitemlynx-com-register-api-openapi.yml
  format: yaml
  label: LineItemLynx Register API
  slug: lineitemlynx-com-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-register-api-openapi.yml
- filename: lineitemlynx-com-usage-api-openapi.yml
  format: yaml
  label: LineItemLynx Usage API
  slug: lineitemlynx-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-usage-api-openapi.yml
- filename: lineitemlynx-com-well-known-api-openapi.yml
  format: yaml
  label: LineItemLynx .well Known API
  slug: lineitemlynx-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-well-known-api-openapi.yml
- filename: lineitemlynx-com-health-api-openapi.yml
  format: yaml
  label: LineItemLynx Health API
  slug: lineitemlynx-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-health-api-openapi.yml
- filename: lineitemlynx-com-verify-api-openapi.yml
  format: yaml
  label: LineItemLynx Verify API
  slug: lineitemlynx-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-verify-api-openapi.yml
consequence_counts:
  physical: 5
  read: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: LineItemLynx Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /aws/recover
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /aws/verify
- action_class: acting
  consequence: physical
  human_in_the_loop: required
  method: POST
  path: /v1/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/verify
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/verify
operation_count: 11
overview: 'LineItemLynx exposes 11 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 1 write, and 5 physical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LineItemLynx
provider_slug: lineitemlynx-com
slug: lineitemlynx-com-agentic-access
source_filename: lineitemlynx-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/lineitemlynx-com-aws-marketplace-api-openapi.yml, openapi/lineitemlynx-com-commercial-api-openapi.yml, openapi/lineitemlynx-com-sandbox-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing\n  this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 6\n    connected: 5\n  by_consequence:\n    physical: 5\n    read: 5\n    write: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /aws/verify\n  method: post\n  operationId: verifyOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /aws/recover\n  method: post\n  operationId: recoverOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/jwks.json\n  method: get\n  operationId: sellerKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/register\n  method: post\n  operationId: register\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /v1/balance\n  method: get\n  operationId: balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkout\n  method: post\n  operationId: checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: required\n      reason: The provider requires the buyer's authorization for every purchase.\n    audit: required\n- path: /v1/verify\n  method: post\n  operationId: verify\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /v1/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/verify\n  method: post\n  operationId: verifyPurchaseOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/usage\n  method: get\n  operationId: readCreditBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lineitemlynx-com/agentic-access/lineitemlynx-com-agentic-access.yml
summary_line: 11 operations · 6 acting · 1 human-in-the-loop
tags:
- Purchase Order Verification
- Purchase Orders
- Procurement
- Accounts Payable
- Verification
- AWS Marketplace
---
