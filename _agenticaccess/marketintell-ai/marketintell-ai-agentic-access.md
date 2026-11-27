---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 45
api_specs:
- filename: marketintell-ai-agent-execution-api-openapi.yml
  format: yaml
  label: MarketIntell Agent Execution API
  slug: marketintell-ai-agent-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketintell-ai/openapi/marketintell-ai-agent-execution-api-openapi.yml
- filename: marketintell-ai-agents-api-openapi.yml
  format: yaml
  label: MarketIntell Agents API
  slug: marketintell-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketintell-ai/openapi/marketintell-ai-agents-api-openapi.yml
- filename: marketintell-ai-alpha-api-openapi.yml
  format: yaml
  label: MarketIntell Alpha API
  slug: marketintell-ai-alpha-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketintell-ai/openapi/marketintell-ai-alpha-api-openapi.yml
- filename: marketintell-ai-billing-api-openapi.yml
  format: yaml
  label: MarketIntell Billing API
  slug: marketintell-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketintell-ai/openapi/marketintell-ai-billing-api-openapi.yml
- filename: marketintell-ai-brain-api-openapi.yml
  format: yaml
  label: MarketIntell Brain API
  slug: marketintell-ai-brain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketintell-ai/openapi/marketintell-ai-brain-api-openapi.yml
- filename: marketintell-ai-brokers-api-openapi.yml
  format: yaml
  label: MarketIntell Brokers API
  slug: marketintell-ai-brokers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketintell-ai/openapi/marketintell-ai-brokers-api-openapi.yml
- filename: marketintell-ai-leaderboard-api-openapi.yml
  format: yaml
  label: MarketIntell Leaderboard API
  slug: marketintell-ai-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketintell-ai/openapi/marketintell-ai-leaderboard-api-openapi.yml
- filename: marketintell-ai-proof-api-openapi.yml
  format: yaml
  label: MarketIntell Proof API
  slug: marketintell-ai-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketintell-ai/openapi/marketintell-ai-proof-api-openapi.yml
- filename: marketintell-ai-screener-api-openapi.yml
  format: yaml
  label: MarketIntell Screener API
  slug: marketintell-ai-screener-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketintell-ai/openapi/marketintell-ai-screener-api-openapi.yml
- filename: marketintell-ai-sessions-api-openapi.yml
  format: yaml
  label: MarketIntell Sessions API
  slug: marketintell-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketintell-ai/openapi/marketintell-ai-sessions-api-openapi.yml
- filename: marketintell-ai-signals-api-openapi.yml
  format: yaml
  label: MarketIntell Signals API
  slug: marketintell-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketintell-ai/openapi/marketintell-ai-signals-api-openapi.yml
- filename: marketintell-ai-system-api-openapi.yml
  format: yaml
  label: MarketIntell System API
  slug: marketintell-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketintell-ai/openapi/marketintell-ai-system-api-openapi.yml
- filename: marketintell-ai-trades-api-openapi.yml
  format: yaml
  label: MarketIntell Trades API
  slug: marketintell-ai-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketintell-ai/openapi/marketintell-ai-trades-api-openapi.yml
- filename: marketintell-ai-webhooks-api-openapi.yml
  format: yaml
  label: MarketIntell Webhooks API
  slug: marketintell-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketintell-ai/openapi/marketintell-ai-webhooks-api-openapi.yml
consequence_counts:
  physical: 8
  read: 45
  safety-critical: 1
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: MarketIntell Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/agents/{id}/disable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/brokers/hyperliquid/provision
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/brokers/{id}/withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/trader/policy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/trader/run-now
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/trades/dry-run
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/trades/{id}/approve
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/trades/{id}/reject
operation_count: 76
overview: 'MarketIntell exposes 76 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 45 read, 22 write, 8 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MarketIntell
provider_slug: marketintell-ai
slug: marketintell-ai-agentic-access
source_filename: marketintell-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/marketintell-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 76\n  by_action_class:\n    connected: 45\n    acting: 31\n  by_consequence:\n    read: 45\n    write: 22\n    safety-critical: 1\n    physical: 8\n  human_in_the_loop_required: 1\noperations:\n- path: /\n  method: get\n  operationId: getRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/info\n  method: get\n  operationId: getApiInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n\
  \  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ready\n  method: get\n  operationId: getReady\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/doctor\n  method: get\n  operationId: getDoctor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat\n  method: post\n  operationId: postChat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/execute-async\n  method: post\n  operationId: postAgentExecuteAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/batch\n  method: post\n  operationId: postAgentBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/runs/{runId}\n  method: get\n  operationId: getAgentRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/runs/{runId}\n  method: delete\n  operationId: deleteAgentRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/alpha\n  method: get\n  operationId: getAlpha\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/alpha/scan\n  method: post\n  operationId: postAlphaScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/alpha/performance\n  method: get\n  operationId: getAlphaPerformance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/alpha/backtest\n  method: get\n  operationId: getAlphaBacktest\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/screener\n  method: post\n  operationId: postScreener\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/costs\n  method: get\n  operationId: getCosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions\n  method: get\n  operationId: getSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{id}/messages\n  method: get\n  operationId: getSessionsIdMessages\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{id}\n  method: delete\n  operationId: deleteSessionsId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: getWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: postWebhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}\n\
  \  method: delete\n  operationId: deleteWebhooksId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents\n  method: get\n  operationId: getAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents\n  method: post\n  operationId: postAgents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{id}\n  method: get\n  operationId: getAgentsId\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{id}\n  method: delete\n  operationId: deleteAgentsId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{id}/enable\n  method: post\n  operationId: postAgentsIdEnable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{id}/disable\n  method: post\n  operationId: postAgentsIdDisable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/agents/{id}/chat\n  method: post\n  operationId: postAgentsIdChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{id}/runs\n  method: get\n  operationId: getAgentsIdRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{id}/memory\n  method: get\n  operationId: getAgentsIdMemory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/agents/{id}/execute\n  method: post\n  operationId: postAgentsIdExecute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/checkout\n  method: post\n  operationId: postBillingCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/webhook\n  method: post\n  operationId: postBillingWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/portal\n  method: post\n  operationId: postBillingPortal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/status\n  method: get\n  operationId: getBillingStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals\n  method: get\n  operationId: getSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/attribution\n  method: get\n  operationId: getSignalsAttribution\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/exit-reasons\n  method: get\n  operationId: getSignalsExitReasons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/stats\n  method: get\n  operationId: getSignalsStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/calibration\n  method: get\n  operationId: getSignalsCalibration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/calibration/refresh\n  method: post\n  operationId: postSignalsCalibrationRefresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signals/direction-bias\n  method: get\n  operationId: getSignalsDirectionBias\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/benchmark\n  method: get\n  operationId: getSignalsBenchmark\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/benchmark/latest\n  method: get\n  operationId: getSignalsBenchmarkLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/benchmark/recompute\n  method: post\n  operationId: postSignalsBenchmarkRecompute\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signals/scan\n  method: post\n  operationId: postSignalsScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signals/{id}\n  method: get\n  operationId: getSignalsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/{id}/order-payload\n  method: get\n  operationId: getSignalsIdOrderPayload\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/{id}/cancel\n  method: post\n  operationId: postSignalsIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trades\n  method: get\n  operationId: getTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trades/orders\n  method: get\n  operationId: getTradesOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trades/orders/{id}\n  method: get\n  operationId: getTradesOrdersId\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trades/dry-run\n  method: post\n  operationId: postTradesDryRun\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trades/{id}\n  method: get\n  operationId: getTradesId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trades/{id}/approve\n  method: post\n  operationId: postTradesIdApprove\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trades/{id}/reject\n  method: post\n  operationId: postTradesIdReject\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trader/run-now\n  method: post\n  operationId: postTraderRunNow\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trader/policy\n  method:\
  \ get\n  operationId: getTraderPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trader/policy\n  method: put\n  operationId: putTraderPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trader/runs\n  method: get\n  operationId: getTraderRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brokers\n  method: get\n  operationId: getBrokers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/brokers/supported\n  method: get\n  operationId: getBrokersSupported\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brokers/alpaca/authorize\n  method: get\n  operationId: getBrokersAlpacaAuthorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brokers/alpaca/callback\n  method: get\n  operationId: getBrokersAlpacaCallback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brokers/crypto-spot-base/connect\n  method: post\n  operationId: postBrokersCryptoSpotBaseConnect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brokers/hyperliquid/provision\n  method: post\n  operationId: postBrokersHyperliquidProvision\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brokers/{id}/confirm-approval\n  method: post\n  operationId: postBrokersIdConfirmApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brokers/{id}/rotate-withdrawal-address\n  method: post\n\
  \  operationId: postBrokersIdRotateWithdrawalAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brokers/{id}/withdraw\n  method: post\n  operationId: postBrokersIdWithdraw\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/proof/polymarket\n  method: get\n  operationId: getProofPolymarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/proof/summary\n\
  \  method: get\n  operationId: getProofSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/proof/trades\n  method: get\n  operationId: getProofTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/proof/calibration\n  method: get\n  operationId: getProofCalibration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leaderboard\n  method: get\n  operationId: getLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leaderboard.html\n  method: get\n  operationId: getLeaderboardHtml\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/marketintell-ai/agentic-access/marketintell-ai-agentic-access.yml
summary_line: 76 operations · 31 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Market Intelligence
- Cryptocurrency
- Stocks
- Trading Signals
---
