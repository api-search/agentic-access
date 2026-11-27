---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: businessportal-gr-companies-api-openapi.yml
  format: yaml
  label: GEMI General Commercial Registry (Greece) Companies API
  slug: businessportal-gr-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/businessportal-gr/openapi/businessportal-gr-companies-api-openapi.yml
- filename: businessportal-gr-companydocuments-api-openapi.yml
  format: yaml
  label: GEMI General Commercial Registry (Greece) Company Documents API
  slug: businessportal-gr-companydocuments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/businessportal-gr/openapi/businessportal-gr-companydocuments-api-openapi.yml
- filename: businessportal-gr-downloadfile-api-openapi.yml
  format: yaml
  label: GEMI General Commercial Registry (Greece) Download File API
  slug: businessportal-gr-downloadfile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/businessportal-gr/openapi/businessportal-gr-downloadfile-api-openapi.yml
- filename: businessportal-gr-metadata-api-openapi.yml
  format: yaml
  label: GEMI General Commercial Registry (Greece) Metadata API
  slug: businessportal-gr-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/businessportal-gr/openapi/businessportal-gr-metadata-api-openapi.yml
- filename: businessportal-gr-misc-api-openapi.yml
  format: yaml
  label: GEMI General Commercial Registry (Greece) Misc API
  slug: businessportal-gr-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/businessportal-gr/openapi/businessportal-gr-misc-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GEMI General Commercial Registry (Greece) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'GEMI General Commercial Registry (Greece) exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GEMI General Commercial Registry (Greece)
provider_slug: businessportal-gr
slug: businessportal-gr-agentic-access
source_filename: businessportal-gr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/businessportal-gr-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /metadata/activities\n  method: get\n  operationId: listActivities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/prefectures\n  method: get\n  operationId: listPrefectures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/municipalities\n  method: get\n\
  \  operationId: listMunicipalities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/companyStatuses\n  method: get\n  operationId: listCompanyStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/legalTypes\n  method: get\n  operationId: listLegalTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/gemiOffices\n  method: get\n  operationId: listGemiOffices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/assemblySubjects\n  method: get\n  operationId: listAssemblySubjects\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /downloadFile\n  method: get\n  operationId: downloadFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{arGemi}\n  method: get\n  operationId: getCompanyByArGemi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies\n  method: get\n  operationId: getCompaniesByCriteria\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{arGemi}/documents\n  method:\
  \ get\n  operationId: getCompanyDocumentsByArGemi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/businessportal-gr/agentic-access/businessportal-gr-agentic-access.yml
summary_line: 12 operations
tags:
- Company
- Business Registry
- Government
- Open Data
- Greece
- Company Data
- Public Sector
---
