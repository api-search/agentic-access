---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 6
api_specs:
- filename: rentseek-ing-evidence-api-openapi.yml
  format: yaml
  label: RentSeek.ing Evidence API
  slug: rentseek-ing-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentseek-ing/openapi/rentseek-ing-evidence-api-openapi.yml
- filename: rentseek-ing-executive-compensation-api-openapi.yml
  format: yaml
  label: RentSeek.ing Executive Compensation API
  slug: rentseek-ing-executive-compensation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentseek-ing/openapi/rentseek-ing-executive-compensation-api-openapi.yml
- filename: rentseek-ing-feedback-api-openapi.yml
  format: yaml
  label: RentSeek.ing Feedback API
  slug: rentseek-ing-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentseek-ing/openapi/rentseek-ing-feedback-api-openapi.yml
- filename: rentseek-ing-material-changes-api-openapi.yml
  format: yaml
  label: RentSeek.ing Material Changes API
  slug: rentseek-ing-material-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentseek-ing/openapi/rentseek-ing-material-changes-api-openapi.yml
consequence_counts:
  read: 6
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RentSeek.ing Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'RentSeek.ing exposes 7 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RentSeek.ing
provider_slug: rentseek-ing
slug: rentseek-ing-agentic-access
source_filename: rentseek-ing-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rentseek-ing-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 6\n    acting: 1\n  by_consequence:\n    read: 6\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/companies/{ticker}/dossier\n  method: get\n  operationId: getCompanyDossier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/claims/{claimId}\n  method: get\n  operationId: getClaimEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /executive-compensation\n\
  \  method: get\n  operationId: getExecutiveCompensation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /executive-compensation/tickers\n  method: get\n  operationId: getExecutiveCompensationTickers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changes\n  method: get\n  operationId: listMaterialChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changes/{ticker}\n  method: get\n  operationId: listTickerMaterialChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback\n  method: post\n  operationId: submitFeedback\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rentseek-ing/agentic-access/rentseek-ing-agentic-access.yml
summary_line: 7 operations · 1 acting
tags:
- Executive Compensation
- SEC Filings
- Research
- Rankings
- Data
---
