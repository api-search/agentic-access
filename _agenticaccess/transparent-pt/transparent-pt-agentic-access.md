---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 7
api_specs:
- filename: transparent-pt-import-api-openapi.yml
  format: yaml
  label: TransparentCars Import API
  slug: transparent-pt-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transparent-pt/openapi/transparent-pt-import-api-openapi.yml
- filename: transparent-pt-inventory-api-openapi.yml
  format: yaml
  label: TransparentCars Inventory API
  slug: transparent-pt-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transparent-pt/openapi/transparent-pt-inventory-api-openapi.yml
- filename: transparent-pt-leads-api-openapi.yml
  format: yaml
  label: TransparentCars Leads API
  slug: transparent-pt-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transparent-pt/openapi/transparent-pt-leads-api-openapi.yml
- filename: transparent-pt-running-costs-api-openapi.yml
  format: yaml
  label: TransparentCars Running costs API
  slug: transparent-pt-running-costs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transparent-pt/openapi/transparent-pt-running-costs-api-openapi.yml
- filename: transparent-pt-valuation-api-openapi.yml
  format: yaml
  label: TransparentCars Valuation API
  slug: transparent-pt-valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transparent-pt/openapi/transparent-pt-valuation-api-openapi.yml
consequence_counts:
  read: 7
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TransparentCars Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'TransparentCars exposes 8 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TransparentCars
provider_slug: transparent-pt
slug: transparent-pt-agentic-access
source_filename: transparent-pt-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/transparent-pt-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 7\n    acting: 1\n  by_consequence:\n    read: 7\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /cars\n  method: get\n  operationId: listCars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cars/{slug}\n  method: get\n  operationId: getCar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /valuation\n  method: get\n  operationId: valuation\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /car_refs\n  method: get\n  operationId: carRefs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /isv\n  method: get\n  operationId: roadTax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /import-cost\n  method: get\n  operationId: importCost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /legalization-cost\n  method: get\n  operationId: legalizationCost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lead\n  method:\
  \ post\n  operationId: submitLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/transparent-pt/agentic-access/transparent-pt-agentic-access.yml
summary_line: 8 operations · 1 acting
tags:
- Company
---
