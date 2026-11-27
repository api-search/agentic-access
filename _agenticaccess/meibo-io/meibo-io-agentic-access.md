---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 4
api_specs:
- filename: meibo-io-entries-api-openapi.yml
  format: yaml
  label: meibo Entries API
  slug: meibo-io-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meibo-io/openapi/meibo-io-entries-api-openapi.yml
- filename: meibo-io-invites-api-openapi.yml
  format: yaml
  label: meibo Invites API
  slug: meibo-io-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meibo-io/openapi/meibo-io-invites-api-openapi.yml
- filename: meibo-io-moderation-api-openapi.yml
  format: yaml
  label: meibo Moderation API
  slug: meibo-io-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meibo-io/openapi/meibo-io-moderation-api-openapi.yml
- filename: meibo-io-settings-api-openapi.yml
  format: yaml
  label: meibo Settings API
  slug: meibo-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meibo-io/openapi/meibo-io-settings-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: meibo Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/directory/invites
operation_count: 9
overview: 'meibo exposes 9 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: meibo
provider_slug: meibo-io
slug: meibo-io-agentic-access
source_filename: meibo-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/meibo-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 4\n    acting: 5\n  by_consequence:\n    read: 4\n    write: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/directory\n  method: get\n  operationId: readSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/directory\n  method: put\n  operationId: updateSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - directory\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/directory/entries\n  method: get\n  operationId: listEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - entries:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/directory/entries\n  method: post\n  operationId: createEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - entries:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/directory/entries/{id}\n  method: get\n  operationId: getEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - entries:read\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/directory/entries/{id}\n  method: put\n  operationId: updateEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - entries:write\n    - moderation\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/directory/entries/{id}\n  method: delete\n  operationId: deleteEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - moderation\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/directory/moderation\n  method: get\n  operationId: listModeration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - moderation\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/directory/invites\n  method: post\n  operationId: sendInvites\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - invites\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/meibo-io/agentic-access/meibo-io-agentic-access.yml
summary_line: 9 operations · 5 acting
tags:
- Education
- Directory
- Privacy
- Software-as-a-Service
- Schools
---
