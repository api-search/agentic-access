---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 25
api_specs:
- filename: airroi-calculator-api-openapi.yml
  format: yaml
  label: AirROI Calculator API
  slug: airroi-calculator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airroi/openapi/airroi-calculator-api-openapi.yml
- filename: airroi-listings-api-openapi.yml
  format: yaml
  label: AirROI Listings API
  slug: airroi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airroi/openapi/airroi-listings-api-openapi.yml
- filename: airroi-markets-api-openapi.yml
  format: yaml
  label: AirROI Markets API
  slug: airroi-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airroi/openapi/airroi-markets-api-openapi.yml
- filename: airroi-price-recommendation-api-openapi.yml
  format: yaml
  label: AirROI Price Recommendation API
  slug: airroi-price-recommendation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airroi/openapi/airroi-price-recommendation-api-openapi.yml
consequence_counts:
  read: 25
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AirROI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'AirROI exposes 29 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AirROI
provider_slug: airroi
slug: airroi-agentic-access
source_filename: airroi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/airroi-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 25\n    acting: 4\n  by_consequence:\n    read: 25\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /listings\n  method: get\n  operationId: getListingDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/batch\n  method: post\n  operationId: batchListings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listings/comparables\n  method: get\n  operationId: getComparableListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/search/market\n  method: post\n  operationId: searchListingsByMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/search/radius\n  method: post\n  operationId: searchListingsByRadius\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/search/polygon\n  method: post\n  operationId: searchListingsByPolygon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /listings/metrics/all\n  method: get\n  operationId: getListingMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/future/rates\n  method: get\n  operationId: getFutureRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/live/calendar\n  method: get\n  operationId: getLiveListingCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/live/rates\n  method: get\n  operationId: getLiveListingRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/live/availability\n  method: get\n  operationId:\
  \ getLiveListingAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/live/ranking\n  method: post\n  operationId: getLiveListingRanking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/live/scan\n  method: post\n  operationId: scanLiveListings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /markets/search\n  method: get\n  operationId: searchMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/lookup\n\
  \  method: get\n  operationId: lookupMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/summary\n  method: post\n  operationId: getMarketSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/metrics/all\n  method: post\n  operationId: getMarketMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/metrics/occupancy\n  method: post\n  operationId: getMarketOccupancy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/metrics/average-daily-rate\n  method: post\n  operationId: getMarketAverageDailyRate\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/metrics/revpar\n  method: post\n  operationId: getMarketRevPar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/metrics/revenue\n  method: post\n  operationId: getMarketRevenue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/metrics/booking-lead-time\n  method: post\n  operationId: getMarketBookingLeadTime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/metrics/length-of-stay\n  method: post\n  operationId: getMarketLengthOfStay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/metrics/min-nights\n  method: post\n  operationId: getMarketMinNights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/metrics/active-listings\n  method: post\n  operationId: getMarketActiveListingsCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/metrics/future/pacing\n  method: post\n  operationId: getMarketFuturePacing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculator/estimate\n  method: get\n  operationId: calculateEstimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /price-recommendation/base-price\n  method: post\n  operationId: recommendBasePrice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /price-recommendation/calendar-prices\n  method: post\n  operationId: recommendCalendarPrices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/airroi/agentic-access/airroi-agentic-access.yml
summary_line: 29 operations · 4 acting
tags:
- Company
- Data
- Analytics
- Real Estate
---
