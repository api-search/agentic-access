---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 9
api_specs:
- filename: tempguru-co-compliance-api-openapi.yml
  format: yaml
  label: TempGuru Compliance API
  slug: tempguru-co-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempguru-co/openapi/tempguru-co-compliance-api-openapi.yml
- filename: tempguru-co-discovery-api-openapi.yml
  format: yaml
  label: TempGuru Discovery API
  slug: tempguru-co-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempguru-co/openapi/tempguru-co-discovery-api-openapi.yml
- filename: tempguru-co-operational-api-openapi.yml
  format: yaml
  label: TempGuru Operational API
  slug: tempguru-co-operational-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempguru-co/openapi/tempguru-co-operational-api-openapi.yml
- filename: tempguru-co-planning-api-openapi.yml
  format: yaml
  label: TempGuru Planning API
  slug: tempguru-co-planning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempguru-co/openapi/tempguru-co-planning-api-openapi.yml
- filename: tempguru-co-quote-submission-api-openapi.yml
  format: yaml
  label: TempGuru Quote Submission API
  slug: tempguru-co-quote-submission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempguru-co/openapi/tempguru-co-quote-submission-api-openapi.yml
consequence_counts:
  read: 9
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TempGuru Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'TempGuru exposes 10 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TempGuru
provider_slug: tempguru-co
slug: tempguru-co-agentic-access
source_filename: tempguru-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/tempguru-co-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 9\n    acting: 1\n  by_consequence:\n    read: 9\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/cities\n  method: get\n  operationId: listCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/roles\n  method: get\n  operationId: listRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/availability\n  method: get\n \
  \ operationId: checkAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pricing\n  method: get\n  operationId: getRolePricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compliance\n  method: get\n  operationId: getComplianceByState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/policies\n  method: get\n  operationId: getPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/plans/{id}\n  method: get\n  operationId: getPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quote-requests\n  method: post\n  operationId: submitQuoteRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quote-requests/{reference}\n  method: get\n  operationId: getQuoteStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tempguru-co/agentic-access/tempguru-co-agentic-access.yml
summary_line: 10 operations · 1 acting
tags:
- Staffing
- Event Management
- US
- Canada
- Marketplace
---
