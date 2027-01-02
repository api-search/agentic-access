---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 50
api_specs:
- filename: precip-account-organizations-api-openapi.yml
  format: yaml
  label: Precip Account & Organizations API
  slug: precip-account-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-account-organizations-api-openapi.yml
- filename: precip-alert-rules-api-openapi.yml
  format: yaml
  label: Precip Alert Rules API
  slug: precip-alert-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-alert-rules-api-openapi.yml
- filename: precip-atmospheric-data-api-openapi.yml
  format: yaml
  label: Precip Atmospheric Data API
  slug: precip-atmospheric-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-atmospheric-data-api-openapi.yml
- filename: precip-bulk-export-api-openapi.yml
  format: yaml
  label: Precip Bulk Export API
  slug: precip-bulk-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-bulk-export-api-openapi.yml
- filename: precip-embed-widgets-api-openapi.yml
  format: yaml
  label: Precip Embed Widgets API
  slug: precip-embed-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-embed-widgets-api-openapi.yml
- filename: precip-forecast-api-openapi.yml
  format: yaml
  label: Precip Forecast API
  slug: precip-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-forecast-api-openapi.yml
- filename: precip-map-services-api-openapi.yml
  format: yaml
  label: Precip Map Services API
  slug: precip-map-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-map-services-api-openapi.yml
- filename: precip-mcp-servers-api-openapi.yml
  format: yaml
  label: Precip MCP Servers API
  slug: precip-mcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-mcp-servers-api-openapi.yml
- filename: precip-pay-per-use-x402-api-openapi.yml
  format: yaml
  label: Precip Pay-per-use (x402) API
  slug: precip-pay-per-use-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-pay-per-use-x402-api-openapi.yml
- filename: precip-precipitation-data-api-openapi.yml
  format: yaml
  label: Precip Precipitation Data API
  slug: precip-precipitation-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-precipitation-data-api-openapi.yml
- filename: precip-saved-locations-api-openapi.yml
  format: yaml
  label: Precip Saved Locations API
  slug: precip-saved-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-saved-locations-api-openapi.yml
- filename: precip-soil-data-api-openapi.yml
  format: yaml
  label: Precip Soil Data API
  slug: precip-soil-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-soil-data-api-openapi.yml
- filename: precip-webhooks-api-openapi.yml
  format: yaml
  label: Precip Webhooks API
  slug: precip-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 50
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Precip Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/webhooks/{id}/test
operation_count: 66
overview: 'Precip exposes 66 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 50 read, 15 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Precip
provider_slug: precip
slug: precip-agentic-access
source_filename: precip-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/precip-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 66\n  by_action_class:\n    connected: 50\n    acting: 16\n  by_consequence:\n    read: 50\n    write: 15\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/daily\n  method: get\n  operationId: daily_v1_api_v1_daily_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hourly\n  method: get\n  operationId: hourly_api_v1_hourly_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /api/v1/minutely\n  method: get\n  operationId: minutely_api_v1_minutely_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/15min\n  method: get\n  operationId: precip_15min_api_v1_15min_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/last-{hours}\n  method: get\n  operationId: last_n_hours_api_v1_last_hours_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/recent-rain\n  method: get\n  operationId: recent_rain_v1_api_v1_recent_rain_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/precip-since\n  method: get\n  operationId:\
  \ precip_since_api_v1_precip_since_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/precip-since\n  method: post\n  operationId: precip_since_api_v1_precip_since_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/map/{serviceName}/ImageServer/tile/{z}/{y}/{x}\n  method: get\n  operationId: a346ccc4-a550-4c70-9768-69079b20bace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/map/{serviceName}/ImageServer/getSamples\n  method: get\n  operationId: 2475fbd8-e8d7-44a0-beab-c4a7dc4b9117\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/map/{serviceName}/ImageServer/legend\n  method: get\n  operationId: aeb24a93-be7b-4554-bf79-375396936b31\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/map/{serviceName}/ImageServer/colors.json\n  method: get\n  operationId: 3095e73e-33a9-4f40-b850-930f25ad6893\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/soil-moisture-daily\n  method: get\n  operationId: soil_moisture_daily_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/soil-moisture-hourly\n  method: get\n  operationId: soil_moisture_hourly_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/temp-0-10cm-hourly\n  method: get\n  operationId: soil_temperature_hourly_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/snow-depth-daily\n  method: get\n  operationId: snow_depth_daily_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/temperature-hourly\n  method: get\n  operationId: temperature_hourly_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/specific-humidity-hourly\n  method: get\n  operationId: specific_humidity_hourly_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/relative-humidity-hourly\n  method: get\n  operationId: relative_humidity_hourly_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pressure-hourly\n  method: get\n  operationId: pressure_hourly_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/wind-speed-hourly\n  method: get\n  operationId: wind_speed_hourly_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/wind-speed-gust-hourly\n  method: get\n  operationId: wind_speed_gust_hourly_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/wind-direction-hourly\n  method: get\n  operationId: wind_direction_hourly_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cloud-cover-hourly\n  method: get\n  operationId: cloud_cover_hourly_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/solar-radiation-hourly\n  method: get\n  operationId: solar_radiation_hourly_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/forecast\n  method: get\n  operationId: forecast_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports\n\
  \  method: post\n  operationId: create_bulk_export\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/locations\n  method: get\n  operationId: list_saved_locations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/locations\n  method: post\n  operationId: create_saved_location\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/locations/{id}\n  method: delete\n  operationId: delete_saved_location\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs\n  method: get\n  operationId: list_organizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs\n  method: post\n  operationId: create_organization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/alert-rules\n  method: get\n  operationId: list_alert_rules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alert-rules\n  method: post\n  operationId: create_alert_rule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/alert-rules/{id}\n  method: get\n  operationId: get_alert_rule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alert-rules/{id}\n  method: patch\n  operationId: update_alert_rule\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/alert-rules/{id}\n  method: delete\n  operationId: delete_alert_rule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks\n  method: get\n  operationId: list_webhook_endpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: create_webhook_endpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}\n  method: get\n  operationId: get_webhook_endpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{id}\n  method: patch\n  operationId: update_webhook_endpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}\n  method: delete\n  operationId: delete_webhook_endpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/rotate-secret\n  method: post\n  operationId: rotate_webhook_secret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/test\n  method: post\n  operationId: send_webhook_test\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/deliveries\n  method: get\n  operationId: list_webhook_deliveries\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{id}/deliveries/{deliveryId}/replay\n  method: post\n  operationId: replay_webhook_delivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: 6c939b4a-0e6a-4f41-a80f-44d9e0c24708\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp-x402\n  method: post\n  operationId: mcp-x402-server\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embed/location\n  method: get\n  operationId: embed_location_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/api/v1/hourly\n  method: get\n  operationId: x402-api-v1-hourly-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/api/v1/minutely\n  method: get\n  operationId: x402-api-v1-minutely-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/api/v1/last-{hours}\n  method: get\n  operationId: x402-api-v1-last-hours-get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/api/v1/recent-rain\n  method: get\n  operationId: x402-api-v1-recent-rain-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/api/v1/soil-moisture-daily\n  method: get\n  operationId: x402-api-v1-soil-moisture-daily-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/api/v1/soil-moisture-hourly\n  method: get\n  operationId: x402-api-v1-soil-moisture-hourly-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/api/v1/temp-0-10cm-hourly\n  method: get\n  operationId: x402-api-v1-temp-0-10cm-hourly-get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/api/v1/temperature-hourly\n  method: get\n  operationId: x402-api-v1-temperature-hourly-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/api/v1/specific-humidity-hourly\n  method: get\n  operationId: x402-api-v1-specific-humidity-hourly-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/api/v1/relative-humidity-hourly\n  method: get\n  operationId: x402-api-v1-relative-humidity-hourly-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/api/v1/pressure-hourly\n  method: get\n  operationId: x402-api-v1-pressure-hourly-get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/api/v1/wind-speed-hourly\n  method: get\n  operationId: x402-api-v1-wind-speed-hourly-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/api/v1/wind-speed-gust-hourly\n  method: get\n  operationId: x402-api-v1-wind-speed-gust-hourly-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/api/v1/wind-direction-hourly\n  method: get\n  operationId: x402-api-v1-wind-direction-hourly-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/api/v1/cloud-cover-hourly\n  method: get\n  operationId: x402-api-v1-cloud-cover-hourly-get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/api/v1/solar-radiation-hourly\n  method: get\n  operationId: x402-api-v1-solar-radiation-hourly-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/precip/agentic-access/precip-agentic-access.yml
summary_line: 66 operations · 16 acting
tags:
- Company
- Weather
- Precipitation
- Climate
- Agriculture
- Geospatial
- Soil Moisture
- MCP
- x402
- Webhook
---
