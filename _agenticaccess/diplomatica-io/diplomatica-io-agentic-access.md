---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 36
api_specs:
- filename: diplomatica-io-business-days-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Business days API
  slug: diplomatica-io-business-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-business-days-api-openapi.yml
- filename: diplomatica-io-changes-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Changes API
  slug: diplomatica-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-changes-api-openapi.yml
- filename: diplomatica-io-comparisons-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Comparisons API
  slug: diplomatica-io-comparisons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-comparisons-api-openapi.yml
- filename: diplomatica-io-countries-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Countries API
  slug: diplomatica-io-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-countries-api-openapi.yml
- filename: diplomatica-io-fields-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Fields API
  slug: diplomatica-io-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-fields-api-openapi.yml
- filename: diplomatica-io-finance-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Finance API
  slug: diplomatica-io-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-finance-api-openapi.yml
- filename: diplomatica-io-food-and-agriculture-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Food and agriculture API
  slug: diplomatica-io-food-and-agriculture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-food-and-agriculture-api-openapi.yml
- filename: diplomatica-io-reference-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Reference API
  slug: diplomatica-io-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-reference-api-openapi.yml
- filename: diplomatica-io-security-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Security API
  slug: diplomatica-io-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-security-api-openapi.yml
- filename: diplomatica-io-travel-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Travel API
  slug: diplomatica-io-travel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-travel-api-openapi.yml
consequence_counts:
  read: 36
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Diplomatica Factbook Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 37
overview: 'Diplomatica Factbook exposes 37 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 36 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Diplomatica Factbook
provider_slug: diplomatica-io
slug: diplomatica-io-agentic-access
source_filename: diplomatica-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/diplomatica-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 36\n    acting: 1\n  by_consequence:\n    read: 36\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/entities.json\n  method: get\n  operationId: listEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{id}.json\n  method: get\n  operationId: getEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fields.json\n  method:\
  \ get\n  operationId: listFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fields/{key}.json\n  method: get\n  operationId: getField\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fields/{key}/ranking.json\n  method: get\n  operationId: rankCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/freshness.json\n  method: get\n  operationId: getFreshness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changes.json\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/monitor.json\n  method: get\n  operationId: worldMonitor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources.json\n  method: get\n  operationId: listSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/risk.json\n  method: get\n  operationId: riskSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/currencies.json\n  method: get\n  operationId: listCurrencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/currencies/{code}.json\n  method: get\n  operationId: getCurrency\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/currencies/history.json\n  method: get\n  operationId: currencyHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crypto.json\n  method: get\n  operationId: listCryptoGuides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sanctions.json\n  method: get\n  operationId: sanctionsByCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/time.json\n  method: get\n  operationId: worldClock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/airports.json\n  method: get\n  operationId: airportsByCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/food.json\n  method: get\n  operationId: foodByCrop\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/food/{crop}.json\n  method: get\n  operationId: getFoodCrop\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/food/countries.json\n  method: get\n  operationId: foodByCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/airports/{id}.json\n  method: get\n  operationId: getAirports\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compare.json\n  method: get\n  operationId: listComparisons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compare/{pair}.json\n  method: get\n  operationId: getComparison\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calendars/status.json\n  method: get\n  operationId: calendarStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calendars/{id}.json\n  method: get\n  operationId: getCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/calendars/{id}/subdivisions.json\n  method: get\n  operationId: getRegionalCalendars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workdays/{id}/{op}\n  method: get\n  operationId: workdays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workdays/batch\n  method: post\n  operationId: workdaysBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/advisories.json\n  method: get\n  operationId: travelAdvisories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/advisories/{id}.json\n  method: get\n  operationId: getAdvisories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/advisories/changes.json\n  method: get\n  operationId: advisoryChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/advisories/history/{id}\n  method: get\n  operationId: advisoryHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cia-link\n  method: get\n  operationId: ciaLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cia-factbook-links.json\n  method: get\n  operationId:\
  \ ciaLinkTables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/advisories/alerts.json\n  method: get\n  operationId: advisoryAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/advisories/alerts/{id}.{format}\n  method: get\n  operationId: advisoryAlertFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/licenses.json\n  method: get\n  operationId: listLicenses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/diplomatica-io/agentic-access/diplomatica-io-agentic-access.yml
summary_line: 37 operations · 1 acting
tags:
- Company
- Country Data
- Open Data
- Reference Data
- Geography
- Demographics
- MCP
- JSON:API
- AI Agents
---
