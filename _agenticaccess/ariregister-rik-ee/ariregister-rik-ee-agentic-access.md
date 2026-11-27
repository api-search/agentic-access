---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: ariregister-rik-ee-beneficialowners-api-openapi.yml
  format: yaml
  label: Estonian e-Business Register (RIK) Beneficial Owners API
  slug: ariregister-rik-ee-beneficialowners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariregister-rik-ee/openapi/ariregister-rik-ee-beneficialowners-api-openapi.yml
- filename: ariregister-rik-ee-company-api-openapi.yml
  format: yaml
  label: Estonian e-Business Register (RIK) Company API
  slug: ariregister-rik-ee-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariregister-rik-ee/openapi/ariregister-rik-ee-company-api-openapi.yml
- filename: ariregister-rik-ee-keylogin-api-openapi.yml
  format: yaml
  label: Estonian e-Business Register (RIK) Key Login API
  slug: ariregister-rik-ee-keylogin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariregister-rik-ee/openapi/ariregister-rik-ee-keylogin-api-openapi.yml
- filename: ariregister-rik-ee-person-api-openapi.yml
  format: yaml
  label: Estonian e-Business Register (RIK) Person API
  slug: ariregister-rik-ee-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariregister-rik-ee/openapi/ariregister-rik-ee-person-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Estonian e-Business Register (RIK) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Estonian e-Business Register (RIK) exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Estonian e-Business Register (RIK)
provider_slug: ariregister-rik-ee
slug: ariregister-rik-ee-agentic-access
source_filename: ariregister-rik-ee-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/ariregister-rik-ee-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /keyLogin/\n  method: get\n  operationId: key_login\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /person/representationRights\n  method: get\n  operationId: get_representation_rights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /person/trustManagement\n  method:\
  \ get\n  operationId: get_trust_management\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/companyRelations\n  method: get\n  operationId: get_company_relations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/{registryCode}\n  method: get\n  operationId: get_company_data\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/{registryCode}/generalData\n  method: get\n  operationId: get_company_general_data\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/{registryCode}/relatedPersons\n  method: get\n  operationId: get_company_related_persons\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/{registryCode}/commercialPledgeData\n  method: get\n  operationId: get_company_commercial_pledges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/documents/reports/financialYear\n  method: get\n  operationId: get_company_financial_year\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/{registryCode}/beneficialOwners\n  method: get\n  operationId: get_company_beneficial_owners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beneficialOwners/vip_level\n  method: get\n  operationId: vip_level\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ariregister-rik-ee/agentic-access/ariregister-rik-ee-agentic-access.yml
summary_line: 11 operations
tags:
- Company
- Government
- Business Registry
- Open Data
- Estonia
- Beneficial Ownership
- SOAP
- KYB
---
