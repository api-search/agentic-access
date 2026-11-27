---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: mdataaccess-com-discovery-api-openapi.yml
  format: yaml
  label: MDataAccess Discovery API
  slug: mdataaccess-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdataaccess-com/openapi/mdataaccess-com-discovery-api-openapi.yml
- filename: mdataaccess-com-enrichment-api-openapi.yml
  format: yaml
  label: MDataAccess Enrichment API
  slug: mdataaccess-com-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdataaccess-com/openapi/mdataaccess-com-enrichment-api-openapi.yml
- filename: mdataaccess-com-intelligence-api-openapi.yml
  format: yaml
  label: MDataAccess Intelligence API
  slug: mdataaccess-com-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdataaccess-com/openapi/mdataaccess-com-intelligence-api-openapi.yml
- filename: mdataaccess-com-system-api-openapi.yml
  format: yaml
  label: MDataAccess System API
  slug: mdataaccess-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdataaccess-com/openapi/mdataaccess-com-system-api-openapi.yml
- filename: mdataaccess-com-web-api-openapi.yml
  format: yaml
  label: MDataAccess Web API
  slug: mdataaccess-com-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdataaccess-com/openapi/mdataaccess-com-web-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MDataAccess Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'MDataAccess exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MDataAccess
provider_slug: mdataaccess-com
slug: mdataaccess-com-agentic-access
source_filename: mdataaccess-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing\n  method: get\n  operationId: pricing_pricing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /services\n  method: get\n  operationId: services_services_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /read\n  method: get\n  operationId: read_read_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/search\n  method: get\n  operationId: companies_search_companies_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /decision-makers\n  method: get\n  operationId: decision_makers_decision_makers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lead\n  method: get\n  operationId: lead_lead_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /people/search\n  method: get\n  operationId: people_search_people_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /person\n  method: get\n  operationId: person_person_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company\n  method: get\n  operationId: company_company_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mdataaccess-com/agentic-access/mdataaccess-com-agentic-access.yml
summary_line: 10 operations
tags:
- Artificial Intelligence
- Data
- Business Intelligence
- Machine-native API
- Pay-per-request
---
