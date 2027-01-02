---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 22
api_specs:
- filename: roundhouseai-io-account-api-openapi.yml
  format: yaml
  label: Roundhouse Account API
  slug: roundhouseai-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-account-api-openapi.yml
- filename: roundhouseai-io-capabilities-api-openapi.yml
  format: yaml
  label: Roundhouse Capabilities API
  slug: roundhouseai-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-capabilities-api-openapi.yml
- filename: roundhouseai-io-discovery-api-openapi.yml
  format: yaml
  label: Roundhouse Discovery API
  slug: roundhouseai-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-discovery-api-openapi.yml
- filename: roundhouseai-io-entities-api-openapi.yml
  format: yaml
  label: Roundhouse Entities API
  slug: roundhouseai-io-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-entities-api-openapi.yml
- filename: roundhouseai-io-kya-api-openapi.yml
  format: yaml
  label: Roundhouse KYA API
  slug: roundhouseai-io-kya-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-kya-api-openapi.yml
- filename: roundhouseai-io-mcp-api-openapi.yml
  format: yaml
  label: Roundhouse MCP API
  slug: roundhouseai-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-mcp-api-openapi.yml
- filename: roundhouseai-io-settlements-api-openapi.yml
  format: yaml
  label: Roundhouse Settlements API
  slug: roundhouseai-io-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-settlements-api-openapi.yml
- filename: roundhouseai-io-sql-api-openapi.yml
  format: yaml
  label: Roundhouse SQL API
  slug: roundhouseai-io-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-sql-api-openapi.yml
- filename: roundhouseai-io-telemetry-api-openapi.yml
  format: yaml
  label: Roundhouse Telemetry API
  slug: roundhouseai-io-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-telemetry-api-openapi.yml
- filename: roundhouseai-io-x402-api-openapi.yml
  format: yaml
  label: Roundhouse X402 API
  slug: roundhouseai-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-x402-api-openapi.yml
consequence_counts:
  read: 22
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Roundhouse Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'Roundhouse exposes 26 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Roundhouse
provider_slug: roundhouseai-io
slug: roundhouseai-io-agentic-access
source_filename: roundhouseai-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/roundhouseai-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 22\n    acting: 4\n  by_consequence:\n    read: 22\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flows\n  method: get\n  operationId: getFlows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions\n  method: get\n  operationId: getTransactions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{wallet}/settlements\n  method: get\n  operationId: getEntitySettlements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{wallet}\n  method: get\n  operationId: getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /merchants/{wallet}\n  method: get\n  operationId: getMerchant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents\n  method: get\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /wallets\n  method: get\n  operationId: listWallets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leaderboard\n  method: get\n  operationId: getLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/feedback\n  method: get\n  operationId: getAgentFeedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /endpoints\n  method: get\n  operationId: listEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /unified\n  method: get\n  operationId: listCapabilities\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /unified/{slug}\n  method: get\n  operationId: getCapability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /unified/{slug}/recommend\n  method: get\n  operationId: recommendCapabilityOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilitators\n  method: get\n  operationId: listFacilitators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /graph\n  method: get\n  operationId: getGraph\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/coverage\n  method:\
  \ get\n  operationId: getCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /telemetry\n  method: post\n  operationId: ingestTelemetry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sql\n  method: post\n  operationId: runSql\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kya/{digest}\n  method: get\n  operationId: getAttestation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kya/agents/{wallet}\n  method: get\n  operationId: listAgentAttestations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kya/verify\n  method: post\n  operationId: verifyAttestation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /queries/{slug}/results\n\
  \  method: get\n  operationId: runSavedQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /test/x402\n  method: get\n  operationId: testX402\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topup\n  method: get\n  operationId: topupQueryUnits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/roundhouseai-io/agentic-access/roundhouseai-io-agentic-access.yml
summary_line: 26 operations · 4 acting
tags:
- Agentic Payments
- On-chain Identity
- TrustLayer
- Analytics
---
