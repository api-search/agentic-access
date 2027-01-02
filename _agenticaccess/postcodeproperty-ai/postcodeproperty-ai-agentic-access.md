---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: postcodeproperty-ai-area-api-openapi.yml
  format: yaml
  label: PostcodeProperty.ai Area API
  slug: postcodeproperty-ai-area-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postcodeproperty-ai/openapi/postcodeproperty-ai-area-api-openapi.yml
- filename: postcodeproperty-ai-comparables-api-openapi.yml
  format: yaml
  label: PostcodeProperty.ai Comparables API
  slug: postcodeproperty-ai-comparables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postcodeproperty-ai/openapi/postcodeproperty-ai-comparables-api-openapi.yml
- filename: postcodeproperty-ai-compare-api-openapi.yml
  format: yaml
  label: PostcodeProperty.ai Compare API
  slug: postcodeproperty-ai-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postcodeproperty-ai/openapi/postcodeproperty-ai-compare-api-openapi.yml
- filename: postcodeproperty-ai-coverage-api-openapi.yml
  format: yaml
  label: PostcodeProperty.ai Coverage API
  slug: postcodeproperty-ai-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postcodeproperty-ai/openapi/postcodeproperty-ai-coverage-api-openapi.yml
- filename: postcodeproperty-ai-data-freshness-api-openapi.yml
  format: yaml
  label: PostcodeProperty.ai Data Freshness API
  slug: postcodeproperty-ai-data-freshness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postcodeproperty-ai/openapi/postcodeproperty-ai-data-freshness-api-openapi.yml
- filename: postcodeproperty-ai-epc-api-openapi.yml
  format: yaml
  label: PostcodeProperty.ai Epc API
  slug: postcodeproperty-ai-epc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postcodeproperty-ai/openapi/postcodeproperty-ai-epc-api-openapi.yml
- filename: postcodeproperty-ai-investment-score-api-openapi.yml
  format: yaml
  label: PostcodeProperty.ai Investment Score API
  slug: postcodeproperty-ai-investment-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postcodeproperty-ai/openapi/postcodeproperty-ai-investment-score-api-openapi.yml
- filename: postcodeproperty-ai-metrics-api-openapi.yml
  format: yaml
  label: PostcodeProperty.ai Metrics API
  slug: postcodeproperty-ai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postcodeproperty-ai/openapi/postcodeproperty-ai-metrics-api-openapi.yml
- filename: postcodeproperty-ai-property-api-openapi.yml
  format: yaml
  label: PostcodeProperty.ai Property API
  slug: postcodeproperty-ai-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postcodeproperty-ai/openapi/postcodeproperty-ai-property-api-openapi.yml
- filename: postcodeproperty-ai-rankings-api-openapi.yml
  format: yaml
  label: PostcodeProperty.ai Rankings API
  slug: postcodeproperty-ai-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postcodeproperty-ai/openapi/postcodeproperty-ai-rankings-api-openapi.yml
- filename: postcodeproperty-ai-summary-api-openapi.yml
  format: yaml
  label: PostcodeProperty.ai Summary API
  slug: postcodeproperty-ai-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postcodeproperty-ai/openapi/postcodeproperty-ai-summary-api-openapi.yml
consequence_counts:
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PostcodeProperty.ai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'PostcodeProperty.ai exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PostcodeProperty.ai
provider_slug: postcodeproperty-ai
slug: postcodeproperty-ai-agentic-access
source_filename: postcodeproperty-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/postcodeproperty-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 9\n    acting: 2\n  by_consequence:\n    read: 9\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/area\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/investment-score\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/property\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/comparables\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/epc\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/coverage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/data-freshness\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/summary\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/metrics/{metric}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rankings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/postcodeproperty-ai/agentic-access/postcodeproperty-ai-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Company
- Property
- Real Estate
- Data Aggregation
- United Kingdom
---
