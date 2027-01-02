---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: chrometrends-com-capabilities-api-openapi.yml
  format: yaml
  label: ChromeTrends Capabilities API
  slug: chrometrends-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-capabilities-api-openapi.yml
- filename: chrometrends-com-compare-api-openapi.yml
  format: yaml
  label: ChromeTrends Compare API
  slug: chrometrends-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-compare-api-openapi.yml
- filename: chrometrends-com-listing-api-openapi.yml
  format: yaml
  label: ChromeTrends Listing API
  slug: chrometrends-com-listing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-listing-api-openapi.yml
- filename: chrometrends-com-market-api-openapi.yml
  format: yaml
  label: ChromeTrends Market API
  slug: chrometrends-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-market-api-openapi.yml
- filename: chrometrends-com-plans-api-openapi.yml
  format: yaml
  label: ChromeTrends Plans API
  slug: chrometrends-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-plans-api-openapi.yml
- filename: chrometrends-com-report-api-openapi.yml
  format: yaml
  label: ChromeTrends Report API
  slug: chrometrends-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-report-api-openapi.yml
- filename: chrometrends-com-sample-api-openapi.yml
  format: yaml
  label: ChromeTrends Sample API
  slug: chrometrends-com-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-sample-api-openapi.yml
- filename: chrometrends-com-screen-api-openapi.yml
  format: yaml
  label: ChromeTrends Screen API
  slug: chrometrends-com-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-screen-api-openapi.yml
- filename: chrometrends-com-search-api-openapi.yml
  format: yaml
  label: ChromeTrends Search API
  slug: chrometrends-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-search-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ChromeTrends Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'ChromeTrends exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ChromeTrends
provider_slug: chrometrends-com
slug: chrometrends-com-agentic-access
source_filename: chrometrends-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: generated\nsource: openapi/chrometrends-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/search\n  method: get\n  operationId: searchListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listing/{id}\n  method: get\n  operationId: listingDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare\n  method: get\n  operationId: compareListings\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market\n  method: get\n  operationId: marketOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/report/{id}\n  method: get\n  operationId: listingReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/capabilities\n  method: get\n  operationId: getCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screen\n  method: get\n  operationId: screenOpportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/sample\n  method: get\n  operationId: getSample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/plans\n  method: get\n  operationId: getPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/chrometrends-com/agentic-access/chrometrends-com-agentic-access.yml
summary_line: 9 operations
tags:
- Extensions
- Trends
- API
---
