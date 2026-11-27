---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 31
api_specs:
- filename: infersports-dev-convert-api-openapi.yml
  format: yaml
  label: InferSports Convert API
  slug: infersports-dev-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infersports-dev/openapi/infersports-dev-convert-api-openapi.yml
- filename: infersports-dev-events-api-openapi.yml
  format: yaml
  label: InferSports Events API
  slug: infersports-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infersports-dev/openapi/infersports-dev-events-api-openapi.yml
- filename: infersports-dev-mcp-api-openapi.yml
  format: yaml
  label: InferSports MCP API
  slug: infersports-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infersports-dev/openapi/infersports-dev-mcp-api-openapi.yml
- filename: infersports-dev-metadata-api-openapi.yml
  format: yaml
  label: InferSports Metadata API
  slug: infersports-dev-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infersports-dev/openapi/infersports-dev-metadata-api-openapi.yml
- filename: infersports-dev-odds-api-openapi.yml
  format: yaml
  label: InferSports Odds API
  slug: infersports-dev-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infersports-dev/openapi/infersports-dev-odds-api-openapi.yml
- filename: infersports-dev-ops-api-openapi.yml
  format: yaml
  label: InferSports Ops API
  slug: infersports-dev-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infersports-dev/openapi/infersports-dev-ops-api-openapi.yml
- filename: infersports-dev-platform-api-openapi.yml
  format: yaml
  label: InferSports Platform API
  slug: infersports-dev-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infersports-dev/openapi/infersports-dev-platform-api-openapi.yml
- filename: infersports-dev-resolve-api-openapi.yml
  format: yaml
  label: InferSports Resolve API
  slug: infersports-dev-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infersports-dev/openapi/infersports-dev-resolve-api-openapi.yml
- filename: infersports-dev-results-api-openapi.yml
  format: yaml
  label: InferSports Results API
  slug: infersports-dev-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infersports-dev/openapi/infersports-dev-results-api-openapi.yml
consequence_counts:
  read: 31
  safety-critical: 2
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: InferSports Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /platform/keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/reset-password
operation_count: 53
overview: 'InferSports exposes 53 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read, 20 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: InferSports
provider_slug: infersports-dev
slug: infersports-dev-agentic-access
source_filename: infersports-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/infersports-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 53\n  by_action_class:\n    connected: 31\n    acting: 22\n  by_consequence:\n    read: 31\n    write: 20\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/sports\n  method: get\n  operationId: list_sports_v1_sports_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookmakers\n  method: get\n  operationId: list_bookmakers_v1_bookmakers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/leagues\n  method: get\n  operationId: list_leagues_v1_leagues_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/teams\n  method: get\n  operationId: list_teams_v1_teams_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: list_events_v1_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/live\n  method: get\n  operationId: list_live_events_v1_events_live_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}\n  method: get\n  operationId: get_event_v1_events__event_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}/state\n  method: get\n  operationId: get_event_state_v1_events__event_id__state_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}/odds\n  method: get\n  operationId: get_event_odds_v1_events__event_id__odds_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/odds/batch\n  method: post\n  operationId: get_odds_batch_v1_odds_batch_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}/opening\n  method: get\n  operationId: get_event_opening_v1_events__event_id__opening_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}/odds/{market_type}\n  method: get\n  operationId: get_event_odds_for_market_v1_events__event_id__odds__market_type__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/results\n  method: get\n  operationId: list_results_v1_results_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/results/{event_id}\n  method: get\n  operationId: get_result_v1_results__event_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/resolve/event\n  method: post\n  operationId: resolve_event_v1_resolve_event_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/resolve/team\n  method: post\n  operationId: resolve_team_v1_resolve_team_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/resolve/league\n  method: post\n  operationId: resolve_league_v1_resolve_league_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/convert/odds\n  method: post\n  operationId: convert_odds_v1_convert_odds_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert/handicap\n  method: post\n  operationId: convert_handicap_v1_convert_handicap_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mcp/tools\n  method: get\n  operationId: list_tools_v1_mcp_tools_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/mcp/get_sharp_line\n  method: post\n  operationId: get_sharp_line_v1_mcp_get_sharp_line_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mcp/find_match\n  method: post\n  operationId: find_match_v1_mcp_find_match_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mcp/get_match_odds\n  method: post\n  operationId: get_match_odds_v1_mcp_get_match_odds_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mcp/compare_lines\n  method: post\n  operationId: compare_lines_v1_mcp_compare_lines_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mcp/explain_handicap\n  method: post\n  operationId: explain_handicap_v1_mcp_explain_handicap_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mcp/list_today_matches\n  method: post\n  operationId: list_today_matches_v1_mcp_list_today_matches_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mcp/list_events\n  method: post\n  operationId: list_events_v1_mcp_list_events_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/mcp/match_info\n  method: post\n  operationId: match_info_v1_mcp_match_info_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mcp/list_bookmakers\n  method: post\n  operationId: list_bookmakers_v1_mcp_list_bookmakers_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mcp/get_opening_line\n  method: post\n  operationId: get_opening_line_v1_mcp_get_opening_line_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mcp/find_value\n  method: post\n  operationId: find_value_v1_mcp_find_value_post\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mcp/compare_prob\n  method: post\n  operationId: compare_prob_v1_mcp_compare_prob_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mcp/score_prob\n  method: post\n  operationId: score_prob_v1_mcp_score_prob_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mcp/find_arbitrage\n  method: post\n  operationId: find_arbitrage_v1_mcp_find_arbitrage_post\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mcp/scan_slate\n  method: post\n  operationId: scan_slate_v1_mcp_scan_slate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mcp/list_results\n  method: post\n  operationId: list_results_v1_mcp_list_results_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mcp/get_result\n  method: post\n  operationId: get_result_v1_mcp_get_result_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/signup\n\
  \  method: post\n  operationId: signup_platform_signup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/verify\n  method: post\n  operationId: verify_platform_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/resend-verification\n  method: post\n  operationId: resend_verification_platform_resend_verification_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/login\n  method: post\n  operationId: login_platform_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/forgot-password\n  method: post\n  operationId: forgot_password_platform_forgot_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/reset-password\n  method: post\n  operationId: reset_password_platform_reset_password_post\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /platform/logout\n  method: post\n  operationId: logout_platform_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/me\n  method: get\n  operationId: me_platform_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/account/plan\n  method: post\n  operationId: set_plan_platform_account_plan_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/keys\n  method: get\n  operationId: list_keys_platform_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/keys\n  method: post\n  operationId: create_key_platform_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/keys/{key_id}/rotate\n  method: post\n  operationId: rotate_key_platform_keys__key_id__rotate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/keys/{key_id}\n  method: delete\n  operationId: revoke_key_platform_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /platform/usage\n  method: get\n  operationId: usage_platform_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: usage_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/infersports-dev/agentic-access/infersports-dev-agentic-access.yml
summary_line: 53 operations · 22 acting · 2 human-in-the-loop
tags:
- Odds API
- Asian handicap
- Developer Tools
- Real-Time Data
---
