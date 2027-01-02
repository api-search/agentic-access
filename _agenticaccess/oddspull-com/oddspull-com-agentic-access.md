---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 24
api_specs:
- filename: oddspull-com-account-api-openapi.yml
  format: yaml
  label: OddsPull Account API
  slug: oddspull-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-account-api-openapi.yml
- filename: oddspull-com-books-api-openapi.yml
  format: yaml
  label: OddsPull Books API
  slug: oddspull-com-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-books-api-openapi.yml
- filename: oddspull-com-changes-api-openapi.yml
  format: yaml
  label: OddsPull Changes API
  slug: oddspull-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-changes-api-openapi.yml
- filename: oddspull-com-events-api-openapi.yml
  format: yaml
  label: OddsPull Events API
  slug: oddspull-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-events-api-openapi.yml
- filename: oddspull-com-health-api-openapi.yml
  format: yaml
  label: OddsPull Health API
  slug: oddspull-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-health-api-openapi.yml
- filename: oddspull-com-history-api-openapi.yml
  format: yaml
  label: OddsPull History API
  slug: oddspull-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-history-api-openapi.yml
- filename: oddspull-com-leagues-api-openapi.yml
  format: yaml
  label: OddsPull Leagues API
  slug: oddspull-com-leagues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-leagues-api-openapi.yml
- filename: oddspull-com-markets-api-openapi.yml
  format: yaml
  label: OddsPull Markets API
  slug: oddspull-com-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-markets-api-openapi.yml
- filename: oddspull-com-mcp-api-openapi.yml
  format: yaml
  label: OddsPull MCP API
  slug: oddspull-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-mcp-api-openapi.yml
- filename: oddspull-com-odds-api-openapi.yml
  format: yaml
  label: OddsPull Odds API
  slug: oddspull-com-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-odds-api-openapi.yml
- filename: oddspull-com-participants-api-openapi.yml
  format: yaml
  label: OddsPull Participants API
  slug: oddspull-com-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-participants-api-openapi.yml
- filename: oddspull-com-scores-api-openapi.yml
  format: yaml
  label: OddsPull Scores API
  slug: oddspull-com-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-scores-api-openapi.yml
- filename: oddspull-com-sport-keys-api-openapi.yml
  format: yaml
  label: OddsPull Sport Keys API
  slug: oddspull-com-sport-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-sport-keys-api-openapi.yml
- filename: oddspull-com-sports-api-openapi.yml
  format: yaml
  label: OddsPull Sports API
  slug: oddspull-com-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-sports-api-openapi.yml
- filename: oddspull-com-status-api-openapi.yml
  format: yaml
  label: OddsPull Status API
  slug: oddspull-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-status-api-openapi.yml
- filename: oddspull-com-stream-api-openapi.yml
  format: yaml
  label: OddsPull Stream API
  slug: oddspull-com-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-stream-api-openapi.yml
consequence_counts:
  read: 24
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OddsPull Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 25
overview: 'OddsPull exposes 25 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OddsPull
provider_slug: oddspull-com
slug: oddspull-com-agentic-access
source_filename: oddspull-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: generated\nsource: openapi/oddspull-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 24\n    acting: 1\n  by_consequence:\n    read: 24\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/status\n  method: get\n  operationId: public_status_v1_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: health_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sports\n  method:\
  \ get\n  operationId: list_sports_v1_sports_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leagues\n  method: get\n  operationId: list_leagues_v1_leagues_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/books\n  method: get\n  operationId: list_books_v1_books_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets\n  method: get\n  operationId: list_markets_v1_markets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: get\n  operationId: account_v1_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: list_events_v1_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}\n  method: get\n  operationId: get_event_v1_events__event_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}/odds\n  method: get\n  operationId: get_odds_v1_events__event_id__odds_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/odds\n  method: get\n  operationId: bulk_odds_v1_odds_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/changes\n  method: get\n  operationId: changes_v1_changes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/history/odds\n  method: get\n  operationId: history_odds_v1_history_odds_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/history/snapshot\n  method: get\n  operationId: history_snapshot_v1_history_snapshot_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/history/closing\n  method: get\n  operationId: history_closing_v1_history_closing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/history/clv\n  method:\
  \ get\n  operationId: history_clv_v1_history_clv_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/history/events\n  method: get\n  operationId: history_events_v1_history_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scores\n  method: get\n  operationId: scores_v1_scores_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/participants\n  method: get\n  operationId: participants_v1_participants_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stream/sse\n  method: get\n  operationId: stream_sse_v1_stream_sse_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mcp\n  method: post\n  operationId: mcp_endpoint_v1_mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/events/{event_id}/odds\n  method: get\n  operationId: v2_event_odds_v2_events__event_id__odds_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/odds\n  method: get\n  operationId: v2_odds_v2_odds_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/books\n  method: get\n  operationId: v2_books_v2_books_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sport_keys\n  method: get\n  operationId: v2_sport_keys_v2_sport_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/oddspull-com/agentic-access/oddspull-com-agentic-access.yml
summary_line: 25 operations · 1 acting
tags:
- Company
- Sports
- Odds
- Betting
---
