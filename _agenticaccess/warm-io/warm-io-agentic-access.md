---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 7
api_specs:
- filename: warm-io-automation-api-openapi.yml
  format: yaml
  label: Warm Automation API
  slug: warm-io-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warm-io/openapi/warm-io-automation-api-openapi.yml
- filename: warm-io-export-api-openapi.yml
  format: yaml
  label: Warm Export API
  slug: warm-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warm-io/openapi/warm-io-export-api-openapi.yml
- filename: warm-io-handoffs-api-openapi.yml
  format: yaml
  label: Warm Handoffs API
  slug: warm-io-handoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warm-io/openapi/warm-io-handoffs-api-openapi.yml
- filename: warm-io-verification-api-openapi.yml
  format: yaml
  label: Warm Verification API
  slug: warm-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warm-io/openapi/warm-io-verification-api-openapi.yml
consequence_counts:
  read: 7
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Warm Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Warm exposes 10 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Warm
provider_slug: warm-io
slug: warm-io-agentic-access
source_filename: warm-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/warm-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 7\n    acting: 3\n  by_consequence:\n    read: 7\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/verify\n  method: get\n  operationId: verifyApiAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/export\n  method: get\n  operationId: getDatasetExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/financial-context\n  method: get\n\
  \  operationId: getFinancialContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/financial-context/transactions\n  method: get\n  operationId: getFinancialContextTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/financial-context/meta\n  method: get\n  operationId: getFinancialContextMeta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/automation/operations/search\n  method: post\n  operationId: searchOperations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/automation/operations/describe\n  method: post\n  operationId: describeOperation\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/automation/operations/invoke\n  method: post\n  operationId: invokeOperation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-handoffs/request\n  method: post\n  operationId: requestAgentHandoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/agent-handoffs/status\n  method: post\n  operationId: getAgentHandoffStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/warm-io/agentic-access/warm-io-agentic-access.yml
summary_line: 10 operations · 3 acting
tags:
- Personal Finance
- Dashboards
- Banking
- Budgeting
- Artificial Intelligence
---
