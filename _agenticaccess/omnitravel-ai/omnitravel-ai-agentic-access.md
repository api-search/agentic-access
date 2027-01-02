---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: omnitravel-ai-categories-api-openapi.yml
  format: yaml
  label: OmniTravel Categories API
  slug: omnitravel-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnitravel-ai/openapi/omnitravel-ai-categories-api-openapi.yml
- filename: omnitravel-ai-listings-api-openapi.yml
  format: yaml
  label: OmniTravel Listings API
  slug: omnitravel-ai-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnitravel-ai/openapi/omnitravel-ai-listings-api-openapi.yml
- filename: omnitravel-ai-omnitravel-travelmcp-directory-api-api-openapi.yml
  format: yaml
  label: OmniTravel OmniTravel TravelMCP Directory API
  slug: omnitravel-ai-omnitravel-travelmcp-directory-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnitravel-ai/openapi/omnitravel-ai-omnitravel-travelmcp-directory-api-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OmniTravel Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'OmniTravel exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OmniTravel
provider_slug: omnitravel-ai
slug: omnitravel-ai-agentic-access
source_filename: omnitravel-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/omnitravel-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings\n  method: get\n  operationId: searchListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/{slug}\n  method: get\n  operationId: getListing\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/omnitravel-ai/agentic-access/omnitravel-ai-agentic-access.yml
summary_line: 4 operations
tags:
- Company
- Travel
- Artificial Intelligence
- MCP
- Marketplace
- Travel Tech
---
