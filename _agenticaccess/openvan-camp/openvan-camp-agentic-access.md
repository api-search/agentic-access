---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 50
api_specs:
- filename: openvan-camp-currency-rates-api-openapi.yml
  format: yaml
  label: OpenVan.camp Currency Rates API
  slug: openvan-camp-currency-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-currency-rates-api-openapi.yml
- filename: openvan-camp-customs-api-openapi.yml
  format: yaml
  label: OpenVan.camp Customs API
  slug: openvan-camp-customs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-customs-api-openapi.yml
- filename: openvan-camp-electricity-api-openapi.yml
  format: yaml
  label: OpenVan.camp Electricity API
  slug: openvan-camp-electricity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-electricity-api-openapi.yml
- filename: openvan-camp-events-api-openapi.yml
  format: yaml
  label: OpenVan.camp Events API
  slug: openvan-camp-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-events-api-openapi.yml
- filename: openvan-camp-ferries-api-openapi.yml
  format: yaml
  label: OpenVan.camp Ferries API
  slug: openvan-camp-ferries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-ferries-api-openapi.yml
- filename: openvan-camp-fuel-prices-api-openapi.yml
  format: yaml
  label: OpenVan.camp Fuel Prices API
  slug: openvan-camp-fuel-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-fuel-prices-api-openapi.yml
- filename: openvan-camp-holidays-api-openapi.yml
  format: yaml
  label: OpenVan.camp Holidays API
  slug: openvan-camp-holidays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-holidays-api-openapi.yml
- filename: openvan-camp-license-plates-api-openapi.yml
  format: yaml
  label: OpenVan.camp License Plates API
  slug: openvan-camp-license-plates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-license-plates-api-openapi.yml
- filename: openvan-camp-roadbook-api-openapi.yml
  format: yaml
  label: OpenVan.camp Roadbook API
  slug: openvan-camp-roadbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-roadbook-api-openapi.yml
- filename: openvan-camp-stories-api-openapi.yml
  format: yaml
  label: OpenVan.camp Stories API
  slug: openvan-camp-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-stories-api-openapi.yml
- filename: openvan-camp-toll-roads-api-openapi.yml
  format: yaml
  label: OpenVan.camp Toll Roads API
  slug: openvan-camp-toll-roads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-toll-roads-api-openapi.yml
- filename: openvan-camp-travel-hazards-api-openapi.yml
  format: yaml
  label: OpenVan.camp Travel Hazards API
  slug: openvan-camp-travel-hazards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-travel-hazards-api-openapi.yml
- filename: openvan-camp-vanbasket-api-openapi.yml
  format: yaml
  label: OpenVan.camp Van Basket API
  slug: openvan-camp-vanbasket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-vanbasket-api-openapi.yml
- filename: openvan-camp-vansky-api-openapi.yml
  format: yaml
  label: OpenVan.camp Van Sky API
  slug: openvan-camp-vansky-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-vansky-api-openapi.yml
- filename: openvan-camp-visa-api-openapi.yml
  format: yaml
  label: OpenVan.camp Visa API
  slug: openvan-camp-visa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-visa-api-openapi.yml
consequence_counts:
  read: 50
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OpenVan.camp Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 51
overview: 'OpenVan.camp exposes 51 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 50 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpenVan.camp
provider_slug: openvan-camp
slug: openvan-camp-agentic-access
source_filename: openvan-camp-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/openvan-camp-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 51\n  by_action_class:\n    connected: 50\n    acting: 1\n  by_consequence:\n    read: 50\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/stories\n  method: get\n  operationId: listStories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/story/{slug}\n  method: get\n  operationId: getStory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events\n  method: get\n  operationId:\
  \ listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/event/{slug}\n  method: get\n  operationId: getEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/event/{slug}/articles\n  method: get\n  operationId: getEventArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/fuel/prices\n  method: get\n  operationId: getFuelPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/currency/rates\n  method: get\n  operationId: getCurrencyRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/vanbasket/countries\n  method: get\n  operationId: listVanBasketCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vanbasket/compare\n  method: get\n  operationId: compareVanBasketCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vanbasket/countries/{code}\n  method: get\n  operationId: getVanBasketCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vansky/weather\n  method: get\n  operationId: listVanSkyWeather\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vansky/weather/{code}\n\
  \  method: get\n  operationId: getVanSkyCountryWeather\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vansky/weather/{code}/cities\n  method: get\n  operationId: getVanSkyCityRanking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vansky/weather/{code}/{city}\n  method: get\n  operationId: getVanSkyCityWeather\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vansky/ranking\n  method: get\n  operationId: getVanSkyCountryRanking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vansky/methodology\n  method: get\n  operationId: getVanSkyMethodology\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vansky/climate\n  method: get\n  operationId: getVanSkyClimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vansky/climate/{code}/{city}\n  method: get\n  operationId: getVanSkyCityClimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/news/search\n  method: get\n  operationId: searchStories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/news/digest\n  method: get\n  operationId: getNewsDigest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/route-cost\n  method: post\n  operationId: calculateRouteCost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/roadbook/from-places\n  method: post\n  operationId: createRoadbookFromPlaces\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/roadbook/{code}/status\n  method: get\n  operationId: getRoadbookStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tolls/countries\n  method: get\n  operationId: getTollCountries\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tolls/countries/{code}\n  method: get\n  operationId: getTollCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tolls/route\n  method: get\n  operationId: getRouteTolls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/holidays/countries\n  method: get\n  operationId: getHolidayCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/holidays/countries/{code}\n  method: get\n  operationId: getHolidays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hazards/countries/{code}\n\
  \  method: get\n  operationId: getTravelHazards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hazards/fires\n  method: get\n  operationId: getActiveFires\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/electricity/countries\n  method: get\n  operationId: getElectricityCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/electricity/countries/{code}\n  method: get\n  operationId: getElectricityCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/customs/countries\n  method: get\n  operationId: getCustomsCatalog\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/customs/countries/{code}\n  method: get\n  operationId: getCustomsRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/visa/check\n  method: get\n  operationId: checkVisa\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/visa/route\n  method: get\n  operationId: checkVisaRoute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/visa/rank\n  method: get\n  operationId: getPassportRanking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/visa/history\n  method: get\n  operationId: getVisaHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/visa/passport/{code}\n  method: get\n  operationId: getPassportDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/visa/map/{code}\n  method: get\n  operationId: getVisaMap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/visa/vehicle/{place}\n  method: get\n  operationId: getVehicleImportRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/plates\n  method: get\n  operationId: listLicensePlateCountries\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/plates/{code}\n  method: get\n  operationId: getLicensePlateCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/plates/{code}/types\n  method: get\n  operationId: listLicensePlateTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/plates/{code}/validate\n  method: get\n  operationId: validateLicensePlate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/plates/{code}/random\n  method: get\n  operationId: randomLicensePlate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/plates/{code}/plate.svg\n  method: get\n  operationId: getLicensePlateSvg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/plates/{code}/plate.png\n  method: get\n  operationId: getLicensePlatePng\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ferries\n  method: get\n  operationId: getFerries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ferries/{id}\n  method: get\n  operationId: getFerry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ferries/{id}/schedule\n  method: get\n  operationId:\
  \ getFerrySchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/openvan-camp/agentic-access/openvan-camp-agentic-access.yml
summary_line: 51 operations · 1 acting
tags:
- Fuel
- Weather
- Event
- Tools
- Maps
- AI Chat
- Classifieds
- Travel Data
---
