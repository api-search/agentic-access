---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 6
api_specs:
- filename: probeline-io-icd10-api-openapi.yml
  format: yaml
  label: ProbeLine Icd10 API
  slug: probeline-io-icd10-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probeline-io/openapi/probeline-io-icd10-api-openapi.yml
- filename: probeline-io-implants-api-openapi.yml
  format: yaml
  label: ProbeLine Implants API
  slug: probeline-io-implants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probeline-io/openapi/probeline-io-implants-api-openapi.yml
- filename: probeline-io-perio-api-openapi.yml
  format: yaml
  label: ProbeLine Perio API
  slug: probeline-io-perio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probeline-io/openapi/probeline-io-perio-api-openapi.yml
- filename: probeline-io-reference-api-openapi.yml
  format: yaml
  label: ProbeLine Reference API
  slug: probeline-io-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probeline-io/openapi/probeline-io-reference-api-openapi.yml
- filename: probeline-io-version-api-openapi.yml
  format: yaml
  label: ProbeLine Version API
  slug: probeline-io-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probeline-io/openapi/probeline-io-version-api-openapi.yml
consequence_counts:
  read: 6
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ProbeLine Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'ProbeLine exposes 10 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ProbeLine
provider_slug: probeline-io
slug: probeline-io-agentic-access
source_filename: probeline-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/probeline-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 4\n    connected: 6\n  by_consequence:\n    write: 4\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/perio/diagnose\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/implants\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /v1/implants/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/implants/identify\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/icd10\n  method: get\n  operationId: lookupIcd10\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/perio/risk\n  method: post\n  operationId: assessPeriodontalRisk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/implants/peri-implant\n  method: post\n  operationId: assessPeriImplant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/implants/compatibility\n  method: post\n  operationId: getComponentCompatibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reference/implant-complications\n  method: get\n  operationId: implantComplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/version\n  method: get\n  operationId:\
  \ getVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/probeline-io/agentic-access/probeline-io-agentic-access.yml
summary_line: 10 operations · 4 acting
tags:
- Company
- Dental
- Healthcare
- Clinical Decision Support
- ICD-10-CM
- x402
- MCP
- Agent-Native
- Medical Devices
---
