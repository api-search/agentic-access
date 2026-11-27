---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: lendb-ai-keys-api-openapi.yml
  format: yaml
  label: LenDb.ai Keys API
  slug: lendb-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendb-ai/openapi/lendb-ai-keys-api-openapi.yml
- filename: lendb-ai-lenders-api-openapi.yml
  format: yaml
  label: LenDb.ai Lenders API
  slug: lendb-ai-lenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendb-ai/openapi/lendb-ai-lenders-api-openapi.yml
- filename: lendb-ai-loan-officers-api-openapi.yml
  format: yaml
  label: LenDb.ai Loan Officers API
  slug: lendb-ai-loan-officers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendb-ai/openapi/lendb-ai-loan-officers-api-openapi.yml
- filename: lendb-ai-match-api-openapi.yml
  format: yaml
  label: LenDb.ai Match API
  slug: lendb-ai-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendb-ai/openapi/lendb-ai-match-api-openapi.yml
- filename: lendb-ai-specialties-api-openapi.yml
  format: yaml
  label: LenDb.ai Specialties API
  slug: lendb-ai-specialties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendb-ai/openapi/lendb-ai-specialties-api-openapi.yml
- filename: lendb-ai-stats-api-openapi.yml
  format: yaml
  label: LenDb.ai Stats API
  slug: lendb-ai-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendb-ai/openapi/lendb-ai-stats-api-openapi.yml
consequence_counts:
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LenDb.ai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'LenDb.ai exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LenDb.ai
provider_slug: lendb-ai
slug: lendb-ai-agentic-access
source_filename: lendb-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/lendb-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 9\n    acting: 2\n  by_consequence:\n    read: 9\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /loan-officers\n  method: get\n  operationId: listLoanOfficers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /loan-officers/{nmls_id}\n  method: get\n  operationId: getLoanOfficer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lenders\n  method: get\n\
  \  operationId: listLenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lenders/{nmls_id}\n  method: get\n  operationId: getLender\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /specialties\n  method: get\n  operationId: listSpecialties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /specialties/{slug}\n  method: get\n  operationId: getSpecialty\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /match\n  method: get\n  operationId: match\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys/request\n  method: post\n  operationId: requestApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys/request/{request_id}\n  method: get\n  operationId: claimApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys/request/{request_id}\n  method: post\n  operationId: claimApiKeyPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/lendb-ai/agentic-access/lendb-ai-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Mortgage
- Loan Officers
- Artificial Intelligence
- Data
---
