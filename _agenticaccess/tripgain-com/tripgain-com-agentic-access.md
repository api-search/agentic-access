---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 24
api_specs:
- filename: tripgain-com-aggregate-api-openapi.yml
  format: yaml
  label: TripGain Aggregate API
  slug: tripgain-com-aggregate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgain-com/openapi/tripgain-com-aggregate-api-openapi.yml
- filename: tripgain-com-analytics-api-openapi.yml
  format: yaml
  label: TripGain Analytics API
  slug: tripgain-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgain-com/openapi/tripgain-com-analytics-api-openapi.yml
- filename: tripgain-com-auth-api-openapi.yml
  format: yaml
  label: TripGain Auth API
  slug: tripgain-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgain-com/openapi/tripgain-com-auth-api-openapi.yml
- filename: tripgain-com-config-api-openapi.yml
  format: yaml
  label: TripGain Config API
  slug: tripgain-com-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgain-com/openapi/tripgain-com-config-api-openapi.yml
- filename: tripgain-com-flight-analytics-api-api-openapi.yml
  format: yaml
  label: TripGain Flight Analytics API
  slug: tripgain-com-flight-analytics-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgain-com/openapi/tripgain-com-flight-analytics-api-api-openapi.yml
- filename: tripgain-com-flight-search-api-openapi.yml
  format: yaml
  label: TripGain Flight Search API
  slug: tripgain-com-flight-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgain-com/openapi/tripgain-com-flight-search-api-openapi.yml
- filename: tripgain-com-gateway-request-analytics-api-openapi.yml
  format: yaml
  label: TripGain Gateway Request Analytics API
  slug: tripgain-com-gateway-request-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgain-com/openapi/tripgain-com-gateway-request-analytics-api-openapi.yml
- filename: tripgain-com-gateway-response-analytics-api-openapi.yml
  format: yaml
  label: TripGain Gateway Response Analytics API
  slug: tripgain-com-gateway-response-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgain-com/openapi/tripgain-com-gateway-response-analytics-api-openapi.yml
- filename: tripgain-com-gatewaylog-api-openapi.yml
  format: yaml
  label: TripGain Gateway Log API
  slug: tripgain-com-gatewaylog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgain-com/openapi/tripgain-com-gatewaylog-api-openapi.yml
- filename: tripgain-com-hotel-search-api-openapi.yml
  format: yaml
  label: TripGain Hotel Search API
  slug: tripgain-com-hotel-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgain-com/openapi/tripgain-com-hotel-search-api-openapi.yml
- filename: tripgain-com-ingest-batch-api-openapi.yml
  format: yaml
  label: TripGain Ingest Batch API
  slug: tripgain-com-ingest-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgain-com/openapi/tripgain-com-ingest-batch-api-openapi.yml
- filename: tripgain-com-ingest-hotel-batch-api-openapi.yml
  format: yaml
  label: TripGain Ingest Hotel Batch API
  slug: tripgain-com-ingest-hotel-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgain-com/openapi/tripgain-com-ingest-hotel-batch-api-openapi.yml
- filename: tripgain-com-ingest-hotel-single-api-openapi.yml
  format: yaml
  label: TripGain Ingest Hotel Single API
  slug: tripgain-com-ingest-hotel-single-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgain-com/openapi/tripgain-com-ingest-hotel-single-api-openapi.yml
- filename: tripgain-com-ingest-single-api-openapi.yml
  format: yaml
  label: TripGain Ingest Single API
  slug: tripgain-com-ingest-single-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgain-com/openapi/tripgain-com-ingest-single-api-openapi.yml
- filename: tripgain-com-stats-api-openapi.yml
  format: yaml
  label: TripGain Stats API
  slug: tripgain-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripgain-com/openapi/tripgain-com-stats-api-openapi.yml
consequence_counts:
  read: 24
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TripGain Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 45
overview: 'TripGain exposes 45 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read and 21 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TripGain
provider_slug: tripgain-com
slug: tripgain-com-agentic-access
source_filename: tripgain-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/tripgain-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    acting: 21\n    connected: 24\n  by_consequence:\n    write: 21\n    read: 24\n  human_in_the_loop_required: 0\noperations:\n- path: /api/ingest-single\n  method: post\n  operationId: ingest_one_api_ingest_single_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ingest-batch\n  method: post\n  operationId: ingest_many_api_ingest_batch_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/stats/daily\n  method: get\n  operationId: stats_daily_api_stats_daily_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats/cheapest\n  method: get\n  operationId: stats_cheapest_api_stats_cheapest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/searchuuid/{searchuuid}\n  method: get\n  operationId: get_results_by_searchuuid_analytics_searchuuid__searchuuid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /analytics/resultid/{resultid}\n  method: get\n  operationId: get_results_by_resultid_analytics_resultid__resultid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/fare-timeline\n  method: get\n  operationId: fare_timeline_endpoint_analytics_fare_timeline_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/hotel/geo-trends\n  method: get\n  operationId: get_hotel_geo_trends_analytics_hotel_geo_trends_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/hotel/daily-total\n  method: get\n  operationId: daily_hotel_search_count_analytics_hotel_daily_total_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/hotel/cheapest-nearby\n  method: get\n  operationId: get_cheapest_nearby_hotels_analytics_hotel_cheapest_nearby_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/hotel/search\n  method: get\n  operationId: search_hotels_ingested_analytics_hotel_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/flight/date-grid\n  method: get\n  operationId: flight_date_grid_endpoint_analytics_flight_date_grid_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/hotel/date-grid\n  method: get\n  operationId: hotel_date_grid_endpoint_analytics_hotel_date_grid_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/hotel/price-history\n  method: get\n  operationId: hotel_price_history_endpoint_analytics_hotel_price_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/hotel/price-timeline\n  method: get\n  operationId: hotel_price_timeline_analytics_hotel_price_timeline_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aggregate\n  method: get\n  operationId: aggregate_flights_api_aggregate_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /config/lookaheads\n  method: get\n  operationId: fetch_lookaheads_config_lookaheads_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /config/lookaheads\n  method: post\n  operationId: insert_lookahead_config_lookaheads_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /config/lookaheads\n  method: delete\n  operationId: remove_lookahead_config_lookaheads_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /config/sectors\n  method: get\n  operationId: fetch_sectors_config_sectors_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /config/sectors\n  method: post\n  operationId: insert_sector_config_sectors_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /config/sectors\n  method: delete\n  operationId: remove_sector_config_sectors_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /config/intl/lookaheads\n  method: get\n  operationId: fetch_intl_lookaheads_config_intl_lookaheads_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /config/intl/lookaheads\n  method: post\n  operationId: insert_intl_lookahead_config_intl_lookaheads_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /config/intl/lookaheads\n  method: delete\n  operationId: remove_intl_lookahead_config_intl_lookaheads_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /config/intl/sectors\n  method: get\n  operationId: fetch_intl_sectors_config_intl_sectors_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /config/intl/sectors\n  method: post\n  operationId: insert_intl_sector_config_intl_sectors_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /config/intl/sectors\n  method: delete\n  operationId: remove_intl_sector_config_intl_sectors_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/login\n  method: post\n  operationId: login_auth_login_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/logout\n  method: post\n  operationId: logout_auth_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gatewaylog/request\n  method: post\n  operationId: log_flight_search_request_gatewaylog_request_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /gatewaylog/requests/bulk\n  method: post\n  operationId: log_flight_search_requests_bulk_gatewaylog_requests_bulk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gatewaylog/response\n  method: post\n  operationId: log_flight_search_response_gatewaylog_response_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gatewaylog/responses/bulk\n  method: post\n  operationId: log_flight_search_responses_bulk_gatewaylog_responses_bulk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gateway/analytics/requests/summary\n  method: post\n  operationId: request_summary_gateway_analytics_requests_summary_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gateway/analytics/requests/od-summary\n  method: post\n  operationId: od_summary_gateway_analytics_requests_od_summary_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /flights/grouped\n  method: get\n  operationId: search_grouped_flights_flights_grouped_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flights/concise\n  method: get\n  operationId: search_concise_flights_flights_concise_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ingest-hotel-single\n  method: post\n  operationId: ingest_hotel_one_api_ingest_hotel_single_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ingest-hotel-batch\n  method: post\n  operationId: ingest_hotel_many_api_ingest_hotel_batch_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/aggregate/hotels\n  method: get\n  operationId: aggregate_hotels_api_aggregate_hotels_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hotels/concise\n  method: get\n  operationId: search_concise_hotels_hotels_concise_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gateway/analytics/response/summary\n  method: post\n  operationId: response_insight_summary_gateway_analytics_response_summary_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /gateway/analytics/response/od-summary\n  method: post\n  operationId: response_insight_od_summary_gateway_analytics_response_od_summary_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tripgain-com/agentic-access/tripgain-com-agentic-access.yml
summary_line: 45 operations · 21 acting
tags:
- Travel
- Artificial Intelligence
- Corporate
- Expense Management
- Software
---
