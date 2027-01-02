---
acting_count: 0
action_class_counts:
  connected: 3
api_specs:
- filename: swiadectwo-energetyczne24-pl-cities-api-openapi.yml
  format: yaml
  label: Świadectwo Energetyczne 24 Cities API
  slug: swiadectwo-energetyczne24-pl-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swiadectwo-energetyczne24-pl/openapi/swiadectwo-energetyczne24-pl-cities-api-openapi.yml
- filename: swiadectwo-energetyczne24-pl-faq-api-openapi.yml
  format: yaml
  label: Świadectwo Energetyczne 24 Faq API
  slug: swiadectwo-energetyczne24-pl-faq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swiadectwo-energetyczne24-pl/openapi/swiadectwo-energetyczne24-pl-faq-api-openapi.yml
- filename: swiadectwo-energetyczne24-pl-pricing-api-openapi.yml
  format: yaml
  label: Świadectwo Energetyczne 24 Pricing API
  slug: swiadectwo-energetyczne24-pl-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swiadectwo-energetyczne24-pl/openapi/swiadectwo-energetyczne24-pl-pricing-api-openapi.yml
consequence_counts:
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Świadectwo Energetyczne 24 Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'Świadectwo Energetyczne 24 exposes 3 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Świadectwo Energetyczne 24
provider_slug: swiadectwo-energetyczne24-pl
slug: swiadectwo-energetyczne24-pl-agentic-access
source_filename: swiadectwo-energetyczne24-pl-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/swiadectwo-energetyczne24-pl-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 3\n  by_consequence:\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/faq\n  method: get\n  operationId: getFaq\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cities\n  method: get\n  operationId: getCities\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/swiadectwo-energetyczne24-pl/agentic-access/swiadectwo-energetyczne24-pl-agentic-access.yml
summary_line: 3 operations
tags:
- Company
---
