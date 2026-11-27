---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: coffeeaddict-nz-beans-json-api-openapi.yml
  format: yaml
  label: Coffee Addict Beans.json API
  slug: coffeeaddict-nz-beans-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coffeeaddict-nz/openapi/coffeeaddict-nz-beans-json-api-openapi.yml
- filename: coffeeaddict-nz-deals-json-api-openapi.yml
  format: yaml
  label: Coffee Addict Deals.json API
  slug: coffeeaddict-nz-deals-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coffeeaddict-nz/openapi/coffeeaddict-nz-deals-json-api-openapi.yml
- filename: coffeeaddict-nz-roasters-json-api-openapi.yml
  format: yaml
  label: Coffee Addict Roasters.json API
  slug: coffeeaddict-nz-roasters-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coffeeaddict-nz/openapi/coffeeaddict-nz-roasters-json-api-openapi.yml
- filename: coffeeaddict-nz-subscriptions-json-api-openapi.yml
  format: yaml
  label: Coffee Addict Subscriptions.json API
  slug: coffeeaddict-nz-subscriptions-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coffeeaddict-nz/openapi/coffeeaddict-nz-subscriptions-json-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Coffee Addict Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Coffee Addict exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Coffee Addict
provider_slug: coffeeaddict-nz
slug: coffeeaddict-nz-agentic-access
source_filename: coffeeaddict-nz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/coffeeaddict-nz-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/beans.json\n  method: get\n  operationId: listBeans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/deals.json\n  method: get\n  operationId: listDeals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/roasters.json\n  method: get\n  operationId: listRoasters\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/subscriptions.json\n  method: get\n  operationId: listSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/coffeeaddict-nz/agentic-access/coffeeaddict-nz-agentic-access.yml
summary_line: 4 operations
tags:
- Company
- Coffee
- Price Comparison
- New Zealand
- Open Data
- Retail
- MCP
---
