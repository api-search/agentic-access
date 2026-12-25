---
acting_count: 0
action_class_counts:
  connected: 14
api_specs:
- filename: jurisprudencia-io-administrative-documents-api-openapi.yml
  format: yaml
  label: Jurisprudencia.io Administrative Documents API
  slug: jurisprudencia-io-administrative-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurisprudencia-io/openapi/jurisprudencia-io-administrative-documents-api-openapi.yml
- filename: jurisprudencia-io-case-law-api-openapi.yml
  format: yaml
  label: Jurisprudencia.io Case law API
  slug: jurisprudencia-io-case-law-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurisprudencia-io/openapi/jurisprudencia-io-case-law-api-openapi.yml
- filename: jurisprudencia-io-decisions-api-openapi.yml
  format: yaml
  label: Jurisprudencia.io Decisions API
  slug: jurisprudencia-io-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurisprudencia-io/openapi/jurisprudencia-io-decisions-api-openapi.yml
- filename: jurisprudencia-io-evidence-api-openapi.yml
  format: yaml
  label: Jurisprudencia.io Evidence API
  slug: jurisprudencia-io-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurisprudencia-io/openapi/jurisprudencia-io-evidence-api-openapi.yml
consequence_counts:
  read: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Jurisprudencia.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Jurisprudencia.io exposes 14 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Jurisprudencia.io
provider_slug: jurisprudencia-io
slug: jurisprudencia-io-agentic-access
source_filename: jurisprudencia-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/jurisprudencia-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 14\n  by_consequence:\n    read: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/administrative-documents\n  method: get\n  operationId: searchAdministrativeDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/administrative-documents/lookup\n  method: get\n  operationId: lookupAdministrativeDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/administrative-documents/{decision_id}\n  method: get\n  operationId: getAdministrativeDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/administrative-documents/{decision_id}/passages\n  method: get\n  operationId: readAdministrativeDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decisions/{decision_id}/passages\n  method: get\n  operationId: readDecision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/courts\n  method: get\n  operationId: listCourts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/courts/{court_id}/decisions\n\
  \  method: get\n  operationId: searchDecisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decisions/lookup\n  method: get\n  operationId: lookupDecision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decisions/{decision_id}\n  method: get\n  operationId: getDecision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evidence/search\n  method: post\n  operationId: searchEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/answers\n  method: post\n  operationId: createAnswer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/lookup\n  method: post\n  operationId: lookupPassage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decisions\n  method: get\n  operationId: searchAllDecisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/jurisprudencia-io/agentic-access/jurisprudencia-io-agentic-access.yml
summary_line: 14 operations
tags:
- Company
- Legal
- Case Law
- Legal Research
- Spain
- European Union
- Artificial Intelligence
- MCP
---
