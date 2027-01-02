---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 12
api_specs:
- filename: senderkit-com-context-api-openapi.yml
  format: yaml
  label: SenderKit Context API
  slug: senderkit-com-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senderkit-com/openapi/senderkit-com-context-api-openapi.yml
- filename: senderkit-com-inbound-api-openapi.yml
  format: yaml
  label: SenderKit Inbound API
  slug: senderkit-com-inbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senderkit-com/openapi/senderkit-com-inbound-api-openapi.yml
- filename: senderkit-com-messages-api-openapi.yml
  format: yaml
  label: SenderKit Messages API
  slug: senderkit-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senderkit-com/openapi/senderkit-com-messages-api-openapi.yml
- filename: senderkit-com-send-api-openapi.yml
  format: yaml
  label: SenderKit Send API
  slug: senderkit-com-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senderkit-com/openapi/senderkit-com-send-api-openapi.yml
- filename: senderkit-com-templates-api-openapi.yml
  format: yaml
  label: SenderKit Templates API
  slug: senderkit-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senderkit-com/openapi/senderkit-com-templates-api-openapi.yml
consequence_counts:
  physical: 1
  read: 12
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SenderKit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/send
operation_count: 19
overview: 'SenderKit exposes 19 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SenderKit
provider_slug: senderkit-com
slug: senderkit-com-agentic-access
source_filename: senderkit-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/senderkit-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 12\n    acting: 7\n  by_consequence:\n    read: 12\n    physical: 1\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/context\n  method: get\n  operationId: getContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/send\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n     \
  \ purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages\n  method: get\n  operationId: listMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages/{id}\n  method: get\n  operationId: getMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages/{id}\n  method: delete\n  operationId: cancelMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/templates\n  method: get\n  operationId: listTemplates\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/templates/{slug}\n  method: get\n  operationId: getTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/templates/{slug}/render\n  method: post\n  operationId: renderTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inbound/addresses\n  method: get\n  operationId: listInboundAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inbound/addresses\n  method: post\n\
  \  operationId: createInboundAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inbound/domains\n  method: get\n  operationId: listInboundDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inbound/domains\n  method: post\n  operationId: createInboundDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inbound/domains/{id}\n  method: get\n  operationId: getInboundDomain\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inbound/domains/{id}\n  method: delete\n  operationId: deleteInboundDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inbound/addresses/{publicId}\n  method: delete\n  operationId: deleteInboundAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inbound/messages\n  method: get\n  operationId: listInboundMessages\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inbound/messages/{publicId}\n  method: get\n  operationId: getInboundMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inbound/messages/{publicId}/raw\n  method: get\n  operationId: getInboundMessageRaw\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inbound/messages/{publicId}/attachments/{index}\n  method: get\n  operationId: getInboundMessageAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/senderkit-com/agentic-access/senderkit-com-agentic-access.yml
summary_line: 19 operations · 7 acting
tags:
- Messaging
- Email
- SMS
- Push
---
