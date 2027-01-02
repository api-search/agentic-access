---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 14
api_specs:
- filename: spendline-ai-budgets-api-openapi.yml
  format: yaml
  label: Spendline Budgets API
  slug: spendline-ai-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-budgets-api-openapi.yml
- filename: spendline-ai-connect-api-openapi.yml
  format: yaml
  label: Spendline Connect API
  slug: spendline-ai-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-connect-api-openapi.yml
- filename: spendline-ai-discovery-api-openapi.yml
  format: yaml
  label: Spendline Discovery API
  slug: spendline-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-discovery-api-openapi.yml
- filename: spendline-ai-onboarding-api-openapi.yml
  format: yaml
  label: Spendline Onboarding API
  slug: spendline-ai-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-onboarding-api-openapi.yml
- filename: spendline-ai-policies-api-openapi.yml
  format: yaml
  label: Spendline Policies API
  slug: spendline-ai-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-policies-api-openapi.yml
- filename: spendline-ai-proxy-api-openapi.yml
  format: yaml
  label: Spendline Proxy API
  slug: spendline-ai-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-proxy-api-openapi.yml
- filename: spendline-ai-rerouting-api-openapi.yml
  format: yaml
  label: Spendline Rerouting API
  slug: spendline-ai-rerouting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-rerouting-api-openapi.yml
- filename: spendline-ai-verification-api-openapi.yml
  format: yaml
  label: Spendline Verification API
  slug: spendline-ai-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-verification-api-openapi.yml
consequence_counts:
  physical: 1
  read: 14
  safety-critical: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Spendline Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/budgets/overrides
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent-onboarding/request
operation_count: 25
overview: 'Spendline exposes 25 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 9 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Spendline
provider_slug: spendline-ai
slug: spendline-ai-agentic-access
source_filename: spendline-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/spendline-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    acting: 11\n    connected: 14\n  by_consequence:\n    write: 9\n    read: 14\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/chat/completions\n  method: post\n  operationId: proxyChatCompletions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages\n  method: post\n  operationId: proxyAnthropicMessages\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/responses\n  method: post\n  operationId: proxyOpenAiResponses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/calls\n  method: get\n  operationId: listCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats/summary\n  method: get\n  operationId: statsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/budgets\n  method: get\n  operationId: listBudgets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/budgets\n  method: post\n  operationId: createBudget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/budgets/summary/all\n  method: get\n  operationId: budgetSummaryAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/budgets/scopes\n  method: get\n  operationId: listBudgetScopes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/budgets/overrides\n  method: get\n  operationId: listBudgetOverrides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/budgets/overrides\n  method: post\n  operationId: requestBudgetOverride\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/policies\n  method: get\n  operationId: listPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/policies\n  method: post\n  operationId: createPolicy\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/policies/blocked-events\n  method: get\n  operationId: listBlockedEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reroutes\n  method: get\n  operationId: listReroutes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reroutes\n  method: post\n  operationId: createReroute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/reroutes/savings\n  method: get\n  operationId: rerouteSavings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/optimizer/summary\n  method: get\n  operationId: optimizerSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent-onboarding/request\n  method: post\n  operationId: startAgentOnboarding\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-onboarding/poll\n  method: post\n  operationId: pollAgentOnboarding\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/connect/plan\n  method: post\n  operationId: proposeConnectPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/connect/plan\n  method: get\n  operationId: getConnectPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/connect/plan/stage\n  method: post\n  operationId: reportConnectStage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/capabilities.json\n  method: get\n  operationId: getCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/when-to-use.json\n  method: get\n  operationId: getWhenToUse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/spendline-ai/agentic-access/spendline-ai-agentic-access.yml
summary_line: 25 operations · 11 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- FinOps
- B2B
- Cost Management
- Software-as-a-Service
---
