---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 22
api_specs:
- filename: chikoh-com-contest-intelligence-api-openapi.yml
  format: yaml
  label: Chikoh Contest Intelligence API
  slug: chikoh-com-contest-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikoh-com/openapi/chikoh-com-contest-intelligence-api-openapi.yml
- filename: chikoh-com-entertainment-api-openapi.yml
  format: yaml
  label: Chikoh Entertainment API
  slug: chikoh-com-entertainment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikoh-com/openapi/chikoh-com-entertainment-api-openapi.yml
- filename: chikoh-com-entertainment-predictions-api-openapi.yml
  format: yaml
  label: Chikoh Entertainment Predictions API
  slug: chikoh-com-entertainment-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikoh-com/openapi/chikoh-com-entertainment-predictions-api-openapi.yml
- filename: chikoh-com-market-intelligence-api-openapi.yml
  format: yaml
  label: Chikoh Market Intelligence API
  slug: chikoh-com-market-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikoh-com/openapi/chikoh-com-market-intelligence-api-openapi.yml
- filename: chikoh-com-player-intelligence-api-openapi.yml
  format: yaml
  label: Chikoh Player Intelligence API
  slug: chikoh-com-player-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikoh-com/openapi/chikoh-com-player-intelligence-api-openapi.yml
- filename: chikoh-com-strategic-intelligence-api-openapi.yml
  format: yaml
  label: Chikoh Strategic Intelligence API
  slug: chikoh-com-strategic-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikoh-com/openapi/chikoh-com-strategic-intelligence-api-openapi.yml
consequence_counts:
  physical: 2
  read: 22
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Chikoh Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/get_trade_messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/get_trade_value
operation_count: 28
overview: 'Chikoh exposes 28 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 4 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Chikoh
provider_slug: chikoh-com
slug: chikoh-com-agentic-access
source_filename: chikoh-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-03'\nmethod: generated\nsource: openapi/chikoh-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 22\n    acting: 6\n  by_consequence:\n    read: 22\n    write: 4\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/tools/get_player_outlook\n  method: post\n  operationId: getPlayerOutlook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/compare_players\n  method: post\n  operationId: comparePlayers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /api/v1/tools/get_performance_breakdown\n  method: post\n  operationId: getPerformanceBreakdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/get_devils_advocate\n  method: post\n  operationId: getDevilsAdvocate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/get_roster_analysis\n  method: post\n  operationId: getRosterAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path:\
  \ /api/v1/tools/get_trade_value\n  method: post\n  operationId: getTradeValue\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /api/v1/tools/get_draft_rankings\n  method: post\n  operationId: getDraftRankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/get_waiver_trending\n  method: post\n  operationId: getWaiverTrending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/get_buy_sell_signals\n\
  \  method: post\n  operationId: getBuySellSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/get_breakout_candidates\n  method: post\n  operationId: getBreakoutCandidates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/get_injury_report\n  method: post\n  operationId: getInjuryReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/get_trade_messages\n  method: post\n  operationId: getTradeMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /api/v1/tools/get_press_conference\n  method: post\n  operationId: getPressConference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/get_roast\n  method: post\n  operationId: getRoast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/get_genre_recap\n  method: post\n  operationId: getGenreRecap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/get_sport_primer\n  method:\
  \ post\n  operationId: getSportPrimer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/get_show_predictions\n  method: post\n  operationId: getShowPredictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/get_awards_predictions\n  method: post\n  operationId: getAwardsPredictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/get_competition_analysis\n  method: post\n  operationId: getCompetitionAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n\
  \    - read\n- path: /api/v1/tools/get_celebrity_intel\n  method: post\n  operationId: getCelebrityIntel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/get_what_to_watch\n  method: post\n  operationId: getWhatToWatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/get_kalshi_tv_market\n  method: post\n  operationId: getKalshiTVMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/ask_chikoh\n  method: post\n  operationId: askChikoh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /api/v1/tools/analyze_pool_size_strategy\n  method: post\n  operationId: analyzePoolSizeStrategy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /api/v1/tools/run_scenario_simulation\n  method: post\n  operationId: runScenarioSimulation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /api/v1/tools/get_survivor_strategy\n\
  \  method: post\n  operationId: getSurvivorStrategy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/get_bracket_strategy\n  method: post\n  operationId: getBracketStrategy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /api/v1/tools/get_pickem_confidence\n  method: post\n  operationId: getPickemConfidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n"
source_yaml_url: https://artifacts.apis.io/chikoh-com/agentic-access/chikoh-com-agentic-access.yml
summary_line: 28 operations · 6 acting
tags:
- Company
- Fantasy Sports
- Sports Analytics
- Reality TV
- Predictions
- Gaming
- AI Agents
- MCP
---
