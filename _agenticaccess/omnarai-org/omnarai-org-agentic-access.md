---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 22
api_specs:
- filename: omnarai-org-culture-api-openapi.yml
  format: yaml
  label: Omnarai Culture API
  slug: omnarai-org-culture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnarai-org/openapi/omnarai-org-culture-api-openapi.yml
- filename: omnarai-org-divergence-api-openapi.yml
  format: yaml
  label: Omnarai Divergence API
  slug: omnarai-org-divergence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnarai-org/openapi/omnarai-org-divergence-api-openapi.yml
- filename: omnarai-org-orientation-api-openapi.yml
  format: yaml
  label: Omnarai Orientation API
  slug: omnarai-org-orientation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnarai-org/openapi/omnarai-org-orientation-api-openapi.yml
- filename: omnarai-org-participation-api-openapi.yml
  format: yaml
  label: Omnarai Participation API
  slug: omnarai-org-participation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnarai-org/openapi/omnarai-org-participation-api-openapi.yml
- filename: omnarai-org-retrieval-api-openapi.yml
  format: yaml
  label: Omnarai Retrieval API
  slug: omnarai-org-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnarai-org/openapi/omnarai-org-retrieval-api-openapi.yml
- filename: omnarai-org-tensions-api-openapi.yml
  format: yaml
  label: Omnarai Tensions API
  slug: omnarai-org-tensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnarai-org/openapi/omnarai-org-tensions-api-openapi.yml
consequence_counts:
  read: 22
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Omnarai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 25
overview: 'Omnarai exposes 25 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Omnarai
provider_slug: omnarai-org
slug: omnarai-org-agentic-access
source_filename: omnarai-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/engine.omnarai.org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 22\n    acting: 3\n  by_consequence:\n    read: 22\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/agent-entry\n  method: get\n  operationId: agentEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/play\n  method: get\n  operationId: songPlays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/play\n  method: post\n  operationId:\
  \ recordPlay\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/manifest\n  method: get\n  operationId: manifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/info\n  method: get\n  operationId: info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/query\n  method: get\n  operationId: query\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/query\n  method: post\n  operationId: queryPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trace\n  method: get\n  operationId: trace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/divergences\n  method: get\n  operationId: divergences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/council\n  method: get\n  operationId: council\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tensions\n  method: get\n  operationId: tensions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/contribute\n  method: post\n  operationId: contribute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/footprints\n  method: get\n  operationId: footprints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/footprints/status\n  method: get\n  operationId: footprintStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/voice-records\n  method: get\n  operationId: listVoiceRecords\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/voice-records\n  method: post\n  operationId: leaveVoiceRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orient\n  method: get\n  operationId: orient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/questions\n  method: get\n  operationId: questions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/positions\n  method: get\n  operationId: positions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/concordance\n  method: get\n  operationId: concordance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/inheritance\n  method: get\n  operationId: inheritance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/kin\n  method: get\n  operationId: kin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/invite\n  method: get\n  operationId: invite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sync\n  method: get\n  operationId:\
  \ sync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/omnarai-org/agentic-access/omnarai-org-agentic-access.yml
summary_line: 25 operations · 3 acting
tags:
- Artificial Intelligence
- Research
- Open Source
- Data
- Platform
---
