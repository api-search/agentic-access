---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: pindataapi-com-airbnb-boutique-stays-markets-api-openapi.yml
  format: yaml
  label: PinData API Airbnb Boutique Stays & Markets API
  slug: pindataapi-com-airbnb-boutique-stays-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-airbnb-boutique-stays-markets-api-openapi.yml
- filename: pindataapi-com-creator-boards-profiles-api-openapi.yml
  format: yaml
  label: PinData API Creator Boards & Profiles API
  slug: pindataapi-com-creator-boards-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-creator-boards-profiles-api-openapi.yml
- filename: pindataapi-com-pinterest-visual-pins-palette-api-openapi.yml
  format: yaml
  label: PinData API Pinterest Visual Pins & Palette API
  slug: pindataapi-com-pinterest-visual-pins-palette-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-pinterest-visual-pins-palette-api-openapi.yml
- filename: pindataapi-com-system-telemetry-api-openapi.yml
  format: yaml
  label: PinData API System & Telemetry API
  slug: pindataapi-com-system-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-system-telemetry-api-openapi.yml
- filename: pindataapi-com-visual-discovery-api-openapi.yml
  format: yaml
  label: PinData API Visual Discovery API
  slug: pindataapi-com-visual-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-visual-discovery-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PinData API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'PinData API exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PinData API
provider_slug: pindataapi-com
slug: pindataapi-com-agentic-access
source_filename: pindataapi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/pindataapi-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/pins/search\n  method: get\n  operationId: searchPins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pins/details\n  method: get\n  operationId: getPinDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/boards/search\n  method: get\n  operationId: searchBoards\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/profile\n  method: get\n  operationId: getUserProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stays/search\n  method: get\n  operationId: searchBoutiqueStays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stays/market\n  method: get\n  operationId: getStaysMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stays/destinations\n  method: get\n  operationId: searchStayDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: getGatewayHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/feed\n  method: get\n  operationId: v1_users_feed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/topics/pins\n  method: get\n  operationId: v1_topics_pins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pindataapi-com/agentic-access/pindataapi-com-agentic-access.yml
summary_line: 10 operations
tags:
- Company
- Pinterest
- Visual Search
- Color Palettes
- Short-Term Rental
- Travel Data
- MCP
- x402
- Web Data
---
