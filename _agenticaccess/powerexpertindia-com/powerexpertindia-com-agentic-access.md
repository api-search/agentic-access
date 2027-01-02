---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 10
api_specs:
- filename: powerexpertindia-com-calculation-api-openapi.yml
  format: yaml
  label: Power Expert India Calculation API
  slug: powerexpertindia-com-calculation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerexpertindia-com/openapi/powerexpertindia-com-calculation-api-openapi.yml
- filename: powerexpertindia-com-catalogue-api-openapi.yml
  format: yaml
  label: Power Expert India Catalogue API
  slug: powerexpertindia-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerexpertindia-com/openapi/powerexpertindia-com-catalogue-api-openapi.yml
- filename: powerexpertindia-com-evidence-api-openapi.yml
  format: yaml
  label: Power Expert India Evidence API
  slug: powerexpertindia-com-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerexpertindia-com/openapi/powerexpertindia-com-evidence-api-openapi.yml
- filename: powerexpertindia-com-service-api-openapi.yml
  format: yaml
  label: Power Expert India Service API
  slug: powerexpertindia-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerexpertindia-com/openapi/powerexpertindia-com-service-api-openapi.yml
- filename: powerexpertindia-com-solar-savings-api-openapi.yml
  format: yaml
  label: Power Expert India Solar Savings API
  slug: powerexpertindia-com-solar-savings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerexpertindia-com/openapi/powerexpertindia-com-solar-savings-api-openapi.yml
consequence_counts:
  read: 10
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Power Expert India Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Power Expert India exposes 11 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Power Expert India
provider_slug: powerexpertindia-com
slug: powerexpertindia-com-agentic-access
source_filename: powerexpertindia-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/powerexpertindia-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 10\n    acting: 1\n  by_consequence:\n    read: 10\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capabilities\n  method: get\n  operationId: getStateCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /states\n  method: get\n\
  \  operationId: listStates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tariffs\n  method: get\n  operationId: listTariffs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subsidy-entitlement\n  method: get\n  operationId: getBiharSubsidyEntitlement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fppas-periods\n  method: get\n  operationId: listBiharHistoricalFppasPeriods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sources\n  method: get\n  operationId: listSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate\n  method: post\n  operationId: calculateBaseTariff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar-savings\n  method: post\n  operationId: calculateSolarSavingsBaseline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /category-resolver\n  method: post\n  operationId: resolveBiharDomesticCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/powerexpertindia-com/agentic-access/powerexpertindia-com-agentic-access.yml
summary_line: 11 operations · 1 acting
tags:
- Energy
- Homes
- Inverters
- Battery
- Advisory
---
