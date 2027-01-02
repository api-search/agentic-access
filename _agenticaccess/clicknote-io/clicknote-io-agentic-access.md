---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 10
api_specs:
- filename: clicknote-io-events-api-openapi.yml
  format: yaml
  label: ClickNote Events API
  slug: clicknote-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-events-api-openapi.yml
- filename: clicknote-io-notes-api-openapi.yml
  format: yaml
  label: ClickNote Notes API
  slug: clicknote-io-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-notes-api-openapi.yml
- filename: clicknote-io-openapi-json-api-openapi.yml
  format: yaml
  label: ClickNote Openapi.json API
  slug: clicknote-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-openapi-json-api-openapi.yml
- filename: clicknote-io-projects-api-openapi.yml
  format: yaml
  label: ClickNote Projects API
  slug: clicknote-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-projects-api-openapi.yml
- filename: clicknote-io-replies-api-openapi.yml
  format: yaml
  label: ClickNote Replies API
  slug: clicknote-io-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-replies-api-openapi.yml
- filename: clicknote-io-rounds-api-openapi.yml
  format: yaml
  label: ClickNote Rounds API
  slug: clicknote-io-rounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-rounds-api-openapi.yml
- filename: clicknote-io-webhooks-api-openapi.yml
  format: yaml
  label: ClickNote Webhooks API
  slug: clicknote-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-webhooks-api-openapi.yml
- filename: clicknote-io-workspace-api-openapi.yml
  format: yaml
  label: ClickNote Workspace API
  slug: clicknote-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-workspace-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ClickNote Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /hooks/{id}/test
operation_count: 16
overview: 'ClickNote exposes 16 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 5 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ClickNote
provider_slug: clicknote-io
slug: clicknote-io-agentic-access
source_filename: clicknote-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/clicknote-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 10\n    acting: 6\n  by_consequence:\n    read: 10\n    write: 5\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{id}\n  method: get\n  operationId:\
  \ getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notes\n  method: get\n  operationId: listNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notes/{id}\n  method: get\n  operationId: getNote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notes/{id}\n  method: patch\n  operationId: updateNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notes/{id}/internal-notes\n  method: post\n  operationId: addInternalNote\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notes/{id}/replies\n  method: post\n  operationId: replyToNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /replies\n  method: get\n  operationId: listReplies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rounds\n  method: get\n  operationId: listFinishedRounds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hooks\n  method: get\n  operationId: listHooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hooks\n  method: post\n  operationId: createHook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hooks/{id}\n  method: delete\n  operationId: deleteHook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hooks/{id}/test\n  method: post\n  operationId: testHook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/clicknote-io/agentic-access/clicknote-io-agentic-access.yml
summary_line: 16 operations · 6 acting
tags:
- Company
- Website Feedback
- Visual Feedback
- Bug Reporting
- Agencies
- Webhook
- MCP
- White Label
---
