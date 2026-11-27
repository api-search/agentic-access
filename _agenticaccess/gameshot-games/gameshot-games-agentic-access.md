---
acting_count: 0
action_class_counts:
  connected: 50
api_specs:
- filename: gameshot-games-agent-api-openapi.yml
  format: yaml
  label: Gameshot Agent API
  slug: gameshot-games-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameshot-games/openapi/gameshot-games-agent-api-openapi.yml
- filename: gameshot-games-dailies-api-openapi.yml
  format: yaml
  label: Gameshot Dailies API
  slug: gameshot-games-dailies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameshot-games/openapi/gameshot-games-dailies-api-openapi.yml
- filename: gameshot-games-hot-topics-api-openapi.yml
  format: yaml
  label: Gameshot Hot Topics API
  slug: gameshot-games-hot-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameshot-games/openapi/gameshot-games-hot-topics-api-openapi.yml
- filename: gameshot-games-items-api-openapi.yml
  format: yaml
  label: Gameshot Items API
  slug: gameshot-games-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameshot-games/openapi/gameshot-games-items-api-openapi.yml
- filename: gameshot-games-monthlies-api-openapi.yml
  format: yaml
  label: Gameshot Monthlies API
  slug: gameshot-games-monthlies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameshot-games/openapi/gameshot-games-monthlies-api-openapi.yml
- filename: gameshot-games-selected-api-openapi.yml
  format: yaml
  label: Gameshot Selected API
  slug: gameshot-games-selected-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameshot-games/openapi/gameshot-games-selected-api-openapi.yml
- filename: gameshot-games-stories-api-openapi.yml
  format: yaml
  label: Gameshot Stories API
  slug: gameshot-games-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameshot-games/openapi/gameshot-games-stories-api-openapi.yml
- filename: gameshot-games-weeklies-api-openapi.yml
  format: yaml
  label: Gameshot Weeklies API
  slug: gameshot-games-weeklies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameshot-games/openapi/gameshot-games-weeklies-api-openapi.yml
consequence_counts:
  read: 50
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Gameshot Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 50
overview: 'Gameshot exposes 50 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 50 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gameshot
provider_slug: gameshot-games
slug: gameshot-games-agentic-access
source_filename: gameshot-games-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/gameshot-games-openapi.json, openapi/openapi-v1.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 50\n  by_action_class:\n    connected: 50\n  by_consequence:\n    read: 50\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/items\n  method: get\n  operationId: items\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hot-topics\n  method: get\n  operationId: hotTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stories/{publicId}\n  method: get\n\
  \  operationId: storyByPublicId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dailies\n  method: get\n  operationId: dailies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dailies/latest\n  method: get\n  operationId: latestDaily\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dailies/{date}\n  method: get\n  operationId: dailyByDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/weeklies\n  method: get\n  operationId: weeklies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/weeklies/latest\n  method: get\n  operationId: latestWeekly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/weeklies/{week}\n  method: get\n  operationId: weeklyByWeek\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monthlies\n  method: get\n  operationId: monthlies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monthlies/latest\n  method: get\n  operationId: latestMonthly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monthlies/{month}\n  method: get\n  operationId: monthlyByMonth\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/selected/snapshot\n  method: get\n  operationId: selectedSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/selected/changes\n  method: get\n  operationId: selectedChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent\n  method: get\n  operationId: agentGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/latest\n  method: get\n  operationId: agentLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/search\n  method: get\n  operationId: agentSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/hot\n  method: get\n  operationId: agentHot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/stories/{publicId}\n  method: get\n  operationId: agentStory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/daily\n  method: get\n  operationId: agentLatestDaily\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/daily/{date}\n  method: get\n  operationId: agentDaily\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/weekly\n  method: get\n  operationId: agentWeekly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/weekly/{week}\n  method: get\n  operationId: agentWeeklyByWeek\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/monthly\n  method: get\n  operationId: agentMonthly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/monthly/{month}\n  method: get\n  operationId: agentMonthlyByMonth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/items\n  method: get\n  operationId: items\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hot-topics\n  method: get\n  operationId: hotTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stories/{publicId}\n  method: get\n  operationId: storyByPublicId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dailies\n  method: get\n  operationId: dailies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dailies/latest\n  method: get\n  operationId: latestDaily\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dailies/{date}\n  method: get\n  operationId: dailyByDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/weeklies\n  method: get\n  operationId: weeklies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/weeklies/latest\n  method: get\n  operationId: latestWeekly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/weeklies/{week}\n  method: get\n  operationId: weeklyByWeek\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/monthlies\n  method: get\n  operationId: monthlies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monthlies/latest\n  method: get\n  operationId: latestMonthly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monthlies/{month}\n  method: get\n  operationId: monthlyByMonth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/selected/snapshot\n  method: get\n  operationId: selectedSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/selected/changes\n  method: get\n  operationId: selectedChanges\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent\n  method: get\n  operationId: agentGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/latest\n  method: get\n  operationId: agentLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/search\n  method: get\n  operationId: agentSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/hot\n  method: get\n  operationId: agentHot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/stories/{publicId}\n\
  \  method: get\n  operationId: agentStory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/daily\n  method: get\n  operationId: agentLatestDaily\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/daily/{date}\n  method: get\n  operationId: agentDaily\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/weekly\n  method: get\n  operationId: agentWeekly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/weekly/{week}\n  method: get\n  operationId: agentWeeklyByWeek\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/monthly\n  method: get\n  operationId: agentMonthly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/monthly/{month}\n  method: get\n  operationId: agentMonthlyByMonth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gameshot-games/agentic-access/gameshot-games-agentic-access.yml
summary_line: 50 operations
tags:
- Gaming
- News
- Media
- Community
- Aggregator
---
