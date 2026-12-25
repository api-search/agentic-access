---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 18
api_specs:
- filename: smshub-dev-alerts-api-openapi.yml
  format: yaml
  label: SMSHub Alerts API
  slug: smshub-dev-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-alerts-api-openapi.yml
- filename: smshub-dev-blocked-api-openapi.yml
  format: yaml
  label: SMSHub Blocked API
  slug: smshub-dev-blocked-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-blocked-api-openapi.yml
- filename: smshub-dev-conversations-api-openapi.yml
  format: yaml
  label: SMSHub Conversations API
  slug: smshub-dev-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-conversations-api-openapi.yml
- filename: smshub-dev-credits-api-openapi.yml
  format: yaml
  label: SMSHub Credits API
  slug: smshub-dev-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-credits-api-openapi.yml
- filename: smshub-dev-groups-api-openapi.yml
  format: yaml
  label: SMSHub Groups API
  slug: smshub-dev-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-groups-api-openapi.yml
- filename: smshub-dev-invites-api-openapi.yml
  format: yaml
  label: SMSHub Invites API
  slug: smshub-dev-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-invites-api-openapi.yml
- filename: smshub-dev-lines-api-openapi.yml
  format: yaml
  label: SMSHub Lines API
  slug: smshub-dev-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-lines-api-openapi.yml
- filename: smshub-dev-messages-api-openapi.yml
  format: yaml
  label: SMSHub Messages API
  slug: smshub-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-messages-api-openapi.yml
- filename: smshub-dev-numbers-api-openapi.yml
  format: yaml
  label: SMSHub Numbers API
  slug: smshub-dev-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-numbers-api-openapi.yml
- filename: smshub-dev-redeem-api-openapi.yml
  format: yaml
  label: SMSHub Redeem API
  slug: smshub-dev-redeem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-redeem-api-openapi.yml
- filename: smshub-dev-webhooks-api-openapi.yml
  format: yaml
  label: SMSHub Webhooks API
  slug: smshub-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-webhooks-api-openapi.yml
consequence_counts:
  physical: 5
  read: 18
  safety-critical: 2
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: SMSHub Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/groups/{id}/send
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/webhooks/{id}/rotate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/messages/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/numbers/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/numbers/{id}/renew
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/webhooks/deliveries/{id}/retry
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/webhooks/{id}/test
operation_count: 39
overview: 'SMSHub exposes 39 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 14 write, 5 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SMSHub
provider_slug: smshub-dev
slug: smshub-dev-agentic-access
source_filename: smshub-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/smshub-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    connected: 18\n    acting: 21\n  by_consequence:\n    read: 18\n    physical: 5\n    write: 14\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/numbers\n  method: get\n  operationId: getApiV1Numbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/numbers/orders\n  method: post\n  operationId: postApiV1NumbersOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/numbers/orders\n  method: get\n  operationId: getApiV1NumbersOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/numbers/orders/{id}\n  method: get\n  operationId: getApiV1NumbersOrdersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/numbers/{id}/renew\n  method: post\n  operationId: postApiV1NumbersByIdRenew\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/redeem\n  method: post\n  operationId: postApiV1Redeem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/credits\n  method: get\n  operationId: getApiV1Credits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invites\n  method: get\n  operationId: getApiV1Invites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invites\n  method: post\n  operationId: postApiV1Invites\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/numbers/{id}/messages\n  method: get\n  operationId: getApiV1NumbersByIdMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/messages/send\n  method: post\n  operationId: postApiV1MessagesSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/groups\n  method: get\n  operationId: getApiV1Groups\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/groups\n  method: post\n  operationId: postApiV1Groups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/groups/{id}\n  method: get\n  operationId: getApiV1GroupsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/groups/{id}\n  method: patch\n  operationId: patchApiV1GroupsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/groups/{id}\n  method: delete\n  operationId: deleteApiV1GroupsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/groups/{id}/members\n  method: post\n  operationId: postApiV1GroupsByIdMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/groups/{id}/members/{member}\n  method: delete\n  operationId: deleteApiV1GroupsByIdMembersByMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/groups/{id}/send\n  method: post\n  operationId: postApiV1GroupsByIdSend\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/conversations\n  method: get\n  operationId: getApiV1Conversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/messages\n  method: get\n  operationId: getApiV1Messages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/blocked\n  method: get\n  operationId: getApiV1Blocked\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/blocked\n  method: post\n  operationId: postApiV1Blocked\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/blocked\n  method: delete\n  operationId: deleteApiV1Blocked\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/alerts\n  method: post\n  operationId:\
  \ postApiV1Alerts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/alerts\n  method: get\n  operationId: getApiV1Alerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: get\n  operationId: getApiV1Webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: postApiV1Webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}\n  method: get\n  operationId: getApiV1WebhooksById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{id}\n  method: patch\n  operationId: patchApiV1WebhooksById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}\n  method: delete\n  operationId: deleteApiV1WebhooksById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/secret\n  method: get\n  operationId: getApiV1WebhooksByIdSecret\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{id}/rotate\n  method: post\n  operationId: postApiV1WebhooksByIdRotate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/webhooks/{id}/test\n  method: post\n  operationId: postApiV1WebhooksByIdTest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/deliveries\n  method: get\n  operationId: getApiV1WebhooksByIdDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/deliveries\n  method: get\n  operationId: getApiV1WebhooksDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/deliveries/{id}/retry\n  method: post\n  operationId: postApiV1WebhooksDeliveriesByIdRetry\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /api/lines\n  method: get\n  operationId: getApiLines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lines/{id}/contacts\n  method: post\n  operationId: postApiLinesByIdContacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/smshub-dev/agentic-access/smshub-dev-agentic-access.yml
summary_line: 39 operations · 21 acting · 2 human-in-the-loop
tags:
- Company
- SMS
- Messaging
- Phone Numbers
- Verification Codes
- Twilio
- Telnyx
- Webhooks
- AI Agents
- MCP
---
