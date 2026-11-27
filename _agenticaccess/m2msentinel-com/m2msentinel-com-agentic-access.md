---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 16
api_specs:
- filename: m2msentinel-com-capabilities-api-openapi.yml
  format: yaml
  label: M2M Sentinel Capabilities API
  slug: m2msentinel-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m2msentinel-com/openapi/m2msentinel-com-capabilities-api-openapi.yml
- filename: m2msentinel-com-demo-api-openapi.yml
  format: yaml
  label: M2M Sentinel Demo API
  slug: m2msentinel-com-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m2msentinel-com/openapi/m2msentinel-com-demo-api-openapi.yml
- filename: m2msentinel-com-keys-api-openapi.yml
  format: yaml
  label: M2M Sentinel Keys API
  slug: m2msentinel-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m2msentinel-com/openapi/m2msentinel-com-keys-api-openapi.yml
- filename: m2msentinel-com-market-api-openapi.yml
  format: yaml
  label: M2M Sentinel Market API
  slug: m2msentinel-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m2msentinel-com/openapi/m2msentinel-com-market-api-openapi.yml
- filename: m2msentinel-com-mcp-api-openapi.yml
  format: yaml
  label: M2M Sentinel MCP API
  slug: m2msentinel-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m2msentinel-com/openapi/m2msentinel-com-mcp-api-openapi.yml
- filename: m2msentinel-com-onboarding-api-openapi.yml
  format: yaml
  label: M2M Sentinel Onboarding API
  slug: m2msentinel-com-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m2msentinel-com/openapi/m2msentinel-com-onboarding-api-openapi.yml
- filename: m2msentinel-com-operator-api-openapi.yml
  format: yaml
  label: M2M Sentinel Operator API
  slug: m2msentinel-com-operator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m2msentinel-com/openapi/m2msentinel-com-operator-api-openapi.yml
- filename: m2msentinel-com-status-api-openapi.yml
  format: yaml
  label: M2M Sentinel Status API
  slug: m2msentinel-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m2msentinel-com/openapi/m2msentinel-com-status-api-openapi.yml
consequence_counts:
  physical: 2
  read: 16
  safety-critical: 1
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: M2M Sentinel Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/keys/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/subscribe/crypto
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/subscribe/intents
operation_count: 27
overview: 'M2M Sentinel exposes 27 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 8 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: M2M Sentinel
provider_slug: m2msentinel-com
slug: m2msentinel-com-agentic-access
source_filename: m2msentinel-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/m2msentinel-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 16\n    acting: 11\n  by_consequence:\n    read: 16\n    write: 8\n    physical: 2\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operator/rapidapi-proxy-digest\n  method: get\n  operationId: bootstrapRapidApiProxySecretDigest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: getAggregateStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: post\n  operationId: recordAggregateProductEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/demo/audit/{address}\n  method: get\n  operationId: demoAuditContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/plans\n  method: get\n  operationId: getPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/subscribe/free/challenge\n  method: post\n  operationId: createFreeChallenge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscribe/free/claim\n  method: post\n  operationId: claimFreeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscribe/intents\n  method: post\n  operationId: createPurchaseIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n    \
  \  exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscribe/crypto\n  method: post\n  operationId: claimSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audit/{address}\n  method: get\n  operationId: auditContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transaction/preflight\n  method: post\n  operationId: preflightTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/security/score/{address}\n  method: get\n  operationId: getCapabilityScoreLegacyPath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gas/fees\n  method: get\n  operationId: getGasFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dex/metrics\n  method: get\n  operationId: getDexMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/token/price/{symbol}\n  method: get\n  operationId: getTokenPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/whales/signals\n  method: get\n  operationId: getWhaleSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/self\n  method: get\n  operationId: getOwnKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/revoke\n  method: post\n  operationId: revokeOwnKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/keys/recovery/challenge\n  method: post\n  operationId: createPaidKeyRecoveryChallenge\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/recovery/claim\n  method: post\n  operationId: claimPaidKeyRecovery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: postMcpStreamableHttp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId:\
  \ getMcpStreamableHttp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sse\n  method: get\n  operationId: getMcpSseStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages\n  method: post\n  operationId: postMcpJsonRpcMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/samples\n  method: get\n  operationId: listSamples\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sample\n  method: get\n  operationId: getSample\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/m2msentinel-com/agentic-access/m2msentinel-com-agentic-access.yml
summary_line: 27 operations · 11 acting · 1 human-in-the-loop
tags:
- Company
- Integration
- JavaScript
- TypeScript
- Blockchain
---
