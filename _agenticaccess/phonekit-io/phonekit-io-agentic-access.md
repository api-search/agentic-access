---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 19
api_specs:
- filename: phonekit-io-allowance-api-openapi.yml
  format: yaml
  label: Phonekit Allowance API
  slug: phonekit-io-allowance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-allowance-api-openapi.yml
- filename: phonekit-io-deliveries-api-openapi.yml
  format: yaml
  label: Phonekit Deliveries API
  slug: phonekit-io-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-deliveries-api-openapi.yml
- filename: phonekit-io-inventory-api-openapi.yml
  format: yaml
  label: Phonekit Inventory API
  slug: phonekit-io-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-inventory-api-openapi.yml
- filename: phonekit-io-me-api-openapi.yml
  format: yaml
  label: Phonekit Me API
  slug: phonekit-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-me-api-openapi.yml
- filename: phonekit-io-members-api-openapi.yml
  format: yaml
  label: Phonekit Members API
  slug: phonekit-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-members-api-openapi.yml
- filename: phonekit-io-messages-api-openapi.yml
  format: yaml
  label: Phonekit Messages API
  slug: phonekit-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-messages-api-openapi.yml
- filename: phonekit-io-number-types-api-openapi.yml
  format: yaml
  label: Phonekit Number Types API
  slug: phonekit-io-number-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-number-types-api-openapi.yml
- filename: phonekit-io-numbers-api-openapi.yml
  format: yaml
  label: Phonekit Numbers API
  slug: phonekit-io-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-numbers-api-openapi.yml
- filename: phonekit-io-operations-api-openapi.yml
  format: yaml
  label: Phonekit Operations API
  slug: phonekit-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-operations-api-openapi.yml
- filename: phonekit-io-product-numbers-api-openapi.yml
  format: yaml
  label: Phonekit Product Numbers API
  slug: phonekit-io-product-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-product-numbers-api-openapi.yml
- filename: phonekit-io-sent-messages-api-openapi.yml
  format: yaml
  label: Phonekit Sent Messages API
  slug: phonekit-io-sent-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-sent-messages-api-openapi.yml
- filename: phonekit-io-webhooks-api-openapi.yml
  format: yaml
  label: Phonekit Webhooks API
  slug: phonekit-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 19
  safety-critical: 2
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Phonekit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/me/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/product-numbers/{productNumberRef}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/sent-messages
operation_count: 31
overview: 'Phonekit exposes 31 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 9 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Phonekit
provider_slug: phonekit-io
slug: phonekit-io-agentic-access
source_filename: phonekit-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/phonekit-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 19\n    acting: 12\n  by_consequence:\n    read: 19\n    safety-critical: 2\n    write: 9\n    physical: 1\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/members\n  method: get\n  operationId: listEligibleMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: get\n  operationId: describeConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/me/revoke\n  method: post\n  operationId: revokeConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/allowance\n  method: get\n  operationId: getAllowance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/number-types\n  method: get\n  operationId: listNumberTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/inventory\n  method: get\n  operationId: listInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/numbers\n  method: get\n  operationId: listNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/numbers\n  method: post\n  operationId: createNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/numbers/{numberRef}\n  method: get\n  operationId: getNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/numbers/{numberRef}\n  method: patch\n  operationId: configureNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/numbers/{numberRef}\n  method: delete\n  operationId: releaseNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/numbers/{numberRef}/recheck\n  method: post\n  operationId: recheckNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/operations/{operationId}\n  method: get\n  operationId: getOperation\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/numbers/{numberRef}/cursor\n  method: get\n  operationId: markNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/numbers/{numberRef}/messages/after\n  method: get\n  operationId: readMessagesAfter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/messages\n  method: get\n  operationId: listMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/messages/{messageId}\n  method: get\n  operationId: getMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sent-messages\n  method: get\n  operationId: listSentMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sent-messages\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sent-messages/{messageId}\n  method: get\n  operationId: getSentMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/product-numbers\n  method: get\n  operationId: listProductNumbers\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/product-numbers\n  method: post\n  operationId: addProductNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/product-numbers/{productNumberRef}\n  method: delete\n  operationId: removeProductNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{webhookId}\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{webhookId}\n  method: patch\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{webhookId}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/deliveries\n  method: get\n  operationId: listDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deliveries/{deliveryId}\n  method: get\n  operationId: getDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deliveries/{deliveryId}/retry\n  method: post\n  operationId: retryDelivery\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/phonekit-io/agentic-access/phonekit-io-agentic-access.yml
summary_line: 31 operations · 12 acting · 2 human-in-the-loop
tags:
- Company
- SMS
- Phone Numbers
- Testing
- Two-Factor Authentication
- Verification Codes
- MCP
- Agents
- Webhook
---
