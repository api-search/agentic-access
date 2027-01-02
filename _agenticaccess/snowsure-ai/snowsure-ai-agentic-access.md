---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 66
api_specs:
- filename: snowsure-ai-ai-data-api-openapi.yml
  format: yaml
  label: SnowSure AI Data API
  slug: snowsure-ai-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-ai-data-api-openapi.yml
- filename: snowsure-ai-batch-api-openapi.yml
  format: yaml
  label: SnowSure Batch API
  slug: snowsure-ai-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-batch-api-openapi.yml
- filename: snowsure-ai-el-ni-o-api-openapi.yml
  format: yaml
  label: SnowSure El Niño API
  slug: snowsure-ai-el-ni-o-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-el-ni-o-api-openapi.yml
- filename: snowsure-ai-forecast-trust-api-openapi.yml
  format: yaml
  label: SnowSure Forecast Trust API
  slug: snowsure-ai-forecast-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-forecast-trust-api-openapi.yml
- filename: snowsure-ai-forecasts-api-openapi.yml
  format: yaml
  label: SnowSure Forecasts API
  slug: snowsure-ai-forecasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-forecasts-api-openapi.yml
- filename: snowsure-ai-images-api-openapi.yml
  format: yaml
  label: SnowSure Images API
  slug: snowsure-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-images-api-openapi.yml
- filename: snowsure-ai-jobs-api-openapi.yml
  format: yaml
  label: SnowSure Jobs API
  slug: snowsure-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-jobs-api-openapi.yml
- filename: snowsure-ai-journal-api-openapi.yml
  format: yaml
  label: SnowSure Journal API
  slug: snowsure-ai-journal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-journal-api-openapi.yml
- filename: snowsure-ai-maps-api-openapi.yml
  format: yaml
  label: SnowSure Maps API
  slug: snowsure-ai-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-maps-api-openapi.yml
- filename: snowsure-ai-ml-ai-trends-api-openapi.yml
  format: yaml
  label: SnowSure ML/AI Trends API
  slug: snowsure-ai-ml-ai-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-ml-ai-trends-api-openapi.yml
- filename: snowsure-ai-nlweb-api-openapi.yml
  format: yaml
  label: SnowSure NL Web API
  slug: snowsure-ai-nlweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-nlweb-api-openapi.yml
- filename: snowsure-ai-resorts-api-openapi.yml
  format: yaml
  label: SnowSure Resorts API
  slug: snowsure-ai-resorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-resorts-api-openapi.yml
- filename: snowsure-ai-snow-report-api-openapi.yml
  format: yaml
  label: SnowSure Snow Report API
  slug: snowsure-ai-snow-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-snow-report-api-openapi.yml
- filename: snowsure-ai-stations-api-openapi.yml
  format: yaml
  label: SnowSure Stations API
  slug: snowsure-ai-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-stations-api-openapi.yml
- filename: snowsure-ai-status-api-openapi.yml
  format: yaml
  label: SnowSure Status API
  slug: snowsure-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-status-api-openapi.yml
- filename: snowsure-ai-webhooks-api-openapi.yml
  format: yaml
  label: SnowSure Webhooks API
  slug: snowsure-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-webhooks-api-openapi.yml
consequence_counts:
  read: 66
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SnowSure Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 72
overview: 'SnowSure exposes 72 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 66 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SnowSure
provider_slug: snowsure-ai
slug: snowsure-ai-agentic-access
source_filename: snowsure-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/snowsure-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 72\n  by_action_class:\n    connected: 66\n    acting: 6\n  by_consequence:\n    read: 66\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/stations\n  method: get\n  operationId: listStations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stations/map\n  method: get\n  operationId: getStationsMap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stations/snowing-now\n\
  \  method: get\n  operationId: getStationsSnowingNow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stations/{country}/{station}\n  method: get\n  operationId: getStation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resorts\n  method: get\n  operationId: getResorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resorts/{slug}\n  method: get\n  operationId: getResortBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resorts/{slug}/avalanche\n  method: get\n  operationId: getResortAvalanche\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resorts/{slug}/conditions\n  method: get\n  operationId: getResortConditions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resorts/{slug}/monthly-snow\n  method: get\n  operationId: getResortMonthlySnow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resorts/{slug}/snowfall-history\n  method: get\n  operationId: getResortSnowfallHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/maps/{region}/snow-level\n  method: get\n  operationId: getRegionSnowLevel\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resorts/{slug}/forecast-bands\n  method: get\n  operationId: getResortForecastBands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resorts/{slug}/forecast-runs\n  method: get\n  operationId: getResortForecastRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/forecast/ranked\n  method: get\n  operationId: getRankedForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resorts/{slug}/webcams\n  method: get\n  operationId: getResortWebcams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /api/v1/resorts/{slug}/forecast-accuracy\n  method: get\n  operationId: getResortForecastAccuracy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/snow-report\n  method: get\n  operationId: getSnowReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ask\n  method: post\n  operationId: askSnowSure\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/faq\n  method: get\n  operationId: getSeedFaqIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/forecast-trust\n  method: get\n  operationId: getForecastTrust\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/trends\n  method: get\n  operationId: getTrendsCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/trends/summary\n  method: get\n  operationId: getTrendSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leaderboards/powder-days\n  method: get\n  operationId: getPowderDaysLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leaderboards/bluebird-days\n\
  \  method: get\n  operationId: getBluebirdDaysLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leaderboards/extended-outlook\n  method: get\n  operationId: getExtendedOutlookLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/avalanche\n  method: get\n  operationId: listAvalancheBulletins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bluebird-predictions\n  method: get\n  operationId: getBluebirdPredictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/model-accuracy\n  method: get\n  operationId: getModelAccuracy\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insights\n  method: get\n  operationId: getInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resorts/{slug}/score-components\n  method: get\n  operationId: getResortScoreComponents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resorts/{slug}/vs-last-year\n  method: get\n  operationId: getResortVsLastYear\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resorts/{slug}/season-stats\n  method: get\n  operationId: getResortSeasonStats\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resorts/{slug}/extended-outlook\n  method: get\n  operationId: getResortExtendedOutlook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resorts/{slug}/snowpack\n  method: get\n  operationId: getResortSnowpack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/forecasts/disagreement\n  method: get\n  operationId: getForecastDisagreement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/snow-data\n  method: get\n  operationId: getSnowData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/featured-maps\n  method: get\n  operationId: getFeaturedMaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accuracy-scorecard\n  method: get\n  operationId: getAccuracyScorecard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/blend-accuracy\n  method: get\n  operationId: getBlendAccuracy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/snow-events\n  method: get\n  operationId: getSnowEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/season-openings\n  method: get\n  operationId:\
  \ getSeasonOpenings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/powder-reels\n  method: get\n  operationId: getPowderReels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insights/catalog\n  method: get\n  operationId: getInsightsCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/intelligence\n  method: get\n  operationId: getIntelligence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: createWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}\n  method: get\n  operationId: getWebhookSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{id}\n  method: delete\n  operationId: deleteWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ask\n  method: get\n  operationId: nlwebAsk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /ask\n  method: post\n  operationId: nlwebAskPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/batch\n  method: post\n  operationId: batchRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jobs\n  method: post\n  operationId: createJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /api/v1/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/el-nino/signals\n  method: get\n  operationId: getElNinoSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/el-nino/resorts/{slug}\n  method: get\n  operationId: getElNinoResort\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/el-nino/scorecard\n  method: get\n  operationId: getElNinoScorecard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resorts/{slug}/trip-window\n  method: get\n  operationId: getResortTripWindow\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leaderboards/season\n  method: get\n  operationId: getSeasonLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leaderboards/best-powder-this-week\n  method: get\n  operationId: getBestPowderThisWeekLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/status\n  method: get\n  operationId: getServiceStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sommet\n  method: get\n  operationId: getSommetStatus\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/journal\n  method: get\n  operationId: listJournalPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/og\n  method: get\n  operationId: getOgImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/og/leaderboard/best-powder-this-week\n  method: get\n  operationId: getBestPowderThisWeekImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/og/leaderboard/most-powder-days\n  method: get\n  operationId: getMostPowderDaysImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/og/leaderboard/most-bluebird-days\n  method: get\n  operationId: getMostBluebirdDaysImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/og/leaderboard/most-accurate-model\n  method: get\n  operationId: getMostAccurateModelImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/og/resort/{slug}/rank\n  method: get\n  operationId: getResortRankImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/og/map-share/{region}\n  method: get\n  operationId: getMapShareCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/og/snow-summary/{slug}\n\
  \  method: get\n  operationId: getSnowSummaryShareCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/og/station/{country}/{slug}\n  method: get\n  operationId: getStationShareCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/og/powder-trip/{id}/{slide}\n  method: get\n  operationId: getPowderTripSlideImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/og/powder-trip/{id}/package\n  method: get\n  operationId: getPowderTripPackageImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/snowsure-ai/agentic-access/snowsure-ai-agentic-access.yml
summary_line: 72 operations · 6 acting
tags:
- Snow
- Weather
- Forecast
- Ski Resorts
- Real-Time Data
---
