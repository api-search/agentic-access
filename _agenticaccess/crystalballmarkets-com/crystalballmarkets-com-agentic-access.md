---
acting_count: 0
action_class_counts:
  connected: 2
api_specs:
- filename: crystalballmarkets-com-rates-api-openapi.yml
  format: yaml
  label: Crystal Ball Markets Rates API
  slug: crystalballmarkets-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crystalballmarkets-com/openapi/crystalballmarkets-com-rates-api-openapi.yml
consequence_counts:
  read: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Crystal Ball Markets Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 2
overview: 'Crystal Ball Markets exposes 2 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Crystal Ball Markets
provider_slug: crystalballmarkets-com
slug: crystalballmarkets-com-agentic-access
source_filename: crystalballmarkets-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/crystalballmarkets-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 2\n  by_action_class:\n    connected: 2\n  by_consequence:\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /quotes.json\n  method: get\n  operationId: getQuotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rates.json\n  method: get\n  operationId: getRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/crystalballmarkets-com/agentic-access/crystalballmarkets-com-agentic-access.yml
summary_line: 2 operations
tags:
- Foreign Exchange
- CFDs
- Online broker
- Leveraged Trading
- Digital options
- Cryptocurrency
- Commodity Trading
---
