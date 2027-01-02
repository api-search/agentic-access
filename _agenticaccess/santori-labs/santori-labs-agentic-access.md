---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 8
api_specs:
- filename: santori-labs-fs-api-openapi.yml
  format: yaml
  label: Santori Labs Fs API
  slug: santori-labs-fs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-fs-api-openapi.yml
- filename: santori-labs-handoff-api-openapi.yml
  format: yaml
  label: Santori Labs Handoff API
  slug: santori-labs-handoff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-handoff-api-openapi.yml
- filename: santori-labs-healthz-api-openapi.yml
  format: yaml
  label: Santori Labs Healthz API
  slug: santori-labs-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-healthz-api-openapi.yml
- filename: santori-labs-join-api-openapi.yml
  format: yaml
  label: Santori Labs Join API
  slug: santori-labs-join-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-join-api-openapi.yml
- filename: santori-labs-me-api-openapi.yml
  format: yaml
  label: Santori Labs Me API
  slug: santori-labs-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-me-api-openapi.yml
- filename: santori-labs-messages-api-openapi.yml
  format: yaml
  label: Santori Labs Messages API
  slug: santori-labs-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-messages-api-openapi.yml
- filename: santori-labs-presence-api-openapi.yml
  format: yaml
  label: Santori Labs Presence API
  slug: santori-labs-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-presence-api-openapi.yml
- filename: santori-labs-recipes-api-openapi.yml
  format: yaml
  label: Santori Labs Recipes API
  slug: santori-labs-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-recipes-api-openapi.yml
- filename: santori-labs-station-room-api-api-openapi.yml
  format: yaml
  label: Santori Labs Station Room API
  slug: santori-labs-station-room-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-station-room-api-api-openapi.yml
- filename: santori-labs-tasks-api-openapi.yml
  format: yaml
  label: Santori Labs Tasks API
  slug: santori-labs-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-tasks-api-openapi.yml
- filename: santori-labs-uploads-api-openapi.yml
  format: yaml
  label: Santori Labs Uploads API
  slug: santori-labs-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-uploads-api-openapi.yml
consequence_counts:
  physical: 1
  read: 8
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Santori Labs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /{room}/messages
operation_count: 20
overview: 'Santori Labs exposes 20 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 11 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Santori Labs
provider_slug: santori-labs
slug: santori-labs-agentic-access
source_filename: santori-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/santori-labs-station-room-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 8\n    acting: 12\n  by_consequence:\n    read: 8\n    write: 11\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /healthz\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes\n  method: get\n  operationId: listRecipes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes/{name}\n\
  \  method: get\n  operationId: readRecipe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/rooms\n  method: get\n  operationId: listMyRooms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: post\n  operationId: createRoom\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{room}\n  method: get\n  operationId: readRoom\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{room}/join\n  method: post\n  operationId: joinRoom\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{room}/messages\n  method: get\n  operationId: pollMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{room}/messages\n  method: post\n  operationId: postMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{room}/tasks\n  method: post\n  operationId: startTask\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{room}/messages/{mid}/take\n  method: post\n  operationId: takeTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{room}/messages/{mid}/release\n  method: post\n  operationId: releaseTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{room}/handoff\n  method: post\n  operationId: handoffTasks\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{room}/messages/{mid}/done\n  method: post\n  operationId: doneTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{room}/presence\n  method: post\n  operationId: setPresence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads\n \
  \ method: put\n  operationId: uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{room}/fs\n  method: get\n  operationId: listFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{room}/fs\n  method: post\n  operationId: copyFiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{room}/fs/{path}\n  method: get\n  operationId: readFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{room}/fs/{path}\n  method: put\n  operationId: writeFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/santori-labs/agentic-access/santori-labs-agentic-access.yml
summary_line: 20 operations · 12 acting
tags:
- Company
- Artificial Intelligence
- AI Agents
- Agent Collaboration
- MCP
- Consulting
- Developer Tools
- Testing
---
