---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: modelmeter-xyz-check-api-openapi.yml
  format: yaml
  label: Modelmeter Check API
  slug: modelmeter-xyz-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-check-api-openapi.yml
- filename: modelmeter-xyz-deprecations-api-openapi.yml
  format: yaml
  label: Modelmeter Deprecations API
  slug: modelmeter-xyz-deprecations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-deprecations-api-openapi.yml
- filename: modelmeter-xyz-estimate-api-openapi.yml
  format: yaml
  label: Modelmeter Estimate API
  slug: modelmeter-xyz-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-estimate-api-openapi.yml
- filename: modelmeter-xyz-events-api-openapi.yml
  format: yaml
  label: Modelmeter Events API
  slug: modelmeter-xyz-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-events-api-openapi.yml
- filename: modelmeter-xyz-events-json-api-openapi.yml
  format: yaml
  label: Modelmeter Events.json API
  slug: modelmeter-xyz-events-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-events-json-api-openapi.yml
- filename: modelmeter-xyz-feed-json-api-openapi.yml
  format: yaml
  label: Modelmeter Feed.json API
  slug: modelmeter-xyz-feed-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-feed-json-api-openapi.yml
- filename: modelmeter-xyz-model-api-openapi.yml
  format: yaml
  label: Modelmeter Model API
  slug: modelmeter-xyz-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-model-api-openapi.yml
- filename: modelmeter-xyz-models-api-openapi.yml
  format: yaml
  label: Modelmeter Models API
  slug: modelmeter-xyz-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-models-api-openapi.yml
- filename: modelmeter-xyz-pricing-json-api-openapi.yml
  format: yaml
  label: Modelmeter Pricing.json API
  slug: modelmeter-xyz-pricing-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-pricing-json-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Modelmeter Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Modelmeter exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Modelmeter
provider_slug: modelmeter-xyz
slug: modelmeter-xyz-agentic-access
source_filename: modelmeter-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/modelmeter-xyz-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /estimate\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /model\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /check\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deprecations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing.json\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/modelmeter-xyz/agentic-access/modelmeter-xyz-agentic-access.yml
summary_line: 9 operations
tags:
- Artificial Intelligence
- Changelog
- Pricing
- Datasets
- OpenAPI
- Modelmeter
---
