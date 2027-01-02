---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 10
api_specs:
- filename: placesdataapi-com-b2b-contact-enrichment-api-openapi.yml
  format: yaml
  label: PlacesData API B2B Contact Enrichment API
  slug: placesdataapi-com-b2b-contact-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placesdataapi-com/openapi/placesdataapi-com-b2b-contact-enrichment-api-openapi.yml
- filename: placesdataapi-com-business-details-media-api-openapi.yml
  format: yaml
  label: PlacesData API Business Details & Media API
  slug: placesdataapi-com-business-details-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placesdataapi-com/openapi/placesdataapi-com-business-details-media-api-openapi.yml
- filename: placesdataapi-com-geocoding-autocomplete-api-openapi.yml
  format: yaml
  label: PlacesData API Geocoding & Autocomplete API
  slug: placesdataapi-com-geocoding-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placesdataapi-com/openapi/placesdataapi-com-geocoding-autocomplete-api-openapi.yml
- filename: placesdataapi-com-place-search-discovery-api-openapi.yml
  format: yaml
  label: PlacesData API Place Search & Discovery API
  slug: placesdataapi-com-place-search-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placesdataapi-com/openapi/placesdataapi-com-place-search-discovery-api-openapi.yml
- filename: placesdataapi-com-places-api-openapi.yml
  format: yaml
  label: PlacesData API Places API
  slug: placesdataapi-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placesdataapi-com/openapi/placesdataapi-com-places-api-openapi.yml
consequence_counts:
  read: 10
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PlacesData API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'PlacesData API exposes 11 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PlacesData API
provider_slug: placesdataapi-com
slug: placesdataapi-com-agentic-access
source_filename: placesdataapi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/placesdataapi-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 10\n    acting: 1\n  by_consequence:\n    read: 10\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/places/search\n  method: get\n  operationId: v1_places_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/places/nearby\n  method: get\n  operationId: v1_places_nearby\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/places/details\n\
  \  method: get\n  operationId: v1_places_details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/places/reviews\n  method: get\n  operationId: v1_places_reviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/places/photos\n  method: get\n  operationId: v1_places_photos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leads/enrich\n  method: get\n  operationId: v1_leads_enrich\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enrich/whatsapp\n  method: get\n  operationId: v1_enrich_whatsapp\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enrich/whatsapp\n  method: post\n  operationId: v1_enrich_whatsapp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/places/autocomplete\n  method: get\n  operationId: v1_places_autocomplete\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geocode/reverse\n  method: get\n  operationId: v1_geocode_reverse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/places/overture/search\n  method: get\n  operationId: searchOverturePlaces\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/placesdataapi-com/agentic-access/placesdataapi-com-agentic-access.yml
summary_line: 11 operations · 1 acting
tags:
- Company
- Geocoding
- Local Business Data
- Maps
- Places
- Reviews
- Lead Generation
- Data Enrichment
- MCP
- x402
---
