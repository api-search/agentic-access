---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: dane-biznes-gov-pl-public-fbc-service-descriptions-controller-api-openapi.yml
  format: yaml
  label: Hurtownia danych CEIDG i Biznes.gov.pl Public Fbc Service Descriptions Controller API
  slug: dane-biznes-gov-pl-public-fbc-service-descriptions-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dane-biznes-gov-pl/openapi/dane-biznes-gov-pl-public-fbc-service-descriptions-controller-api-openapi.yml
- filename: dane-biznes-gov-pl-resource-api-openapi.yml
  format: yaml
  label: Hurtownia danych CEIDG i Biznes.gov.pl Resource API
  slug: dane-biznes-gov-pl-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dane-biznes-gov-pl/openapi/dane-biznes-gov-pl-resource-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hurtownia danych CEIDG i Biznes.gov.pl Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Hurtownia danych CEIDG i Biznes.gov.pl exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hurtownia danych CEIDG i Biznes.gov.pl
provider_slug: dane-biznes-gov-pl
slug: dane-biznes-gov-pl-agentic-access
source_filename: dane-biznes-gov-pl-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/dane-biznes-gov-pl-fbc-openapi.yml, openapi/dane-biznes-gov-pl-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/fbc/v1/services\n  method: get\n  operationId: getFbcServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/fbc/v1/services/{id}\n  method: get\n  operationId: getFbcServiceDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /zmiana\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /firma\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /firma/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /firmy\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /raporty\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /raport/{id}\n  method: get\n  operationId: raport\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getRdrInfo\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/dane-biznes-gov-pl/agentic-access/dane-biznes-gov-pl-agentic-access.yml
summary_line: 9 operations
tags:
- Government
- Business Registry
- Open Data
- Poland
- Companies
- Public Sector
---
