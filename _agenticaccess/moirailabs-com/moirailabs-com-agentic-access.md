---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 23
api_specs:
- filename: moirailabs-com-analytics-controller-api-openapi.yml
  format: yaml
  label: Moirai Labs Analytics Controller API
  slug: moirailabs-com-analytics-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moirailabs-com/openapi/moirailabs-com-analytics-controller-api-openapi.yml
- filename: moirailabs-com-analytics-invocation-controller-api-openapi.yml
  format: yaml
  label: Moirai Labs Analytics Invocation Controller API
  slug: moirailabs-com-analytics-invocation-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moirailabs-com/openapi/moirailabs-com-analytics-invocation-controller-api-openapi.yml
- filename: moirailabs-com-contract-info-controller-api-openapi.yml
  format: yaml
  label: Moirai Labs Contract Info Controller API
  slug: moirailabs-com-contract-info-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moirailabs-com/openapi/moirailabs-com-contract-info-controller-api-openapi.yml
- filename: moirailabs-com-functions-controller-api-openapi.yml
  format: yaml
  label: Moirai Labs Functions Controller API
  slug: moirailabs-com-functions-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moirailabs-com/openapi/moirailabs-com-functions-controller-api-openapi.yml
- filename: moirailabs-com-plan-controller-api-openapi.yml
  format: yaml
  label: Moirai Labs Plan Controller API
  slug: moirailabs-com-plan-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moirailabs-com/openapi/moirailabs-com-plan-controller-api-openapi.yml
- filename: moirailabs-com-report-controller-api-openapi.yml
  format: yaml
  label: Moirai Labs Report Controller API
  slug: moirailabs-com-report-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moirailabs-com/openapi/moirailabs-com-report-controller-api-openapi.yml
- filename: moirailabs-com-subscription-controller-api-openapi.yml
  format: yaml
  label: Moirai Labs Subscription Controller API
  slug: moirailabs-com-subscription-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moirailabs-com/openapi/moirailabs-com-subscription-controller-api-openapi.yml
- filename: moirailabs-com-user-info-controller-api-openapi.yml
  format: yaml
  label: Moirai Labs User Info Controller API
  slug: moirailabs-com-user-info-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moirailabs-com/openapi/moirailabs-com-user-info-controller-api-openapi.yml
- filename: moirailabs-com-wallet-profiling-controller-api-openapi.yml
  format: yaml
  label: Moirai Labs Wallet Profiling Controller API
  slug: moirailabs-com-wallet-profiling-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moirailabs-com/openapi/moirailabs-com-wallet-profiling-controller-api-openapi.yml
consequence_counts:
  read: 23
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Moirai Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 36
overview: 'Moirai Labs exposes 36 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Moirai Labs
provider_slug: moirailabs-com
slug: moirailabs-com-agentic-access
source_filename: moirailabs-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/moirailabs-com-analytics-controller-api-openapi.yml, openapi/moirailabs-com-analytics-invocation-controller-api-openapi.yml,\n  openapi/moirailabs-com-contract-info-controller-api-openapi.yml, openapi/moirailabs-com-functions-controller-api-openapi.yml,\n  openapi/moirailabs-com-plan-controller-api-openapi.yml, openapi/moirailabs-com-report-controller-api-openapi.yml,\n  openapi/moirailabs-com-subscription-controller-api-openapi.yml, openapi/moirailabs-com-user-info-controller-api-openapi.yml,\n  openapi/moirailabs-com-wallet-profiling-controller-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 23\n    acting: 13\n  by_consequence:\n\
  \    read: 23\n    write: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /analytics/tokens\n  method: get\n  operationId: getTokenAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/product-dashboard\n  method: get\n  operationId: getProductDashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/metrics\n  method: get\n  operationId: getProductMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/methods\n  method: get\n  operationId: getMethodAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/dashboard\n\
  \  method: get\n  operationId: getDashboardAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/cohorts\n  method: get\n  operationId: getCohortAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/cohort-transactions\n  method: get\n  operationId: getCohortTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/invocations\n  method: post\n  operationId: create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /analytics/invocations/{id}/cancel\n  method: post\n  operationId: cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analytics/invocations/{id}\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/invocations/{id}/result\n  method: get\n  operationId: result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts\n  method: post\n  operationId: registerContract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contracts/{id}\n  method: get\n  operationId: getContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/{contractAddress}/fetchdata\n  method: get\n  operationId: fetchDataContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/user\n  method: get\n  operationId: getUserContracts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/status\n  method: get\n  operationId: getContractStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/{contractAddress}\n  method: delete\n  operationId: deleteContract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /functions/balance\n  method: get\n  operationId: getTokensBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plans/{id}\n  method: get\n  operationId: getPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plans/{id}\n  method: put\n  operationId: updatePlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /plans/{id}\n  method: delete\n  operationId: deletePlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /plans\n  method: get\n  operationId: getAllPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plans\n  method: post\n  operationId: createPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /plans/active\n  method: get\n  operationId: getActivePlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports/daily/{contractAddress}\n  method: get\n  operationId: getReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/{id}\n  method: get\n  operationId: getSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/{id}\n  method: put\n  operationId: updateSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions\n  method: post\n  operationId: createSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{id}\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}\n  method: put\n  operationId: updateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users\n\
  \  method: post\n  operationId: createUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/registration-status\n  method: get\n  operationId: getRegistrationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallet-profiling/simple\n  method: post\n  operationId: simpleProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wallet-profiling/enriched\n  method: post\n  operationId: enrichedProfile\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wallet-profiling/requests/{requestId}\n  method: get\n  operationId: getRequestStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/current/wallet-profiling-quota\n  method: get\n  operationId: getCurrentQuota\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/moirailabs-com/agentic-access/moirailabs-com-agentic-access.yml
summary_line: 36 operations · 13 acting
tags:
- Company
- Blockchain
- Smart Contracts
- Web3
- Analytics
- cohort-analysis
- Wallet Profiling
- Ethereum
- AI Agents
- A2A
- MCP
- Agent-Native
---
