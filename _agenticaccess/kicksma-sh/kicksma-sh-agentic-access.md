---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 13
api_specs:
- filename: kicksma-sh-clubs-api-openapi.yml
  format: yaml
  label: Kicksmash Clubs API
  slug: kicksma-sh-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-clubs-api-openapi.yml
- filename: kicksma-sh-coaches-api-openapi.yml
  format: yaml
  label: Kicksmash Coaches API
  slug: kicksma-sh-coaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-coaches-api-openapi.yml
- filename: kicksma-sh-groups-api-openapi.yml
  format: yaml
  label: Kicksmash Groups API
  slug: kicksma-sh-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-groups-api-openapi.yml
- filename: kicksma-sh-keys-api-openapi.yml
  format: yaml
  label: Kicksmash Keys API
  slug: kicksma-sh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-keys-api-openapi.yml
- filename: kicksma-sh-matches-api-openapi.yml
  format: yaml
  label: Kicksmash Matches API
  slug: kicksma-sh-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-matches-api-openapi.yml
- filename: kicksma-sh-schedules-api-openapi.yml
  format: yaml
  label: Kicksmash Schedules API
  slug: kicksma-sh-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-schedules-api-openapi.yml
- filename: kicksma-sh-series-api-openapi.yml
  format: yaml
  label: Kicksmash Series API
  slug: kicksma-sh-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-series-api-openapi.yml
- filename: kicksma-sh-venues-api-openapi.yml
  format: yaml
  label: Kicksmash Venues API
  slug: kicksma-sh-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-venues-api-openapi.yml
- filename: kicksma-sh-webhooks-api-openapi.yml
  format: yaml
  label: Kicksmash Webhooks API
  slug: kicksma-sh-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-webhooks-api-openapi.yml
consequence_counts:
  read: 13
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kicksmash Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Kicksmash exposes 21 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kicksmash
provider_slug: kicksma-sh
slug: kicksma-sh-agentic-access
source_filename: kicksma-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/kicksma-sh-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 13\n    acting: 8\n  by_consequence:\n    read: 13\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/matches/{code}\n  method: get\n  operationId: getMatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/matches\n  method: post\n  operationId: createMatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/matches/{code}/join\n  method: post\n  operationId: joinMatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/boards/{slug}\n  method: get\n  operationId: getBoard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/series\n  method: get\n  operationId: listSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/series/{slug}\n  method: get\n  operationId: getSeries\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clubs\n  method: get\n  operationId: listClubs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clubs/{slug}\n  method: get\n  operationId: getClub\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/coaches\n  method: get\n  operationId: listCoaches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/coaches/{handle}\n  method: get\n  operationId: getCoach\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/coaches/{handle}/slots\n  method:\
  \ get\n  operationId: getCoachSlots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/coaches/{handle}/requests\n  method: post\n  operationId: requestCoach\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/coaches/{handle}/lessons\n  method: post\n  operationId: bookLesson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/coaches/{handle}/lessons/{id}\n  method: delete\n  operationId: cancelLesson\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/groups/{code}\n  method: get\n  operationId: getGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/schedule\n  method: get\n  operationId: getSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/schedule\n  method: post\n  operationId: postSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys\n  method: post\n  operationId: createKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/kicksma-sh/agentic-access/kicksma-sh-agentic-access.yml
summary_line: 21 operations · 8 acting
tags:
- Padel
- Sports
- Matchmaking
- Mobile App
- Social
---
