---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 15
api_specs:
- filename: pacevault-dev-games-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Games API
  slug: pacevault-dev-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-games-api-openapi.yml
- filename: pacevault-dev-lines-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Lines API
  slug: pacevault-dev-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-lines-api-openapi.yml
- filename: pacevault-dev-signals-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Signals API
  slug: pacevault-dev-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-signals-api-openapi.yml
- filename: pacevault-dev-account-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Account API
  slug: pacevault-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-account-api-openapi.yml
- filename: pacevault-dev-agent-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Agent API
  slug: pacevault-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-agent-api-openapi.yml
- filename: pacevault-dev-box-scores-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Box scores API
  slug: pacevault-dev-box-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-box-scores-api-openapi.yml
- filename: pacevault-dev-free-account-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Free & account API
  slug: pacevault-dev-free-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-free-account-api-openapi.yml
- filename: pacevault-dev-games-archive-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Games archive API
  slug: pacevault-dev-games-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-games-archive-api-openapi.yml
- filename: pacevault-dev-markets-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Markets API
  slug: pacevault-dev-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-markets-api-openapi.yml
- filename: pacevault-dev-realtime-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Realtime API
  slug: pacevault-dev-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-realtime-api-openapi.yml
consequence_counts:
  physical: 1
  read: 15
  safety-critical: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: PaceVault — Basketball Data API Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/key/recover
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/signals/test
operation_count: 21
overview: 'PaceVault — Basketball Data API exposes 21 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 4 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PaceVault — Basketball Data API
provider_slug: pacevault-dev
slug: pacevault-dev-agentic-access
source_filename: pacevault-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: generated\nsource: openapi/pacevault-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 15\n    acting: 6\n  by_consequence:\n    read: 15\n    safety-critical: 1\n    write: 4\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: get_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/boxscores\n  method: get\n  operationId: get_boxscores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/export\n  method: get\n  operationId: get_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/games\n  method: get\n  operationId: get_games\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/games/{game_id}\n  method: get\n  operationId: get_games_game_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/games/{line_id}/lines\n  method: get\n  operationId: get_games_line_id_lines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/games/{pvb_id}/boxscore\n  method: get\n  operationId: get_games_pvb_id_boxscore\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/key/recover\n  method: post\n  operationId: post_key_recover\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/leagues\n  method: get\n  operationId: get_leagues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quarter-lines\n  method: get\n  operationId: get_quarter_lines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals\n  method: get\n  operationId: get_signals\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/active\n  method: get\n  operationId: get_signals_active\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/deliveries\n  method: get\n  operationId: get_signals_deliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/subscribe\n  method: post\n  operationId: post_signals_subscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signals/subscriptions\n  method: get\n  operationId:\
  \ get_signals_subscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/test\n  method: post\n  operationId: post_signals_test\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signals/unsubscribe\n  method: post\n  operationId: post_signals_unsubscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signals/{signal_id}\n  method: get\n \
  \ operationId: get_signals_signal_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signup\n  method: post\n  operationId: post_signup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trial\n  method: post\n  operationId: post_trial\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: get_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pacevault-dev/agentic-access/pacevault-dev-agentic-access.yml
summary_line: 21 operations · 6 acting · 1 human-in-the-loop
tags:
- Basketball
- Data
- Sports
- Basketball Data
- Sports API
- Historical Data
- Live Scores
- Betting
- Developer Tools
- API Pricing
---
