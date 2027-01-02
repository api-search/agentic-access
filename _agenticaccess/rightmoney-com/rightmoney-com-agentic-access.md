---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 15
api_specs:
- filename: rightmoney-com-business-api-openapi.yml
  format: yaml
  label: Right Money Business API
  slug: rightmoney-com-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmoney-com/openapi/rightmoney-com-business-api-openapi.yml
- filename: rightmoney-com-onboarding-api-openapi.yml
  format: yaml
  label: Right Money Onboarding API
  slug: rightmoney-com-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmoney-com/openapi/rightmoney-com-onboarding-api-openapi.yml
- filename: rightmoney-com-user-api-openapi.yml
  format: yaml
  label: Right Money User API
  slug: rightmoney-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmoney-com/openapi/rightmoney-com-user-api-openapi.yml
consequence_counts:
  read: 15
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Right Money Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Right Money exposes 17 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Right Money
provider_slug: rightmoney-com
slug: rightmoney-com-agentic-access
source_filename: rightmoney-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rightmoney-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 15\n    acting: 2\n  by_consequence:\n    read: 15\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/onboarding/agent/status\n  method: get\n  operationId: getOnboardingStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/onboarding/classify\n  method: post\n  operationId: classifyTransactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/onboarding/agent/start\n  method: post\n  operationId: startOnboarding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/onboarding/agent/transactions\n  method: get\n  operationId: getAgentTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/onboarding/agent/review\n  method: get\n  operationId: reviewClassifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/onboarding/agent/confirm\n  method: post\n  operationId: confirmClassifications\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/user/state\n  method: get\n  operationId: getUserState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/user/snapshot-token\n  method: get\n  operationId: getSnapshotToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/user/snapshot.png\n  method: get\n  operationId: getSnapshotPng\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/user/trends.png\n  method: get\n  operationId: getTrendsPng\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/user/report.html\n  method: get\n  operationId: getReportHtml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/business/agent/summary\n  method: get\n  operationId: getBusinessSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/business/agent/transactions\n  method: get\n  operationId: getBusinessTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/business/agent/coa\n  method: get\n  operationId: getBusinessCoa\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/business/agent/cash-flow\n  method: get\n  operationId: getBusinessCashFlow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/business/agent/accounts\n  method: get\n  operationId: getBusinessAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/business/agent/businesses\n  method: get\n  operationId: getBusinessBusinesses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rightmoney-com/agentic-access/rightmoney-com-agentic-access.yml
summary_line: 17 operations · 2 acting
tags:
- Finance
- Artificial Intelligence
- Budgeting
- Banking
- Personal Finance
---
