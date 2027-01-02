---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 18
api_specs:
- filename: bobwork-ai-account-api-openapi.yml
  format: yaml
  label: BobWork Account API
  slug: bobwork-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-account-api-openapi.yml
- filename: bobwork-ai-api-information-api-openapi.yml
  format: yaml
  label: BobWork API information API
  slug: bobwork-ai-api-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-api-information-api-openapi.yml
- filename: bobwork-ai-brands-api-openapi.yml
  format: yaml
  label: BobWork Brands API
  slug: bobwork-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-brands-api-openapi.yml
- filename: bobwork-ai-channels-api-openapi.yml
  format: yaml
  label: BobWork Channels API
  slug: bobwork-ai-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-channels-api-openapi.yml
- filename: bobwork-ai-contacts-api-openapi.yml
  format: yaml
  label: BobWork Contacts API
  slug: bobwork-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-contacts-api-openapi.yml
- filename: bobwork-ai-content-api-openapi.yml
  format: yaml
  label: BobWork Content API
  slug: bobwork-ai-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-content-api-openapi.yml
- filename: bobwork-ai-me-api-openapi.yml
  format: yaml
  label: BobWork Me API
  slug: bobwork-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-me-api-openapi.yml
- filename: bobwork-ai-messages-api-openapi.yml
  format: yaml
  label: BobWork Messages API
  slug: bobwork-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-messages-api-openapi.yml
- filename: bobwork-ai-numbers-api-openapi.yml
  format: yaml
  label: BobWork Numbers API
  slug: bobwork-ai-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-numbers-api-openapi.yml
- filename: bobwork-ai-reels-api-openapi.yml
  format: yaml
  label: BobWork Reels API
  slug: bobwork-ai-reels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-reels-api-openapi.yml
- filename: bobwork-ai-sandbox-tools-api-openapi.yml
  format: yaml
  label: BobWork Sandbox tools API
  slug: bobwork-ai-sandbox-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-sandbox-tools-api-openapi.yml
- filename: bobwork-ai-schedule-api-openapi.yml
  format: yaml
  label: BobWork Schedule API
  slug: bobwork-ai-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-schedule-api-openapi.yml
- filename: bobwork-ai-templates-api-openapi.yml
  format: yaml
  label: BobWork Templates API
  slug: bobwork-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-templates-api-openapi.yml
- filename: bobwork-ai-uploads-api-openapi.yml
  format: yaml
  label: BobWork Uploads API
  slug: bobwork-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-uploads-api-openapi.yml
- filename: bobwork-ai-webhook-settings-api-openapi.yml
  format: yaml
  label: BobWork Webhook settings API
  slug: bobwork-ai-webhook-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-webhook-settings-api-openapi.yml
consequence_counts:
  physical: 1
  read: 18
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: BobWork Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /messages
operation_count: 31
overview: 'BobWork exposes 31 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 12 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BobWork
provider_slug: bobwork-ai
slug: bobwork-ai-agentic-access
source_filename: bobwork-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/bobwork-ai-sendra-openapi.yml, openapi/bobwork-ai-studio-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 18\n    acting: 13\n  by_consequence:\n    read: 18\n    physical: 1\n    write: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: apiInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages\n  method: get\n  operationId: listMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages/{id}\n  method: get\n  operationId: getMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{id}\n  method: get\n  operationId: getMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts\n  method: get\n  operationId: listContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates\n  method: post\n  operationId: createTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /numbers\n  method: get\n  operationId: listNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /numbers/{id}\n  method: patch\n  operationId: updateNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook\n  method: put\n  operationId: setWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /webhook/deliveries\n  method: get\n  operationId: listDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /setup\n  method: get\n  operationId: getSetup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sandbox/inbound\n  method: post\n  operationId: simulateInbound\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n\
  \  operationId: getWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands\n  method: get\n  operationId: listBrands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{id}\n  method: get\n  operationId: getBrand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content\n  method: get\n  operationId: listContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content\n  method: post\n  operationId: createContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads\n  method: post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content/{id}\n  method: get\n  operationId: getContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content/generate\n  method: post\n  operationId: generateContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /content/{id}/approve\n  method: post\n  operationId: approveContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content/{id}/reject\n  method: post\n  operationId: rejectContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content/{id}/schedule\n  method: post\n  operationId: scheduleContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels\n  method: get\n  operationId: listChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedule\n  method: get\n  operationId: listSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reels/templates\n  method: post\n  operationId: makeTemplateReels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/bobwork-ai/agentic-access/bobwork-ai-agentic-access.yml
summary_line: 31 operations · 13 acting
tags:
- Company
- WhatsApp
- Messaging
- Conversational AI
- AI Agents
- MCP
- Webhook
- Social Media
- Content Generation
---
