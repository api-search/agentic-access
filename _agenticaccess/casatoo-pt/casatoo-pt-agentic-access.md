---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 12
api_specs:
- filename: casatoo-pt-account-api-openapi.yml
  format: yaml
  label: Casatoo Account API
  slug: casatoo-pt-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casatoo-pt/openapi/casatoo-pt-account-api-openapi.yml
- filename: casatoo-pt-likes-api-openapi.yml
  format: yaml
  label: Casatoo Likes API
  slug: casatoo-pt-likes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casatoo-pt/openapi/casatoo-pt-likes-api-openapi.yml
- filename: casatoo-pt-listings-api-openapi.yml
  format: yaml
  label: Casatoo Listings API
  slug: casatoo-pt-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casatoo-pt/openapi/casatoo-pt-listings-api-openapi.yml
- filename: casatoo-pt-locations-api-openapi.yml
  format: yaml
  label: Casatoo Locations API
  slug: casatoo-pt-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casatoo-pt/openapi/casatoo-pt-locations-api-openapi.yml
- filename: casatoo-pt-saved-searches-api-openapi.yml
  format: yaml
  label: Casatoo Saved searches API
  slug: casatoo-pt-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casatoo-pt/openapi/casatoo-pt-saved-searches-api-openapi.yml
consequence_counts:
  read: 12
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Casatoo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'Casatoo exposes 19 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Casatoo
provider_slug: casatoo-pt
slug: casatoo-pt-agentic-access
source_filename: casatoo-pt-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-03'\nmethod: generated\nsource: openapi/casatoo-pt-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 12\n    acting: 7\n  by_consequence:\n    read: 12\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/auth/me\n  method: get\n  operationId: getAgentProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listing-likes/compare\n  method: post\n  operationId: compareAgentLikedListings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - likes:read\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/listing-likes/liked-listings\n  method: get\n  operationId: listAgentLikedListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - likes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listing-likes/likes\n  method: get\n  operationId: listAgentLikeIds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - likes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listing-likes/{listing_id}\n  method: delete\n  operationId: unlikeAgentListing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - likes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/listing-likes/{listing_id}\n  method: get\n  operationId: getAgentLike\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - likes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listing-likes/{listing_id}\n  method: put\n  operationId: likeAgentListing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - likes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/listing-likes/{listing_id}/toggle\n  method: post\n  operationId: toggleAgentLike\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - likes:write\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/listing/{listing_id}\n  method: get\n  operationId: getPublicListing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listing/{listing_id}/market-comparison\n  method: get\n  operationId: comparePublicListing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/location-options\n  method: get\n  operationId: searchLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/location-options/id/{location_id}\n  method: get\n  operationId: getLocationById\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/location-options/slug/{slug}\n  method: get\n  operationId: getLocationBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/public\n  method: post\n  operationId: searchPublicListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/saved\n  method: get\n  operationId: listAgentSavedSearches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - saved-searches:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/saved\n  method: post\n  operationId: createAgentSavedSearch\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - saved-searches:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/search/saved/{search_id}\n  method: delete\n  operationId: deleteAgentSavedSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - saved-searches:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/search/saved/{search_id}\n  method: get\n  operationId: getAgentSavedSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - saved-searches:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/saved/{search_id}\n\
  \  method: put\n  operationId: updateAgentSavedSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - saved-searches:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/casatoo-pt/agentic-access/casatoo-pt-agentic-access.yml
summary_line: 19 operations · 7 acting
tags:
- Company
- Real Estate
- Property Search
- Portugal
- Price-Tracking
- Mortgage
- MCP
- AI Agents
---
