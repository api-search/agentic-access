---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: presentofai-com-companies-api-openapi.yml
  format: yaml
  label: Present of AI Companies API
  slug: presentofai-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presentofai-com/openapi/presentofai-com-companies-api-openapi.yml
- filename: presentofai-com-countries-api-openapi.yml
  format: yaml
  label: Present of AI Countries API
  slug: presentofai-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presentofai-com/openapi/presentofai-com-countries-api-openapi.yml
- filename: presentofai-com-jobs-api-openapi.yml
  format: yaml
  label: Present of AI Jobs API
  slug: presentofai-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presentofai-com/openapi/presentofai-com-jobs-api-openapi.yml
- filename: presentofai-com-news-api-openapi.yml
  format: yaml
  label: Present of AI News API
  slug: presentofai-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presentofai-com/openapi/presentofai-com-news-api-openapi.yml
- filename: presentofai-com-sectors-api-openapi.yml
  format: yaml
  label: Present of AI Sectors API
  slug: presentofai-com-sectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presentofai-com/openapi/presentofai-com-sectors-api-openapi.yml
- filename: presentofai-com-trending-api-openapi.yml
  format: yaml
  label: Present of AI Trending API
  slug: presentofai-com-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presentofai-com/openapi/presentofai-com-trending-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Present of AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Present of AI exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Present of AI
provider_slug: presentofai-com
slug: presentofai-com-agentic-access
source_filename: presentofai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/presentofai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /companies\n  method: get\n  operationId: searchCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{slug}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sectors\n  method: get\n  operationId: listSectors\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /countries\n  method: get\n  operationId: listCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs\n  method: get\n  operationId: findJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news\n  method: get\n  operationId: latestNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trending\n  method: get\n  operationId: trending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/presentofai-com/agentic-access/presentofai-com-agentic-access.yml
summary_line: 7 operations
tags:
- Artificial Intelligence
- News
- Editorial
- Open Data
- Australia
---
