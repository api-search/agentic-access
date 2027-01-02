---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: peanutbutterjelly-io-check-site-api-openapi.yml
  format: yaml
  label: PeanutButterJelly Check Site API
  slug: peanutbutterjelly-io-check-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peanutbutterjelly-io/openapi/peanutbutterjelly-io-check-site-api-openapi.yml
- filename: peanutbutterjelly-io-compare-api-openapi.yml
  format: yaml
  label: PeanutButterJelly Compare API
  slug: peanutbutterjelly-io-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peanutbutterjelly-io/openapi/peanutbutterjelly-io-compare-api-openapi.yml
- filename: peanutbutterjelly-io-deal-api-openapi.yml
  format: yaml
  label: PeanutButterJelly Deal API
  slug: peanutbutterjelly-io-deal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peanutbutterjelly-io/openapi/peanutbutterjelly-io-deal-api-openapi.yml
- filename: peanutbutterjelly-io-guide-api-openapi.yml
  format: yaml
  label: PeanutButterJelly Guide API
  slug: peanutbutterjelly-io-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peanutbutterjelly-io/openapi/peanutbutterjelly-io-guide-api-openapi.yml
- filename: peanutbutterjelly-io-search-api-openapi.yml
  format: yaml
  label: PeanutButterJelly Search API
  slug: peanutbutterjelly-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peanutbutterjelly-io/openapi/peanutbutterjelly-io-search-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PeanutButterJelly Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'PeanutButterJelly exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PeanutButterJelly
provider_slug: peanutbutterjelly-io
slug: peanutbutterjelly-io-agentic-access
source_filename: peanutbutterjelly-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/peanutbutterjelly-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /search\n  method: get\n  operationId: search_deals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deal/{id}\n  method: get\n  operationId: get_deal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guide/{topic}\n  method: get\n  operationId: get_buying_guide\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check-site\n  method: get\n  operationId: check_wallet_site\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare\n  method: get\n  operationId: compare_deals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/peanutbutterjelly-io/agentic-access/peanutbutterjelly-io-agentic-access.yml
summary_line: 5 operations
tags:
- Education
- Finance
- Blockchain
- Marketplace
- Non-Profit
---
