---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: getinboxzero-com-rules-api-openapi.yml
  format: yaml
  label: Inbox Zero Rules API
  slug: getinboxzero-com-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getinboxzero-com/openapi/getinboxzero-com-rules-api-openapi.yml
- filename: getinboxzero-com-senders-api-openapi.yml
  format: yaml
  label: Inbox Zero Senders API
  slug: getinboxzero-com-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getinboxzero-com/openapi/getinboxzero-com-senders-api-openapi.yml
- filename: getinboxzero-com-stats-api-openapi.yml
  format: yaml
  label: Inbox Zero Stats API
  slug: getinboxzero-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getinboxzero-com/openapi/getinboxzero-com-stats-api-openapi.yml
consequence_counts:
  read: 4
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Inbox Zero Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Inbox Zero exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Inbox Zero
provider_slug: getinboxzero-com
slug: getinboxzero-com-agentic-access
source_filename: getinboxzero-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/getinboxzero-com-rules-api-openapi.yml, openapi/getinboxzero-com-senders-api-openapi.yml,\n  openapi/getinboxzero-com-stats-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 4\n    acting: 4\n  by_consequence:\n    read: 4\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /rules\n  method: get\n  operationId: listRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - RULES_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rules\n  method: post\n  operationId: createRule\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - RULES_WRITE\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rules/{id}\n  method: get\n  operationId: getRule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - RULES_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rules/{id}\n  method: put\n  operationId: replaceRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - RULES_WRITE\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rules/{id}\n  method: delete\n  operationId: deleteRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - RULES_WRITE\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /senders/unsubscribe\n  method: post\n  operationId: unsubscribeSender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SENDERS_UNSUBSCRIBE\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stats/by-period\n  method: get\n  operationId: getStatsByPeriod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - STATS_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/response-time\n  method: get\n  operationId: getStatsResponseTime\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - STATS_READ\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/getinboxzero-com/agentic-access/getinboxzero-com-agentic-access.yml
summary_line: 8 operations · 4 acting
tags:
- Email Management
- AI Assistant
- Email Automation
- Open Source
---
