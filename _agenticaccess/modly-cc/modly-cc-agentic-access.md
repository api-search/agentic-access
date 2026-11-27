---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 6
api_specs:
- filename: modly-cc-guild-api-openapi.yml
  format: yaml
  label: Modly Guild API
  slug: modly-cc-guild-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modly-cc/openapi/modly-cc-guild-api-openapi.yml
- filename: modly-cc-leveling-api-openapi.yml
  format: yaml
  label: Modly Leveling API
  slug: modly-cc-leveling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modly-cc/openapi/modly-cc-leveling-api-openapi.yml
- filename: modly-cc-moderation-api-openapi.yml
  format: yaml
  label: Modly Moderation API
  slug: modly-cc-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modly-cc/openapi/modly-cc-moderation-api-openapi.yml
- filename: modly-cc-modules-api-openapi.yml
  format: yaml
  label: Modly Modules API
  slug: modly-cc-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modly-cc/openapi/modly-cc-modules-api-openapi.yml
consequence_counts:
  read: 6
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Modly Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Modly exposes 7 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Modly
provider_slug: modly-cc
slug: modly-cc-agentic-access
source_filename: modly-cc-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/modly-cc-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 6\n    acting: 1\n  by_consequence:\n    read: 6\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /guild\n  method: get\n  operationId: getGuild\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules\n  method: get\n  operationId: listModules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleId}/schema\n  method: get\n  operationId:\
  \ getModuleSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleId}/config\n  method: get\n  operationId: getModuleConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleId}/config\n  method: put\n  operationId: updateModuleConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /leveling/leaderboard\n  method: get\n  operationId: getLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /moderation/cases\n\
  \  method: get\n  operationId: getModerationCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/modly-cc/agentic-access/modly-cc-agentic-access.yml
summary_line: 7 operations · 1 acting
tags:
- Discord
- Bot
- Moderation
- Artificial Intelligence
- Community
---
