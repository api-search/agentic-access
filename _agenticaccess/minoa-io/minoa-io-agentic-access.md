---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 10
api_specs:
- filename: minoa-io-company-api-openapi.yml
  format: yaml
  label: Minoa Company API
  slug: minoa-io-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minoa-io/openapi/minoa-io-company-api-openapi.yml
- filename: minoa-io-content-api-openapi.yml
  format: yaml
  label: Minoa Content API
  slug: minoa-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minoa-io/openapi/minoa-io-content-api-openapi.yml
- filename: minoa-io-discovery-api-openapi.yml
  format: yaml
  label: Minoa Discovery API
  slug: minoa-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minoa-io/openapi/minoa-io-discovery-api-openapi.yml
- filename: minoa-io-forms-api-openapi.yml
  format: yaml
  label: Minoa Forms API
  slug: minoa-io-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minoa-io/openapi/minoa-io-forms-api-openapi.yml
- filename: minoa-io-pricing-api-openapi.yml
  format: yaml
  label: Minoa Pricing API
  slug: minoa-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minoa-io/openapi/minoa-io-pricing-api-openapi.yml
consequence_counts:
  read: 10
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Minoa Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Minoa exposes 11 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Minoa
provider_slug: minoa-io
slug: minoa-io-agentic-access
source_filename: minoa-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/minoa-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 10\n    acting: 1\n  by_consequence:\n    read: 10\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /server.json\n  method: get\n  operationId: getMcpServerManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/company\n  method: get\n  operationId:\
  \ getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/posts\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/posts/{slug}\n  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/glossary\n  method: get\n  operationId: listGlossaryTerms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/glossary/{slug}\n  method: get\n  operationId: getGlossaryTerm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/md/{path}\n  method: get\n  operationId: getPageAsMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/demo-request\n  method: post\n  operationId: validateDemoRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/report-download\n  method: post\n  operationId: requestReportDownload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/minoa-io/agentic-access/minoa-io-agentic-access.yml
summary_line: 11 operations · 1 acting
tags:
- Company
- Value-Intelligence
- Software-as-a-Service
- B2B
- Analytics
---
