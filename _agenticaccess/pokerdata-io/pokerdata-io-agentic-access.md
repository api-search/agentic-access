---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 29
api_specs:
- filename: pokerdata-io-grading-api-openapi.yml
  format: yaml
  label: PokerData Grading API
  slug: pokerdata-io-grading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-grading-api-openapi.yml
- filename: pokerdata-io-nlhe-api-openapi.yml
  format: yaml
  label: PokerData NLHE API
  slug: pokerdata-io-nlhe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-nlhe-api-openapi.yml
- filename: pokerdata-io-nlhe-mtt-8-max-api-openapi.yml
  format: yaml
  label: PokerData NLHE MTT 8-max API
  slug: pokerdata-io-nlhe-mtt-8-max-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-nlhe-mtt-8-max-api-openapi.yml
- filename: pokerdata-io-plo-6-max-api-openapi.yml
  format: yaml
  label: PokerData PLO 6-max API
  slug: pokerdata-io-plo-6-max-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-plo-6-max-api-openapi.yml
- filename: pokerdata-io-plo-9-max-api-openapi.yml
  format: yaml
  label: PokerData PLO 9-max API
  slug: pokerdata-io-plo-9-max-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-plo-9-max-api-openapi.yml
- filename: pokerdata-io-postflop-api-openapi.yml
  format: yaml
  label: PokerData Postflop API
  slug: pokerdata-io-postflop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-postflop-api-openapi.yml
- filename: pokerdata-io-replays-api-openapi.yml
  format: yaml
  label: PokerData Replays API
  slug: pokerdata-io-replays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-replays-api-openapi.yml
- filename: pokerdata-io-requests-api-openapi.yml
  format: yaml
  label: PokerData Requests API
  slug: pokerdata-io-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-requests-api-openapi.yml
consequence_counts:
  read: 29
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PokerData Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 31
overview: 'PokerData exposes 31 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PokerData
provider_slug: pokerdata-io
slug: pokerdata-io-agentic-access
source_filename: pokerdata-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pokerdata-io-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 29\n    acting: 2\n  by_consequence:\n    read: 29\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/ranges/games\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/nl/config\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/nl/range\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/nl/node\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/nl/v2\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/nl/v2/config\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/nl/v2/range\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/nl/v2/node\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/nl/v2/spots\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/plo\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/plo/config\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/plo/range\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/plo/node\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/plo/spots\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/plo9\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/plo9/config\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/plo9/range\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/plo9/node\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/ranges/plo9/spots\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/nlmtt8\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/nlmtt8/config\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/nlmtt8/range\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ranges/nlmtt8/node\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/ranges/nlmtt8/spots\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/postflop/catalog\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/postflop/node\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/grade/hands\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/requests\n  method: post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/requests\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/replays/{id}/data\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/replays/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pokerdata-io/agentic-access/pokerdata-io-agentic-access.yml
summary_line: 31 operations · 2 acting
tags:
- Poker
- GTO
- solver
- NLHE
- PLO
---
