---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 10
api_specs:
- filename: nomadstays-com-amenities-api-openapi.yml
  format: yaml
  label: Nomad Stays Amenities API
  slug: nomadstays-com-amenities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomadstays-com/openapi/nomadstays-com-amenities-api-openapi.yml
- filename: nomadstays-com-availability-api-openapi.yml
  format: yaml
  label: Nomad Stays Availability API
  slug: nomadstays-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomadstays-com/openapi/nomadstays-com-availability-api-openapi.yml
- filename: nomadstays-com-health-api-openapi.yml
  format: yaml
  label: Nomad Stays Health API
  slug: nomadstays-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomadstays-com/openapi/nomadstays-com-health-api-openapi.yml
- filename: nomadstays-com-lifestyles-api-openapi.yml
  format: yaml
  label: Nomad Stays Lifestyles API
  slug: nomadstays-com-lifestyles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomadstays-com/openapi/nomadstays-com-lifestyles-api-openapi.yml
- filename: nomadstays-com-mcp-api-openapi.yml
  format: yaml
  label: Nomad Stays MCP API
  slug: nomadstays-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomadstays-com/openapi/nomadstays-com-mcp-api-openapi.yml
- filename: nomadstays-com-stays-api-openapi.yml
  format: yaml
  label: Nomad Stays Stays API
  slug: nomadstays-com-stays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomadstays-com/openapi/nomadstays-com-stays-api-openapi.yml
consequence_counts:
  read: 10
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nomad Stays Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Nomad Stays exposes 12 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nomad Stays
provider_slug: nomadstays-com
slug: nomadstays-com-agentic-access
source_filename: nomadstays-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nomadstays-com-mcp-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 10\n    acting: 2\n  by_consequence:\n    read: 10\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: callMCPEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/stays/country/{countrycode}\n  method: get\n  operationId: getStaysByCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stays/continent/{continent}\n  method: get\n  operationId: getStaysByContinent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stays/location\n  method: get\n  operationId: getStaysByLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stays/lifestyle/{lifestyle}\n  method: get\n  operationId: getStaysByLifestyle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/stays/budget\n  method: get\n  operationId: searchStaysByBudget\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stays/{stayid}\n  method: get\n  operationId: getStayByID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/availability/check\n  method: post\n  operationId: checkStayAvailability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/availability/nearest\n  method: post\n  operationId: findNearestAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lifestyles\n  method: get\n  operationId: getAllLifestyles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/amenities\n  method: get\n  operationId: getAllAmenities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nomadstays-com/agentic-access/nomadstays-com-agentic-access.yml
summary_line: 12 operations · 2 acting
tags:
- Digital Nomad Accommodation
- Co-Living
- Workcation
- Travel Booking Platform
- Wi‑Fi Verified
---
