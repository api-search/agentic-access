---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 16
api_specs:
- filename: medsender-ai-documents-api-openapi.yml
  format: yaml
  label: Medsender AI Documents API
  slug: medsender-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medsender/openapi/medsender-ai-documents-api-openapi.yml
- filename: medsender-clients-api-openapi.yml
  format: yaml
  label: Medsender Clients API
  slug: medsender-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medsender/openapi/medsender-clients-api-openapi.yml
- filename: medsender-fax-numbers-api-openapi.yml
  format: yaml
  label: Medsender Fax Numbers API
  slug: medsender-fax-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medsender/openapi/medsender-fax-numbers-api-openapi.yml
- filename: medsender-received-faxes-api-openapi.yml
  format: yaml
  label: Medsender Received Faxes API
  slug: medsender-received-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medsender/openapi/medsender-received-faxes-api-openapi.yml
- filename: medsender-secure-links-api-openapi.yml
  format: yaml
  label: Medsender Secure Links API
  slug: medsender-secure-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medsender/openapi/medsender-secure-links-api-openapi.yml
- filename: medsender-sent-faxes-api-openapi.yml
  format: yaml
  label: Medsender Sent Faxes API
  slug: medsender-sent-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medsender/openapi/medsender-sent-faxes-api-openapi.yml
- filename: medsender-v3-fax-numbers-api-openapi.yml
  format: yaml
  label: Medsender V3 Fax Numbers API
  slug: medsender-v3-fax-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medsender/openapi/medsender-v3-fax-numbers-api-openapi.yml
- filename: medsender-v3-received-faxes-api-openapi.yml
  format: yaml
  label: Medsender V3 Received Faxes API
  slug: medsender-v3-received-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medsender/openapi/medsender-v3-received-faxes-api-openapi.yml
- filename: medsender-v3-sent-faxes-api-openapi.yml
  format: yaml
  label: Medsender V3 Sent Faxes API
  slug: medsender-v3-sent-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medsender/openapi/medsender-v3-sent-faxes-api-openapi.yml
consequence_counts:
  physical: 6
  read: 16
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Medsender Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v3/fax_numbers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v3/sent_faxes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /emails
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /fax_numbers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /received_faxes/{send_token}/forward_as_fax
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sent_faxes
operation_count: 28
overview: 'Medsender exposes 28 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 6 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Medsender
provider_slug: medsender
slug: medsender-agentic-access
source_filename: medsender-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/medsender-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 16\n    acting: 12\n  by_consequence:\n    read: 16\n    physical: 6\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /sent_faxes\n  method: get\n  operationId: listSentFaxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sent_faxes\n  method: post\n  operationId: createSentFax\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sent_faxes/{send_token}\n  method: get\n  operationId: getSentFax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /received_faxes\n  method: get\n  operationId: listReceivedFaxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /received_faxes/{send_token}\n  method: get\n  operationId: getReceivedFax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /received_faxes/test_receive\n  method: post\n  operationId: testReceiveFax\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /received_faxes/{send_token}/forward_as_fax\n  method: post\n  operationId: forwardReceivedFax\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fax_numbers\n  method: get\n  operationId: listFaxNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fax_numbers\n  method: post\n  operationId: createFaxNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fax_numbers/{slug}\n  method: get\n  operationId: getFaxNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fax_numbers/{slug}\n  method: patch\n  operationId: updateFaxNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients\n  method: get\n  operationId: listClients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /clients\n  method: post\n  operationId: createClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{client_id}\n  method: get\n  operationId: getClient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{client_id}\n  method: patch\n  operationId: updateClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /emails\n  method: post\n  operationId: createEmail\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /emails/{email_id}\n  method: get\n  operationId: getEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai_documents\n  method: get\n  operationId: listAiDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai_documents\n  method: post\n  operationId: createAiDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ai_documents/{ai_token}\n  method: get\n  operationId: getAiDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/sent_faxes\n  method: get\n  operationId: v3ListSentFaxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/sent_faxes\n  method: post\n  operationId: v3CreateSentFax\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/sent_faxes/{id}\n  method: get\n  operationId:\
  \ v3GetSentFax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/received_faxes\n  method: get\n  operationId: v3ListReceivedFaxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/received_faxes/{id}\n  method: get\n  operationId: v3GetReceivedFax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/received_faxes/{id}\n  method: patch\n  operationId: v3UpdateReceivedFax\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/fax_numbers\n\
  \  method: get\n  operationId: v3ListFaxNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/fax_numbers\n  method: post\n  operationId: v3CreateFaxNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/medsender/agentic-access/medsender-agentic-access.yml
summary_line: 28 operations · 12 acting
tags:
- Referral Management
- Fax Automation
- Patient Recapture
- Call Automation
- EHR Integration
---
