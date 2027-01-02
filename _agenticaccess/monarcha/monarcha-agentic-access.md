---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 2
api_specs:
- filename: monarcha-country-border-api-openapi.yml
  format: yaml
  label: Monarcha Country Border API
  slug: monarcha-country-border-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-country-border-api-openapi.yml
- filename: monarcha-geocode-api-openapi.yml
  format: yaml
  label: Monarcha Geocode API
  slug: monarcha-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-geocode-api-openapi.yml
- filename: monarcha-health-api-openapi.yml
  format: yaml
  label: Monarcha Health API
  slug: monarcha-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-health-api-openapi.yml
- filename: monarcha-monarcha-gis-api-api-openapi.yml
  format: yaml
  label: Monarcha Monarcha GIS API
  slug: monarcha-monarcha-gis-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-monarcha-gis-api-api-openapi.yml
- filename: monarcha-nl-geocode-advanced-api-openapi.yml
  format: yaml
  label: Monarcha Nl Geocode Advanced API
  slug: monarcha-nl-geocode-advanced-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-nl-geocode-advanced-api-openapi.yml
- filename: monarcha-ocean-border-api-openapi.yml
  format: yaml
  label: Monarcha Ocean Border API
  slug: monarcha-ocean-border-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-ocean-border-api-openapi.yml
- filename: monarcha-osm-api-openapi.yml
  format: yaml
  label: Monarcha Osm API
  slug: monarcha-osm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-osm-api-openapi.yml
- filename: monarcha-water-feature-api-openapi.yml
  format: yaml
  label: Monarcha Water Feature API
  slug: monarcha-water-feature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-water-feature-api-openapi.yml
consequence_counts:
  read: 2
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Monarcha Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Monarcha exposes 8 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Monarcha
provider_slug: monarcha
slug: monarcha-agentic-access
source_filename: monarcha-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: generated\nsource: openapi/monarcha-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 2\n    acting: 6\n  by_consequence:\n    read: 2\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/geocode\n  method: post\n  operationId: geocode_endpoint_api_geocode_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/osm\n  method: post\n  operationId: osm_query_endpoint_api_osm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/nl-geocode-advanced\n  method: post\n  operationId: advanced_nl_geocode_endpoint_api_nl_geocode_advanced_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/country-border\n  method: post\n  operationId: country_border_endpoint_api_country_border_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ocean-border\n  method: post\n  operationId: ocean_border_endpoint_api_ocean_border_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/water-feature\n  method: post\n  operationId: water_feature_endpoint_api_water_feature_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/monarcha/agentic-access/monarcha-agentic-access.yml
summary_line: 8 operations · 6 acting
tags:
- Company
- Artificial Intelligence
- Predictive Analytics
- Enterprise Data
- Machine Learning
---
