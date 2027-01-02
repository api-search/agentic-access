---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 7
api_specs:
- filename: xipfax-com-faxes-api-openapi.yml
  format: yaml
  label: XipHub Inc Faxes API
  slug: xipfax-com-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-faxes-api-openapi.yml
- filename: xipfax-com-offices-api-openapi.yml
  format: yaml
  label: XipHub Inc Offices API
  slug: xipfax-com-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-offices-api-openapi.yml
- filename: xipfax-com-plan-api-openapi.yml
  format: yaml
  label: XipHub Inc Plan API
  slug: xipfax-com-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-plan-api-openapi.yml
- filename: xipfax-com-quote-api-openapi.yml
  format: yaml
  label: XipHub Inc Quote API
  slug: xipfax-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-quote-api-openapi.yml
- filename: xipfax-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: XipHub Inc Webhook endpoints API
  slug: xipfax-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-webhook-endpoints-api-openapi.yml
- filename: xipfax-com-webhooks-api-openapi.yml
  format: yaml
  label: XipHub Inc Webhooks API
  slug: xipfax-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-webhooks-api-openapi.yml
- filename: xipfax-com-draft-api-openapi.yml
  format: yaml
  label: XipHub Inc Draft API
  slug: xipfax-com-draft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-draft-api-openapi.yml
consequence_counts:
  physical: 1
  read: 7
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: XipHub Inc Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /draft/send
operation_count: 14
overview: 'XipHub Inc exposes 14 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: XipHub Inc
provider_slug: xipfax-com
slug: xipfax-com-agentic-access
source_filename: xipfax-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/xipfax-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 7\n    acting: 7\n  by_consequence:\n    read: 7\n    write: 6\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /quote\n  method: get\n  operationId: getQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fax\n- path: /quote\n  method: post\n  operationId: quoteNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - fax\n- path: /draft\n  method: get\n  operationId: getDraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fax\n- path: /draft/documents\n  method: post\n  operationId: addDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - fax\n- path: /draft/documents/{document_id}/complete\n  method: post\n  operationId: completeDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - fax\n- path: /draft/documents/{document_id}\n  method: delete\n  operationId: removeDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - fax\n- path: /draft/send\n  method: post\n  operationId: sendDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - fax\n- path: /faxes\n  method: get\n  operationId: listFaxes\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fax\n- path: /faxes/{fax_id}\n  method: get\n  operationId: getFax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fax\n- path: /faxes/{fax_id}/confirmation\n  method: get\n  operationId: getConfirmation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fax\n- path: /plan\n  method: get\n  operationId: getPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fax\n- path: /offices\n  method: get\n  operationId: listOffices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fax\n- path: /webhook-endpoints\n  method: post\n  operationId: registerWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-endpoints/{endpoint_id}\n  method: delete\n  operationId: removeWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/xipfax-com/agentic-access/xipfax-com-agentic-access.yml
summary_line: 14 operations · 7 acting
tags:
- Fax
- Online Fax
- Document Delivery
- IRS Fax Numbers
- AI Assistant
---
