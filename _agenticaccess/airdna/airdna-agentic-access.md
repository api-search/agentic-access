---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 32
api_specs:
- filename: airdna-market-data-api-openapi.yml
  format: yaml
  label: AirDNA Market Data API
  slug: airdna-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdna/openapi/airdna-market-data-api-openapi.yml
- filename: airdna-smart-rates-api-openapi.yml
  format: yaml
  label: AirDNA Smart Rates API
  slug: airdna-smart-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdna/openapi/airdna-smart-rates-api-openapi.yml
- filename: airdna-listing-data-api-openapi.yml
  format: yaml
  label: AirDNA Listing Data API
  slug: airdna-listing-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdna/openapi/airdna-listing-data-api-openapi.yml
- filename: airdna-rentalizer-data-api-openapi.yml
  format: yaml
  label: AirDNA Rentalizer Data API
  slug: airdna-rentalizer-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdna/openapi/airdna-rentalizer-data-api-openapi.yml
- filename: airdna-rentalizer-summary-data-api-openapi.yml
  format: yaml
  label: AirDNA Rentalizer Summary Data API
  slug: airdna-rentalizer-summary-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdna/openapi/airdna-rentalizer-summary-data-api-openapi.yml
- filename: airdna-submarket-data-api-openapi.yml
  format: yaml
  label: AirDNA Submarket Data API
  slug: airdna-submarket-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdna/openapi/airdna-submarket-data-api-openapi.yml
consequence_counts:
  read: 32
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AirDNA Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 38
overview: 'AirDNA exposes 38 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AirDNA
provider_slug: airdna
slug: airdna-agentic-access
source_filename: airdna-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/airdna-listing-data-api-openapi.yml, openapi/airdna-market-data-api-openapi.yml,\n  openapi/airdna-rentalizer-data-api-openapi.yml, openapi/airdna-rentalizer-summary-data-api-openapi.yml,\n  openapi/airdna-smart-rates-api-openapi.yml, openapi/airdna-submarket-data-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    acting: 6\n    connected: 32\n  by_consequence:\n    write: 6\n    read: 32\n  human_in_the_loop_required: 0\noperations:\n- path: /market/search\n  method: post\n  operationId: marketSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /country/{countryCode}/listings\n  method: post\n  operationId: fetchListingsByCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/{marketId}/listings\n  method: post\n  operationId: fetchListingsByMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /submarket/{submarketId}/listings\n  method: post\n  operationId: fetchListingsBySubmarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listing/comps/area\n  method: post\n  operationId: fetchListingsByArea\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listing/{listingId}\n  method: get\n  operationId: fetchListingDetailsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listing/bulk/fetch\n  method: post\n  operationId: fetchBulkListingDetailsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listing/{listingId}/metrics\n  method: post\n  operationId: fetchListingMetricsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listing/{listingId}/comps\n  method: post\n  operationId: fetchCompsForListingById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /listing/{listingId}/future/pricing\n  method: post\n  operationId: fetchFuturePricingForListingById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/search\n  method: post\n  operationId: marketSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /market/{marketId}\n  method: get\n  operationId: fetchMarketDetailsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /country/{countryCode}/markets\n  method: post\n  operationId: fetchMarketsByCountry\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/{marketId}/metrics/occupancy\n  method: post\n  operationId: fetchMarketOccupancyMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/{marketId}/metrics/avg_revenue\n  method: post\n  operationId: fetchMarketAvgRevenueMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/{marketId}/metrics/adr\n  method: post\n  operationId: fetchMarketAvgDailyRateMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/{marketId}/metrics/revpar\n  method: post\n  operationId: fetchMarketRevparMetrics\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/{marketId}/metrics/booking_lead_time\n  method: post\n  operationId: fetchMarketBookingLeadTimeMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/{marketId}/metrics/avg_length_of_stay\n  method: post\n  operationId: fetchMarketAvgLengthOfStayMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/{marketId}/metrics/active_listings_count\n  method: post\n  operationId: fetchMarketActiveListingsCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/{marketId}/future_pricing\n  method: post\n  operationId: fetchMarketFuturePricing\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rentalizer/estimate\n  method: post\n  operationId: rentalizerEstimate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rentalizer/bulk_summary\n  method: post\n  operationId: rentalizerBulkSummary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rentalizer/summary/individual\n  method: post\n  operationId: rentalizerIndividualSummary\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listing/{listingId}/smart_rates/pricing_strategies\n  method: get\n  operationId: fetchPricingStrategyBaseRatesForListingById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listing/{listingId}/smart_rates\n  method: post\n  operationId: fetchSmartRatesForListingById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/search\n  method: post\n  operationId: marketSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /submarket/{submarketId}\n  method: get\n  operationId: fetchSubmarketDetailsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /country/{countryCode}/submarkets\n  method: post\n  operationId: fetchSubmarketsByCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/{marketId}/submarkets\n  method: post\n  operationId: fetchSubmarketsByMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /submarket/{submarketId}/metrics/occupancy\n  method: post\n  operationId: fetchSubmarketOccupancyMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /submarket/{submarketId}/metrics/avg_revenue\n  method: post\n  operationId: fetchSubmarketAvgRevenueMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /submarket/{submarketId}/metrics/adr\n  method: post\n  operationId: fetchSubmarketAvgDailyRateMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /submarket/{submarketId}/metrics/revpar\n  method: post\n  operationId: fetchSubmarketRevparMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /submarket/{submarketId}/metrics/booking_lead_time\n  method: post\n  operationId: fetchSubmarketBookingLeadTimeMetrics\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /submarket/{submarketId}/metrics/avg_length_of_stay\n  method: post\n  operationId: fetchSubmarketAvgLengthOfStayMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /submarket/{submarketId}/metrics/active_listings_count\n  method: post\n  operationId: fetchSubmarketActiveListingsCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /submarket/{submarketId}/future_pricing\n  method: post\n  operationId: fetchSubmarketFuturePricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/airdna/agentic-access/airdna-agentic-access.yml
summary_line: 38 operations · 6 acting
tags:
- Short-Term Rental
- Vacation Rentals
- Market Data
- Real Estate
- Analytics
---
