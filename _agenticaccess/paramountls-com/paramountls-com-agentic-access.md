---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: paramountls-com-applications-api-openapi.yml
  format: yaml
  label: Paramount Loan Services Applications API
  slug: paramountls-com-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paramountls-com/openapi/paramountls-com-applications-api-openapi.yml
- filename: paramountls-com-reference-api-openapi.yml
  format: yaml
  label: Paramount Loan Services Reference API
  slug: paramountls-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paramountls-com/openapi/paramountls-com-reference-api-openapi.yml
consequence_counts:
  read: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Paramount Loan Services Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Paramount Loan Services exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Paramount Loan Services
provider_slug: paramountls-com
slug: paramountls-com-agentic-access
source_filename: paramountls-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/paramountls-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 1\n    connected: 5\n  by_consequence:\n    write: 1\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /loan-applications\n  method: post\n  operationId: submitLoanApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /loan-applications\n  method: get\n  operationId: describeSubmission\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schema\n  method: get\n  operationId: getLoanApplicationSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /programs\n  method: get\n  operationId: listLoanPrograms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /example\n  method: get\n  operationId: getExampleApplication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/paramountls-com/agentic-access/paramountls-com-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Mortgage
- Loan Services
- AI Agents
- Glendale
- Real Estate
---
