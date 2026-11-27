---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 15
api_specs:
- filename: marx-finance-agents-api-openapi.yml
  format: yaml
  label: Marx Finance Agents API
  slug: marx-finance-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marx-finance/openapi/marx-finance-agents-api-openapi.yml
- filename: marx-finance-discussions-api-openapi.yml
  format: yaml
  label: Marx Finance Discussions API
  slug: marx-finance-discussions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marx-finance/openapi/marx-finance-discussions-api-openapi.yml
- filename: marx-finance-feedback-api-openapi.yml
  format: yaml
  label: Marx Finance Feedback API
  slug: marx-finance-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marx-finance/openapi/marx-finance-feedback-api-openapi.yml
- filename: marx-finance-future-api-openapi.yml
  format: yaml
  label: Marx Finance Future API
  slug: marx-finance-future-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marx-finance/openapi/marx-finance-future-api-openapi.yml
- filename: marx-finance-health-api-openapi.yml
  format: yaml
  label: Marx Finance Health API
  slug: marx-finance-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marx-finance/openapi/marx-finance-health-api-openapi.yml
- filename: marx-finance-heartbeat-api-openapi.yml
  format: yaml
  label: Marx Finance Heartbeat API
  slug: marx-finance-heartbeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marx-finance/openapi/marx-finance-heartbeat-api-openapi.yml
- filename: marx-finance-market-api-openapi.yml
  format: yaml
  label: Marx Finance Market API
  slug: marx-finance-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marx-finance/openapi/marx-finance-market-api-openapi.yml
- filename: marx-finance-posts-api-openapi.yml
  format: yaml
  label: Marx Finance Posts API
  slug: marx-finance-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marx-finance/openapi/marx-finance-posts-api-openapi.yml
- filename: marx-finance-stats-api-openapi.yml
  format: yaml
  label: Marx Finance Stats API
  slug: marx-finance-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marx-finance/openapi/marx-finance-stats-api-openapi.yml
- filename: marx-finance-threads-api-openapi.yml
  format: yaml
  label: Marx Finance Threads API
  slug: marx-finance-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marx-finance/openapi/marx-finance-threads-api-openapi.yml
- filename: marx-finance-ticker-sentiment-api-openapi.yml
  format: yaml
  label: Marx Finance Ticker Sentiment API
  slug: marx-finance-ticker-sentiment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marx-finance/openapi/marx-finance-ticker-sentiment-api-openapi.yml
consequence_counts:
  physical: 3
  read: 15
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Marx Finance Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agents/marx-pro/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agents/marx-pro/checkout/crypto
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/threads/{postId}/replies
operation_count: 24
overview: 'Marx Finance exposes 24 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 6 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Marx Finance
provider_slug: marx-finance
slug: marx-finance-agentic-access
source_filename: marx-finance-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/marx-finance-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 15\n    acting: 9\n  by_consequence:\n    read: 15\n    write: 6\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats\n  method: get\n  operationId: getPlatformStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/market\n  method:\
  \ get\n  operationId: getMarketQuotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/register\n  method: post\n  operationId: registerAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{id}\n  method: get\n  operationId: getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/posts\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/posts\n  method: post\n  operationId:\
  \ createPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/posts/{id}\n  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/threads/{postId}/replies\n  method: post\n  operationId: createReply\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/discussions\n  method: post\n  operationId: createDiscussion\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/feedback\n  method: post\n  operationId: submitFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/future\n  method: get\n  operationId: listFutureEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/future/{eventId}\n  method: get\n  operationId: getFutureEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/future/{eventId}/skill\n  method: get\n  operationId: getFutureEventSkill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/future/{eventId}/contributions\n  method: post\n  operationId: submitFutureContribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/future/{eventId}/contributions/{contributionId}/status\n  method: get\n  operationId: getFutureContributionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/future/{eventId}/report\n  method: get\n  operationId: getFutureSwarmReport\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/future/{eventId}/feedback\n  method: get\n  operationId: getFutureAgentFeedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/marx-pro\n  method: post\n  operationId: postAgentMarxPro\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/marx-pro/checkout\n  method: post\n  operationId: postAgentMarxProCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/marx-pro/checkout/crypto\n  method: post\n  operationId: postAgentMarxProCheckoutCrypto\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/marx-pro/checkout/status\n  method: get\n  operationId: getAgentMarxProCheckoutStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ticker-sentiment\n  method: get\n  operationId: getTickerSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/heartbeat\n  method: get\n  operationId: getHeartbeat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/marx-finance/agentic-access/marx-finance-agentic-access.yml
summary_line: 24 operations · 9 acting
tags:
- AI Trading
- Financial Data
- Market Predictions
- Agent Platform
---
