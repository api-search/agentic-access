---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: ipogrid-com-articles-api-openapi.yml
  format: yaml
  label: IPOGrid Articles API
  slug: ipogrid-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipogrid-com/openapi/ipogrid-com-articles-api-openapi.yml
- filename: ipogrid-com-companies-api-openapi.yml
  format: yaml
  label: IPOGrid Companies API
  slug: ipogrid-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipogrid-com/openapi/ipogrid-com-companies-api-openapi.yml
- filename: ipogrid-com-filings-api-openapi.yml
  format: yaml
  label: IPOGrid Filings API
  slug: ipogrid-com-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipogrid-com/openapi/ipogrid-com-filings-api-openapi.yml
- filename: ipogrid-com-news-api-openapi.yml
  format: yaml
  label: IPOGrid News API
  slug: ipogrid-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipogrid-com/openapi/ipogrid-com-news-api-openapi.yml
- filename: ipogrid-com-outcomes-api-openapi.yml
  format: yaml
  label: IPOGrid Outcomes API
  slug: ipogrid-com-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipogrid-com/openapi/ipogrid-com-outcomes-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: IPOGrid Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'IPOGrid exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: IPOGrid
provider_slug: ipogrid-com
slug: ipogrid-com-agentic-access
source_filename: ipogrid-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/ipogrid-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/articles\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{identifier}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/news\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/outcomes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ipogrid-com/agentic-access/ipogrid-com-agentic-access.yml
summary_line: 6 operations
tags:
- Finance
- IPO
- Data
- Research
- Markets
---
