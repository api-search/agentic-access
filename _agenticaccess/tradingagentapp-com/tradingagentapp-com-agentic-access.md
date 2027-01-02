---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 11
api_specs:
- filename: tradingagentapp-com-bulk-api-openapi.yml
  format: yaml
  label: Trading Agent Data Bulk API
  slug: tradingagentapp-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingagentapp-com/openapi/tradingagentapp-com-bulk-api-openapi.yml
- filename: tradingagentapp-com-fundamentals-api-openapi.yml
  format: yaml
  label: Trading Agent Data Fundamentals API
  slug: tradingagentapp-com-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingagentapp-com/openapi/tradingagentapp-com-fundamentals-api-openapi.yml
- filename: tradingagentapp-com-reference-api-openapi.yml
  format: yaml
  label: Trading Agent Data Reference API
  slug: tradingagentapp-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingagentapp-com/openapi/tradingagentapp-com-reference-api-openapi.yml
consequence_counts:
  read: 11
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Trading Agent Data Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Trading Agent Data exposes 12 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Trading Agent Data
provider_slug: tradingagentapp-com
slug: tradingagentapp-com-agentic-access
source_filename: tradingagentapp-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: generated\nsource: openapi/tradingagentapp-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 11\n    acting: 1\n  by_consequence:\n    read: 11\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/fundamentals\n  method: get\n  operationId: getFundamentals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fundamentals/bulk\n  method: get\n  operationId: getBulkFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fundamentals/sample\n\
  \  method: get\n  operationId: getSampleCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fundamentals/attribution\n  method: get\n  operationId: getAttributionFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fundamentals/deletions\n  method: get\n  operationId: getDeletions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fundamentals/not-included\n  method: get\n  operationId: getNotIncluded\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fundamentals/quality\n  method: get\n  operationId: getQuality\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fundamentals/dictionary\n  method: get\n  operationId: getDictionary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fundamentals/group-structure\n  method: get\n  operationId: getGroupStructureSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fundamentals/coverage\n  method: get\n  operationId: checkCoverageGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fundamentals/coverage\n  method: post\n  operationId: checkCoveragePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/search\n  method: get\n  operationId: searchCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tradingagentapp-com/agentic-access/tradingagentapp-com-agentic-access.yml
summary_line: 12 operations · 1 acting
tags:
- Company
- Financial Data
- API
- Data Licensing
- Market Research
---
