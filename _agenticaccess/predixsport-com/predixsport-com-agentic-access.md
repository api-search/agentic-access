---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 46
api_specs:
- filename: predixsport-com-calibration-api-openapi.yml
  format: yaml
  label: Predixsport Calibration API
  slug: predixsport-com-calibration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-calibration-api-openapi.yml
- filename: predixsport-com-catalog-api-openapi.yml
  format: yaml
  label: Predixsport Catalog API
  slug: predixsport-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-catalog-api-openapi.yml
- filename: predixsport-com-clubs-api-openapi.yml
  format: yaml
  label: Predixsport Clubs API
  slug: predixsport-com-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-clubs-api-openapi.yml
- filename: predixsport-com-fantasy-api-openapi.yml
  format: yaml
  label: Predixsport Fantasy API
  slug: predixsport-com-fantasy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-fantasy-api-openapi.yml
- filename: predixsport-com-meta-api-openapi.yml
  format: yaml
  label: Predixsport Meta API
  slug: predixsport-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-meta-api-openapi.yml
- filename: predixsport-com-performance-api-openapi.yml
  format: yaml
  label: Predixsport Performance API
  slug: predixsport-com-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-performance-api-openapi.yml
- filename: predixsport-com-players-api-openapi.yml
  format: yaml
  label: Predixsport Players API
  slug: predixsport-com-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-players-api-openapi.yml
- filename: predixsport-com-predictions-api-openapi.yml
  format: yaml
  label: Predixsport Predictions API
  slug: predixsport-com-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-predictions-api-openapi.yml
- filename: predixsport-com-ratings-api-openapi.yml
  format: yaml
  label: Predixsport Ratings API
  slug: predixsport-com-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-ratings-api-openapi.yml
- filename: predixsport-com-simulations-api-openapi.yml
  format: yaml
  label: Predixsport Simulations API
  slug: predixsport-com-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-simulations-api-openapi.yml
- filename: predixsport-com-teams-api-openapi.yml
  format: yaml
  label: Predixsport Teams API
  slug: predixsport-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-teams-api-openapi.yml
consequence_counts:
  physical: 2
  read: 46
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Predixsport Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/fantasy/euroleague/me/transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/fantasy/nba/me/transfers
operation_count: 62
overview: 'Predixsport exposes 62 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 46 read, 14 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Predixsport
provider_slug: predixsport-com
slug: predixsport-com-agentic-access
source_filename: predixsport-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/predixsport-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 62\n  by_action_class:\n    connected: 46\n    acting: 16\n  by_consequence:\n    read: 46\n    write: 14\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/health\n  method: get\n  operationId: health_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sports\n  method: get\n  operationId: list_sports_v1_sports_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/models\n  method: get\n  operationId: list_models_v1_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/nba/upcoming\n  method: get\n  operationId: nba_upcoming_v1_predictions_nba_upcoming_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/euroleague/upcoming\n  method: get\n  operationId: euroleague_upcoming_v1_predictions_euroleague_upcoming_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/football/upcoming\n  method: get\n  operationId: football_upcoming_v1_predictions_football_upcoming_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /v1/predictions/tennis/upcoming\n  method: get\n  operationId: tennis_upcoming_v1_predictions_tennis_upcoming_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/wta/upcoming\n  method: get\n  operationId: wta_upcoming_v1_predictions_wta_upcoming_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/champions/upcoming\n  method: get\n  operationId: champions_upcoming_v1_predictions_champions_upcoming_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/nba/search\n  method: get\n  operationId: nba_search_v1_predictions_nba_search_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/euroleague/search\n  method: get\n  operationId: euroleague_search_v1_predictions_euroleague_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/football/search\n  method: get\n  operationId: football_search_v1_predictions_football_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/tennis/search\n  method: get\n  operationId: tennis_search_v1_predictions_tennis_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/wta/search\n  method: get\n  operationId: wta_search_v1_predictions_wta_search_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/champions/search\n  method: get\n  operationId: champions_search_v1_predictions_champions_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/champions/player-forecasts\n  method: get\n  operationId: champions_player_forecasts_v1_predictions_champions_player_forecasts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/nba/{match_id}\n  method: get\n  operationId: nba_match_detail_v1_predictions_nba__match_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/euroleague/{match_id}\n\
  \  method: get\n  operationId: euroleague_match_detail_v1_predictions_euroleague__match_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/football/{match_id}\n  method: get\n  operationId: football_match_detail_v1_predictions_football__match_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/tennis/{match_id}\n  method: get\n  operationId: tennis_match_detail_v1_predictions_tennis__match_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/wta/{match_id}\n  method: get\n  operationId: wta_match_detail_v1_predictions_wta__match_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/champions/{match_id}\n  method: get\n  operationId: champions_match_detail_v1_predictions_champions__match_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/nba/{match_id}/players\n  method: get\n  operationId: nba_match_players_v1_predictions_nba__match_id__players_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/nba/players/week\n  method: get\n  operationId: nba_players_week_v1_predictions_nba_players_week_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predictions/euroleague/{match_id}/players\n  method: get\n  operationId:\
  \ euroleague_match_players_v1_predictions_euroleague__match_id__players_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calibration/{sport}/{model_id}\n  method: get\n  operationId: calibration_for_model_v1_calibration__sport___model_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/performance/{sport}\n  method: get\n  operationId: performance_for_sport_v1_performance__sport__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/players/nba/{player}/prediction-performance\n  method: get\n  operationId: nba_player_prediction_performance_v1_players_nba__player__prediction_performance_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/players/euroleague/{player}/prediction-performance\n  method: get\n  operationId: euroleague_player_prediction_performance_v1_players_euroleague__player__prediction_performance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/players/champions/{player}/prediction-performance\n  method: get\n  operationId: champions_player_prediction_performance_v1_players_champions__player__prediction_performance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/players/tennis/{player}/prediction-performance\n  method: get\n  operationId: tennis_player_prediction_performance_v1_players_tennis__player__prediction_performance_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/players/wta/{player}/prediction-performance\n  method: get\n  operationId: wta_player_prediction_performance_v1_players_wta__player__prediction_performance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clubs/football/{club}/prediction-performance\n  method: get\n  operationId: football_club_prediction_performance_v1_clubs_football__club__prediction_performance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fantasy/euroleague/me\n  method: get\n  operationId: my_euroleague_fantasy_state_v1_fantasy_euroleague_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/fantasy/euroleague/me/roster\n  method: put\n  operationId: save_my_euroleague_fantasy_roster_v1_fantasy_euroleague_me_roster_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fantasy/euroleague/me/optimize\n  method: post\n  operationId: optimize_my_euroleague_fantasy_roster_v1_fantasy_euroleague_me_optimize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fantasy/euroleague/me/transfers\n  method: post\n  operationId: plan_my_euroleague_fantasy_transfers_v1_fantasy_euroleague_me_transfers_post\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fantasy/euroleague/me/recommendations/{snapshot_id}/apply\n  method: post\n  operationId: apply_my_euroleague_fantasy_recommendation_v1_fantasy_euroleague_me_recommendations__snapshot_id__apply_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fantasy/tennis/me\n  method: get\n  operationId: my_tennis_fantasy_state_v1_fantasy_tennis_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fantasy/tennis/me/roster\n  method: put\n  operationId: save_my_tennis_fantasy_roster_v1_fantasy_tennis_me_roster_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fantasy/tennis/me/optimize\n  method: post\n  operationId: optimize_my_tennis_fantasy_roster_v1_fantasy_tennis_me_optimize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fantasy/tennis/me/recommendations/{snapshot_id}/apply\n  method: post\n  operationId: apply_my_tennis_fantasy_recommendation_v1_fantasy_tennis_me_recommendations__snapshot_id__apply_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fantasy/nba/me\n  method: get\n  operationId: my_nba_fantasy_state_v1_fantasy_nba_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fantasy/nba/leaders\n  method: get\n  operationId: nba_fantasy_leaders_v1_fantasy_nba_leaders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fantasy/nba/me/roster\n  method: put\n  operationId: save_my_nba_fantasy_roster_v1_fantasy_nba_me_roster_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fantasy/nba/me/lineup\n  method: post\n  operationId: build_my_nba_fantasy_lineup_v1_fantasy_nba_me_lineup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fantasy/nba/me/scenario\n  method: post\n  operationId: plan_my_nba_fantasy_scenario_v1_fantasy_nba_me_scenario_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/fantasy/nba/me/transfers\n  method: post\n  operationId: plan_my_nba_fantasy_transfers_v1_fantasy_nba_me_transfers_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fantasy/nba/me/squad-builder\n  method: post\n  operationId: build_my_nba_fantasy_squad_v1_fantasy_nba_me_squad_builder_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fantasy/jobs/{job_id}\n  method: get\n  operationId: read_my_fantasy_job_v1_fantasy_jobs__job_id__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fantasy/fantacalcio/me\n  method: get\n  operationId: my_fantacalcio_state_v1_fantasy_fantacalcio_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fantasy/fantacalcio/leaders\n  method: get\n  operationId: fantacalcio_role_leaders_v1_fantasy_fantacalcio_leaders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fantasy/fantacalcio/players\n  method: get\n  operationId: search_fantacalcio_players_v1_fantasy_fantacalcio_players_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fantasy/fantacalcio/me/roster\n  method:\
  \ put\n  operationId: save_my_fantacalcio_roster_v1_fantasy_fantacalcio_me_roster_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fantasy/fantacalcio/me/optimize\n  method: post\n  operationId: optimize_my_fantacalcio_lineup_v1_fantasy_fantacalcio_me_optimize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fantasy/fantacalcio/me/lineup\n  method: post\n  operationId: declare_my_fantacalcio_lineup_v1_fantasy_fantacalcio_me_lineup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fantasy/fantacalcio/me/recommendations/{snapshot_id}/apply\n  method: post\n  operationId: apply_my_fantacalcio_recommendation_v1_fantasy_fantacalcio_me_recommendations__snapshot_id__apply_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/teams/nba/{team}/prediction-performance\n  method: get\n  operationId: nba_team_prediction_performance_v1_teams_nba__team__prediction_performance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/teams/euroleague/{team}/prediction-performance\n  method: get\n  operationId: euroleague_team_prediction_performance_v1_teams_euroleague__team__prediction_performance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ratings/{sport}\n  method: get\n  operationId: ratings_for_sport_v1_ratings__sport__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ratings/{sport}/history\n  method: get\n  operationId: ratings_history_for_sport_v1_ratings__sport__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/simulations/{sport}\n  method: get\n  operationId: simulations_for_sport_v1_simulations__sport__get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/predixsport-com/agentic-access/predixsport-com-agentic-access.yml
summary_line: 62 operations · 16 acting
tags:
- Sports
- Artificial Intelligence
- Predictions
- Analytics
- Basketball
- Football
- Tennis
---
