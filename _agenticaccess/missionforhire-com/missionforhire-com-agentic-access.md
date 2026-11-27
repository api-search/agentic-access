---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: missionforhire-com-cities-api-openapi.yml
  format: yaml
  label: Mission for HIRE Cities API
  slug: missionforhire-com-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missionforhire-com/openapi/missionforhire-com-cities-api-openapi.yml
- filename: missionforhire-com-city-api-openapi.yml
  format: yaml
  label: Mission for HIRE City API
  slug: missionforhire-com-city-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missionforhire-com/openapi/missionforhire-com-city-api-openapi.yml
- filename: missionforhire-com-estimate-api-openapi.yml
  format: yaml
  label: Mission for HIRE Estimate API
  slug: missionforhire-com-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missionforhire-com/openapi/missionforhire-com-estimate-api-openapi.yml
- filename: missionforhire-com-health-api-openapi.yml
  format: yaml
  label: Mission for HIRE Health API
  slug: missionforhire-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missionforhire-com/openapi/missionforhire-com-health-api-openapi.yml
- filename: missionforhire-com-missions-api-openapi.yml
  format: yaml
  label: Mission for HIRE Missions API
  slug: missionforhire-com-missions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missionforhire-com/openapi/missionforhire-com-missions-api-openapi.yml
- filename: missionforhire-com-oembed-api-openapi.yml
  format: yaml
  label: Mission for HIRE Oembed API
  slug: missionforhire-com-oembed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missionforhire-com/openapi/missionforhire-com-oembed-api-openapi.yml
- filename: missionforhire-com-pricing-api-openapi.yml
  format: yaml
  label: Mission for HIRE Pricing API
  slug: missionforhire-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missionforhire-com/openapi/missionforhire-com-pricing-api-openapi.yml
- filename: missionforhire-com-quote-api-openapi.yml
  format: yaml
  label: Mission for HIRE Quote API
  slug: missionforhire-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missionforhire-com/openapi/missionforhire-com-quote-api-openapi.yml
- filename: missionforhire-com-search-api-openapi.yml
  format: yaml
  label: Mission for HIRE Search API
  slug: missionforhire-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missionforhire-com/openapi/missionforhire-com-search-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mission for HIRE Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Mission for HIRE exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mission for HIRE
provider_slug: missionforhire-com
slug: missionforhire-com-agentic-access
source_filename: missionforhire-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/missionforhire-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/quote\n  method: get\n  operationId: getQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/missions\n  method: get\n  operationId: listMissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cities\n  method: get\n  operationId: listCities\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/city\n  method: get\n  operationId: getCity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/estimate\n  method: get\n  operationId: estimateMission\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search\n  method: get\n\
  \  operationId: searchMissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/oembed\n  method: get\n  operationId: oembed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/missionforhire-com/agentic-access/missionforhire-com-agentic-access.yml
summary_line: 9 operations
tags:
- Marketplace
- Travel
- Gig Economy
- Photography
- Adventure
---
