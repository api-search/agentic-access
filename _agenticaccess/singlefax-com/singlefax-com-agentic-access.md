---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 17
api_specs:
- filename: singlefax-com-catalog-api-openapi.yml
  format: yaml
  label: SingleFax Catalog API
  slug: singlefax-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-catalog-api-openapi.yml
- filename: singlefax-com-commerce-api-openapi.yml
  format: yaml
  label: SingleFax Commerce API
  slug: singlefax-com-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-commerce-api-openapi.yml
- filename: singlefax-com-credits-api-openapi.yml
  format: yaml
  label: SingleFax Credits API
  slug: singlefax-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-credits-api-openapi.yml
- filename: singlefax-com-faxes-api-openapi.yml
  format: yaml
  label: SingleFax Faxes API
  slug: singlefax-com-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-faxes-api-openapi.yml
- filename: singlefax-com-inbox-api-openapi.yml
  format: yaml
  label: SingleFax Inbox API
  slug: singlefax-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-inbox-api-openapi.yml
- filename: singlefax-com-machine-api-openapi.yml
  format: yaml
  label: SingleFax Machine API
  slug: singlefax-com-machine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-machine-api-openapi.yml
- filename: singlefax-com-numbers-api-openapi.yml
  format: yaml
  label: SingleFax Numbers API
  slug: singlefax-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-numbers-api-openapi.yml
- filename: singlefax-com-uploads-api-openapi.yml
  format: yaml
  label: SingleFax Uploads API
  slug: singlefax-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-uploads-api-openapi.yml
consequence_counts:
  physical: 16
  read: 17
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SingleFax Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/acp/checkout_sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/acp/checkout_sessions/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/acp/checkout_sessions/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/ap2/carts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/ap2/carts/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/ap2/carts/{id}/complete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/ap2/carts/{id}/prepare
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/ucp/checkout-sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v1/commerce/ucp/checkout-sessions/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/ucp/checkout-sessions/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/ucp/checkout-sessions/{id}/complete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/credits/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/faxes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/faxes/quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/numbers
operation_count: 36
overview: 'SingleFax exposes 36 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 3 write, and 16 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SingleFax
provider_slug: singlefax-com
slug: singlefax-com-agentic-access
source_filename: singlefax-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/singlefax-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    acting: 19\n    connected: 17\n  by_consequence:\n    physical: 16\n    read: 17\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/commerce/ap2/carts\n  method: post\n  operationId: ap2Create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/commerce/ap2/carts/{id}\n\
  \  method: get\n  operationId: ap2Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/commerce/ap2/carts/{id}/prepare\n  method: post\n  operationId: ap2Prepare\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/commerce/ap2/carts/{id}/complete\n  method: post\n  operationId: ap2Complete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /api/v1/commerce/ap2/carts/{id}/cancel\n  method: post\n  operationId: ap2Cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/commerce/products\n  method: get\n  operationId: listCommerceProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/commerce/ucp\n  method: get\n  operationId: ucpInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/commerce/ucp\n  method: head\n  operationId: ucpInfoHead\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/commerce/ucp/checkout-sessions\n  method: post\n  operationId: ucpCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/commerce/ucp/checkout-sessions/{id}\n  method: get\n  operationId: ucpGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/commerce/ucp/checkout-sessions/{id}\n  method: put\n  operationId: ucpUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/commerce/ucp/checkout-sessions/{id}/cancel\n  method: post\n  operationId: ucpCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/commerce/ucp/checkout-sessions/{id}/complete\n  method: post\n  operationId: ucpComplete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/commerce/acp\n  method: get\n  operationId: acpInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/commerce/acp\n  method: head\n  operationId: acpInfoHead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/commerce/acp/checkout_sessions\n  method: post\n  operationId: acpCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/commerce/acp/checkout_sessions/{id}\n  method: get\n\
  \  operationId: acpGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/commerce/acp/checkout_sessions/{id}\n  method: post\n  operationId: acpUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/commerce/acp/checkout_sessions/{id}/cancel\n  method: post\n  operationId: acpCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/uploads\n  method: post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - fax:send\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/uploads/{token}\n  method: put\n  operationId: putUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/uploads/{token}\n  method: get\n  operationId: getUpload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/faxes\n  method:\
  \ post\n  operationId: sendFax\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - fax:send\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/faxes\n  method: get\n  operationId: listFaxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - fax:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/faxes/{id}\n  method: get\n  operationId: getFax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - fax:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - credits:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/received-faxes\n  method: get\n  operationId: listReceivedFaxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inbox:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/received-faxes/{id}\n  method: get\n  operationId: getReceivedFax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inbox:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/numbers\n  method: get\n  operationId: listNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - fax:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/numbers\n  method: post\n  operationId: createInboundNumber\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/credits/checkout\n  method: post\n  operationId: createCreditCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/skus\n  method: get\n  operationId: listSkus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/faxes/quote\n  method: post\n  operationId: quoteFax\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    scope:\n    - fax:read\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/checkout\n  method: post\n  operationId: createSkuCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/machine/faxes/validate\n  method: post\n  operationId: validateMachineFax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/machine/faxes\n\
  \  method: post\n  operationId: createMachineFax\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/singlefax-com/agentic-access/singlefax-com-agentic-access.yml
summary_line: 36 operations · 19 acting
tags:
- Company
- Fax
- Online Fax
- Communications
- Documents
- Payments
- MCP
- AI Agents
---
