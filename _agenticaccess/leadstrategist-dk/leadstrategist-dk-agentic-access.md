---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: leadstrategist-dk-account-api-openapi.yml
  format: yaml
  label: Lead Strategist Account API
  slug: leadstrategist-dk-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadstrategist-dk/openapi/leadstrategist-dk-account-api-openapi.yml
- filename: leadstrategist-dk-companies-api-openapi.yml
  format: yaml
  label: Lead Strategist Companies API
  slug: leadstrategist-dk-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadstrategist-dk/openapi/leadstrategist-dk-companies-api-openapi.yml
- filename: leadstrategist-dk-meta-api-openapi.yml
  format: yaml
  label: Lead Strategist Meta API
  slug: leadstrategist-dk-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadstrategist-dk/openapi/leadstrategist-dk-meta-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Lead Strategist Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Lead Strategist exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lead Strategist
provider_slug: leadstrategist-dk
slug: leadstrategist-dk-agentic-access
source_filename: leadstrategist-dk-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/leadstrategist-dk-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{cvr}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{cvr}/financials\n  method: get\n  operationId: getFinancials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies\n  method: get\n  operationId: searchCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/leadstrategist-dk/agentic-access/leadstrategist-dk-agentic-access.yml
summary_line: 6 operations
tags:
- Artificial Intelligence
- Data
- Finance
- Denmark
- CVR
---
