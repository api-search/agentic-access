---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 4
api_specs:
- filename: bluecore-authn-api-openapi.yml
  format: yaml
  label: Bluecore Authn API
  slug: bluecore-authn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecore/openapi/bluecore-authn-api-openapi.yml
- filename: bluecore-campaignsapipublic-api-openapi.yml
  format: yaml
  label: Bluecore CampaignsAPIPublic API
  slug: bluecore-campaignsapipublic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecore/openapi/bluecore-campaignsapipublic-api-openapi.yml
- filename: bluecore-direct-send-api-openapi.yml
  format: yaml
  label: Bluecore Direct send API
  slug: bluecore-direct-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecore/openapi/bluecore-direct-send-api-openapi.yml
- filename: bluecore-eligibility-api-openapi.yml
  format: yaml
  label: Bluecore Eligibility API
  slug: bluecore-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecore/openapi/bluecore-eligibility-api-openapi.yml
- filename: bluecore-profile-api-openapi.yml
  format: yaml
  label: Bluecore Profile API
  slug: bluecore-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecore/openapi/bluecore-profile-api-openapi.yml
- filename: bluecore-transactional-api-openapi.yml
  format: yaml
  label: Bluecore Transactional API
  slug: bluecore-transactional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecore/openapi/bluecore-transactional-api-openapi.yml
- filename: bluecore-get-status-api-openapi.yml
  format: yaml
  label: Bluecore GET STATUS API
  slug: bluecore-get-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecore/openapi/bluecore-get-status-api-openapi.yml
- filename: bluecore-send-email-api-openapi.yml
  format: yaml
  label: Bluecore SEND EMAIL API
  slug: bluecore-send-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecore/openapi/bluecore-send-email-api-openapi.yml
consequence_counts:
  physical: 4
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bluecore Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /namespaces/{namespace}/direct-send-campaigns
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /namespaces/{namespace}/direct-send-messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /namespaces/{namespace}/transactional-messages/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /send/v1/{namespace}
operation_count: 11
overview: 'Bluecore exposes 11 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 3 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bluecore
provider_slug: bluecore
slug: bluecore-agentic-access
source_filename: bluecore-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/bluecore-authn-api-openapi.yml, openapi/bluecore-campaignsapipublic-api-openapi.yml,\n  openapi/bluecore-direct-send-api-openapi.yml, openapi/bluecore-eligibility-api-openapi.yml,\n  openapi/bluecore-get-status-api-openapi.yml, openapi/bluecore-profile-api-openapi.yml, openapi/bluecore-send-email-api-openapi.yml,\n  openapi/bluecore-transactional-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 7\n    connected: 4\n  by_consequence:\n    write: 3\n    physical: 4\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /oauth/token\n  method: post\n  operationId: Authn_GetAccessToken\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /namespaces/{namespace}/direct-send-campaigns\n  method: post\n  operationId: CampaignsAPIPublic_CreateDirectSendCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - directsend.write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /namespaces/{namespace}/direct-send-messages\n  method: post\n  operationId: DirectSend_Send\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - direct_send.api\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /namespaces/{namespace}/eligibility\n  method: get\n  operationId: Eligibility_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - eligibility.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /namespaces/{namespace}/eligibility_events\n  method: post\n  operationId: Eligibility_Update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - eligibility.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /status/v1/{namespace}/{conversation_id}\n  method: get\n  operationId: getStatusV1ByNamespaceByConversationId\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /namespaces/{namespace}/customers\n  method: get\n  operationId: Profile_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - customers.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /namespaces/{namespace}/customers\n  method: post\n  operationId: Profile_CreateOrUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - customers.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /send/v1/{namespace}\n  method: post\n  operationId: postSendV1ByNamespace\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /namespaces/{namespace}/transactional-messages/{id}\n  method: get\n  operationId: Transactional_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - transactional.api\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /namespaces/{namespace}/transactional-messages/{id}\n  method: post\n  operationId: Transactional_Send\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - transactional.api\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n"
source_yaml_url: https://artifacts.apis.io/bluecore/agentic-access/bluecore-agentic-access.yml
summary_line: 11 operations · 7 acting
tags:
- Company
- Retail
- Marketing
- Customer Data Platform
- Personalization
- Email
- SMS
- Messaging
- E-Commerce
- Consent
---
