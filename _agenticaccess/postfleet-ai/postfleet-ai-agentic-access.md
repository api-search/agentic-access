---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 6
api_specs:
- filename: postfleet-ai-comprehend-api-openapi.yml
  format: yaml
  label: Postfleet Comprehend API
  slug: postfleet-ai-comprehend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-comprehend-api-openapi.yml
- filename: postfleet-ai-domains-api-openapi.yml
  format: yaml
  label: Postfleet Domains API
  slug: postfleet-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-domains-api-openapi.yml
- filename: postfleet-ai-drafts-api-openapi.yml
  format: yaml
  label: Postfleet Drafts API
  slug: postfleet-ai-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-drafts-api-openapi.yml
- filename: postfleet-ai-mailboxes-api-openapi.yml
  format: yaml
  label: Postfleet Mailboxes API
  slug: postfleet-ai-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-mailboxes-api-openapi.yml
- filename: postfleet-ai-messages-api-openapi.yml
  format: yaml
  label: Postfleet Messages API
  slug: postfleet-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-messages-api-openapi.yml
- filename: postfleet-ai-send-api-openapi.yml
  format: yaml
  label: Postfleet Send API
  slug: postfleet-ai-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-send-api-openapi.yml
consequence_counts:
  physical: 3
  read: 6
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Postfleet Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/domains
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/drafts/{id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/send
operation_count: 15
overview: 'Postfleet exposes 15 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 6 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Postfleet
provider_slug: postfleet-ai
slug: postfleet-ai-agentic-access
source_filename: postfleet-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/postfleet-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 9\n    connected: 6\n  by_consequence:\n    physical: 3\n    read: 6\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/send\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/messages\n  method: get\n  operationId:\
  \ listMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/messages/{id}\n  method: get\n  operationId: getMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mailboxes\n  method: get\n  operationId: listMailboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mailboxes\n  method: post\n  operationId: createMailbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/domains\n  method: post\n  operationId:\
  \ createDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/domains\n  method: get\n  operationId: listDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domains/{id}/verify\n  method: post\n  operationId: verifyDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/drafts\n  method: post\n  operationId: createDraft\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/drafts\n  method: get\n  operationId: listDrafts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/drafts/{id}\n  method: get\n  operationId: getDraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/drafts/{id}\n  method: patch\n  operationId: updateDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /api/v1/drafts/{id}\n  method: delete\n  operationId: deleteDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/drafts/{id}/send\n  method: post\n  operationId: sendDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/comprehend\n  method: post\n  operationId: comprehendEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/postfleet-ai/agentic-access/postfleet-ai-agentic-access.yml
summary_line: 15 operations · 9 acting
tags:
- Email Infrastructure
- AI Agents
- JSON Extraction
- Developer Tools
---
