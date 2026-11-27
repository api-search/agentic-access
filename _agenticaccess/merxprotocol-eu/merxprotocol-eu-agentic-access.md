---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: merxprotocol-eu-company-api-openapi.yml
  format: yaml
  label: Merx Company API
  slug: merxprotocol-eu-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merxprotocol-eu/openapi/merxprotocol-eu-company-api-openapi.yml
- filename: merxprotocol-eu-discovery-api-openapi.yml
  format: yaml
  label: Merx Discovery API
  slug: merxprotocol-eu-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merxprotocol-eu/openapi/merxprotocol-eu-discovery-api-openapi.yml
- filename: merxprotocol-eu-legal-api-openapi.yml
  format: yaml
  label: Merx Legal API
  slug: merxprotocol-eu-legal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merxprotocol-eu/openapi/merxprotocol-eu-legal-api-openapi.yml
- filename: merxprotocol-eu-vat-api-openapi.yml
  format: yaml
  label: Merx VAT API
  slug: merxprotocol-eu-vat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merxprotocol-eu/openapi/merxprotocol-eu-vat-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Merx Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Merx exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Merx
provider_slug: merxprotocol-eu
slug: merxprotocol-eu-agentic-access
source_filename: merxprotocol-eu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/merxprotocol-eu-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/company/{siret}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vat/{country}/{number}\n  method: get\n  operationId: validateVat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/legal/search\n  method: get\n  operationId:\
  \ searchLegal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/endpoints\n  method: get\n  operationId: listEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/merxprotocol-eu/agentic-access/merxprotocol-eu-agentic-access.yml
summary_line: 4 operations
tags:
- Payments
- Agentic Commerce
- European Services
- Directory
---
