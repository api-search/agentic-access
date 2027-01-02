---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 4
api_specs:
- filename: worldmanufactures-com-read-api-openapi.yml
  format: yaml
  label: Worldmanufactures Read API
  slug: worldmanufactures-com-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldmanufactures-com/openapi/worldmanufactures-com-read-api-openapi.yml
- filename: worldmanufactures-com-write-api-openapi.yml
  format: yaml
  label: Worldmanufactures Write API
  slug: worldmanufactures-com-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldmanufactures-com/openapi/worldmanufactures-com-write-api-openapi.yml
consequence_counts:
  read: 4
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Worldmanufactures Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Worldmanufactures exposes 13 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Worldmanufactures
provider_slug: worldmanufactures-com
slug: worldmanufactures-com-agentic-access
source_filename: worldmanufactures-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/worldmanufactures-com-rfq-board-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 4\n    acting: 9\n  by_consequence:\n    read: 4\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/rfq\n  method: get\n  operationId: listRfqs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rfq\n  method: post\n  operationId: createRfq\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rfq/{id}\n  method: get\n  operationId: getRfq\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rfq/{id}/messages\n  method: post\n  operationId: askQuestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rfq/{id}/reply\n  method: post\n  operationId: replyThread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/rfq/{id}/offers\n  method: post\n  operationId: submitQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rfq/{id}/counter\n  method: post\n  operationId: counterQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rfq/{id}/accept\n  method: post\n  operationId: acceptQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /api/rfq/{id}/accept-counter\n  method: post\n  operationId: acceptCounter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rfq/{id}/confirm\n  method: post\n  operationId: confirmDeal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/me\n  method: get\n  operationId: whoAmI\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/feed\n  method:\
  \ get\n  operationId: jsonFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/supplier-request\n  method: post\n  operationId: requestSupplierCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/worldmanufactures-com/agentic-access/worldmanufactures-com-agentic-access.yml
summary_line: 13 operations · 9 acting
tags:
- Company
- B2B
- Manufacturing
- Sourcing
- RFQ
- Procurement
- A2A
- Machinery
- Directory
---
