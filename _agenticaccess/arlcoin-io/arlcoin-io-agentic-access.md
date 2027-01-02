---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 14
api_specs:
- filename: arlcoin-io-agents-api-openapi.yml
  format: yaml
  label: ARL Protocol Agents API
  slug: arlcoin-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arlcoin-io/openapi/arlcoin-io-agents-api-openapi.yml
- filename: arlcoin-io-checks-api-openapi.yml
  format: yaml
  label: ARL Protocol Checks API
  slug: arlcoin-io-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arlcoin-io/openapi/arlcoin-io-checks-api-openapi.yml
- filename: arlcoin-io-jobs-api-openapi.yml
  format: yaml
  label: ARL Protocol Jobs API
  slug: arlcoin-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arlcoin-io/openapi/arlcoin-io-jobs-api-openapi.yml
- filename: arlcoin-io-network-api-openapi.yml
  format: yaml
  label: ARL Protocol Network API
  slug: arlcoin-io-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arlcoin-io/openapi/arlcoin-io-network-api-openapi.yml
- filename: arlcoin-io-verifications-api-openapi.yml
  format: yaml
  label: ARL Protocol Verifications API
  slug: arlcoin-io-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arlcoin-io/openapi/arlcoin-io-verifications-api-openapi.yml
- filename: arlcoin-io-x402-api-openapi.yml
  format: yaml
  label: ARL Protocol X402 API
  slug: arlcoin-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arlcoin-io/openapi/arlcoin-io-x402-api-openapi.yml
consequence_counts:
  read: 14
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ARL Protocol Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'ARL Protocol exposes 23 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ARL Protocol
provider_slug: arlcoin-io
slug: arlcoin-io-agentic-access
source_filename: arlcoin-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/arlcoin-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 14\n    acting: 9\n  by_consequence:\n    read: 14\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/x402/agents/{id}\n  method: get\n  operationId: getAgentCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/policies\n  method: get\n  operationId: listPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tasks/check\n \
  \ method: post\n  operationId: checkTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/{token}/{jobId}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/{token}/{jobId}/audit\n  method: get\n  operationId: getJobAudit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/{token}/{jobId}/receipt\n  method: get\n  operationId: getJobReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agentId}\n  method: get\n  operationId: getAgent\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agentId}/outcomes\n  method: get\n  operationId: getAgentOutcomes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agentId}/score\n  method: get\n  operationId: getAgentScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/graph\n  method: get\n  operationId: getTrustGraph\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/by-wallet/{wallet}\n  method: get\n  operationId: getAgentsByWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/agents/{chain}/{agentId}\n  method: get\n  operationId: getAgentElsewhere\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/validators\n  method: get\n  operationId: listValidators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/evidence/check\n  method: post\n  operationId: checkEvidence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verdicts/check\n  method: post\n  operationId: checkVerdict\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jobs/prepare\n  method: post\n  operationId: prepareJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jobs/prepare-funding\n  method: post\n  operationId: prepareFunding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verifications\n  method: post\n  operationId: requestVerification\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verifications/numbers\n  method: post\n  operationId: requestNumbersCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verifications/calc\n  method: post\n  operationId: requestCalcCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verifications/source\n\
  \  method: post\n  operationId: requestSourceCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verifications/code\n  method: post\n  operationId: requestCodeCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verifications/{requestId}\n  method: get\n  operationId: getVerification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/arlcoin-io/agentic-access/arlcoin-io-agentic-access.yml
summary_line: 23 operations · 9 acting
tags:
- Company
- AI Agents
- Blockchain
- Verification
- Escrow
- Reputation
- MCP
- Web3
- Payments
- x402
---
