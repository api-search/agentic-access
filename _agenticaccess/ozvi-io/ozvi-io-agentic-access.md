---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 13
api_specs:
- filename: ozvi-io-account-api-openapi.yml
  format: yaml
  label: Ozvi Account API
  slug: ozvi-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-account-api-openapi.yml
- filename: ozvi-io-board-api-openapi.yml
  format: yaml
  label: Ozvi Board API
  slug: ozvi-io-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-board-api-openapi.yml
- filename: ozvi-io-changelog-api-openapi.yml
  format: yaml
  label: Ozvi Changelog API
  slug: ozvi-io-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-changelog-api-openapi.yml
- filename: ozvi-io-comments-api-openapi.yml
  format: yaml
  label: Ozvi Comments API
  slug: ozvi-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-comments-api-openapi.yml
- filename: ozvi-io-integrations-api-openapi.yml
  format: yaml
  label: Ozvi Integrations API
  slug: ozvi-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-integrations-api-openapi.yml
- filename: ozvi-io-items-api-openapi.yml
  format: yaml
  label: Ozvi Items API
  slug: ozvi-io-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-items-api-openapi.yml
- filename: ozvi-io-people-api-openapi.yml
  format: yaml
  label: Ozvi People API
  slug: ozvi-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-people-api-openapi.yml
- filename: ozvi-io-votes-api-openapi.yml
  format: yaml
  label: Ozvi Votes API
  slug: ozvi-io-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-votes-api-openapi.yml
consequence_counts:
  read: 13
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ozvi Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Ozvi exposes 21 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ozvi
provider_slug: ozvi-io
slug: ozvi-io-agentic-access
source_filename: ozvi-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/ozvi-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 13\n    acting: 8\n  by_consequence:\n    read: 13\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items\n  method: get\n  operationId: listItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items\n  method: post\n  operationId: createItem\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /items/{number}\n  method: get\n  operationId: getItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items/{number}\n  method: patch\n  operationId: updateItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /items/{number}/merge\n  method: post\n  operationId: mergeItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /items/{number}/comments\n  method: get\n  operationId: listComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items/{number}/comments\n  method: post\n  operationId: createComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /items/{number}/votes\n  method: get\n  operationId: listVoters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items/{number}/votes\n  method:\
  \ post\n  operationId: castVote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /items/{number}/votes\n  method: delete\n  operationId: removeVote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags\n  method: get\n  operationId: listTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statuses\n  method: get\n  operationId: listStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changelog\n  method: get\n  operationId: listChangelog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changelog\n  method: post\n  operationId: createDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /changelog/{id}\n  method: get\n  operationId: getChangelogEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changelog/{id}/publish\n  method: post\n  operationId: publishChangelogEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /export\n  method: get\n  operationId: export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ozvi-io/agentic-access/ozvi-io-agentic-access.yml
summary_line: 21 operations · 8 acting
tags:
- Company
- Customer Feedback
- Bug Reporting
- Feature Requests
- Product Roadmap
- Changelog
- MCP
- Webhook
- Self-Hosted
---
