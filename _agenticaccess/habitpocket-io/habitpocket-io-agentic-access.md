---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 8
api_specs:
- filename: habitpocket-io-publicaccount-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Account API
  slug: habitpocket-io-publicaccount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publicaccount-api-openapi.yml
- filename: habitpocket-io-publiccharts-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Charts API
  slug: habitpocket-io-publiccharts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publiccharts-api-openapi.yml
- filename: habitpocket-io-publicentries-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Entries API
  slug: habitpocket-io-publicentries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publicentries-api-openapi.yml
- filename: habitpocket-io-publichabits-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Habits API
  slug: habitpocket-io-publichabits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publichabits-api-openapi.yml
- filename: habitpocket-io-publiclayout-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Layout API
  slug: habitpocket-io-publiclayout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publiclayout-api-openapi.yml
- filename: habitpocket-io-publicsections-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Sections API
  slug: habitpocket-io-publicsections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publicsections-api-openapi.yml
- filename: habitpocket-io-publicstats-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Stats API
  slug: habitpocket-io-publicstats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publicstats-api-openapi.yml
consequence_counts:
  read: 8
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Habit Pocket Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Habit Pocket exposes 15 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Habit Pocket
provider_slug: habitpocket-io
slug: habitpocket-io-agentic-access
source_filename: habitpocket-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/habitpocket-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 8\n    acting: 7\n  by_consequence:\n    read: 8\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/charts\n  method: get\n  operationId: listCharts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/charts\n  method: post\n \
  \ operationId: createChart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/entries\n  method: get\n  operationId: listAllEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/habits\n  method: get\n  operationId: listHabits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/habits\n  method: post\n  operationId: createHabit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/habits/{habitId}\n  method: patch\n  operationId: updateHabit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/habits/{habitId}/entries\n  method: get\n  operationId: listHabitEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/habits/{habitId}/entries/{date}\n  method: put\n  operationId: setHabitEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/habits/{habitId}/entries/{date}\n  method: delete\n  operationId: clearHabitEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/layout\n  method: get\n  operationId: getLayout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/layout\n  method: put\n  operationId: setLayout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sections\n  method:\
  \ get\n  operationId: listSections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sections/{sectionId}\n  method: patch\n  operationId: renameSection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/habitpocket-io/agentic-access/habitpocket-io-agentic-access.yml
summary_line: 15 operations · 7 acting
tags:
- Company
- Habit Tracking
- Personal Productivity
- Health and Wellness
- Quantified Self
- MCP
- REST API
---
