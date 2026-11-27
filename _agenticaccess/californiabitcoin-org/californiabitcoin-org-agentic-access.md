---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 7
api_specs:
- filename: californiabitcoin-org-a2a-api-openapi.yml
  format: yaml
  label: California Bitcoin A2a API
  slug: californiabitcoin-org-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/californiabitcoin-org/openapi/californiabitcoin-org-a2a-api-openapi.yml
- filename: californiabitcoin-org-agent-api-openapi.yml
  format: yaml
  label: California Bitcoin Agent API
  slug: californiabitcoin-org-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/californiabitcoin-org/openapi/californiabitcoin-org-agent-api-openapi.yml
- filename: californiabitcoin-org-mcp-api-openapi.yml
  format: yaml
  label: California Bitcoin MCP API
  slug: californiabitcoin-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/californiabitcoin-org/openapi/californiabitcoin-org-mcp-api-openapi.yml
consequence_counts:
  physical: 1
  read: 7
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: California Bitcoin Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent/v1/select-product
operation_count: 17
overview: 'California Bitcoin exposes 17 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: California Bitcoin
provider_slug: californiabitcoin-org
slug: californiabitcoin-org-agentic-access
source_filename: californiabitcoin-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/californiabitcoin-org-a2a-api-openapi.yml, openapi/californiabitcoin-org-agent-api-openapi.yml,\n  openapi/californiabitcoin-org-mcp-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    acting: 10\n    connected: 7\n  by_consequence:\n    write: 9\n    read: 7\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /a2a\n  method: post\n  operationId: californiaBitcoinA2a\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /api/agent/v1\n  method: get\n  operationId: getAgentCommerceCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/start\n  method: post\n  operationId: startBitcoinResearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/select-product\n  method: post\n  operationId: selectBitcoinResearchProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /api/agent/v1/search\n  method: get\n  operationId: searchBitcoinKnowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/topic/{id}\n  method: get\n  operationId: getBitcoinTopic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/answer\n  method: post\n  operationId: answerBitcoinQuestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/answer-question\n  method: post\n  operationId: answerBitcoinQuestionWithEvidence\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/checkpoint\n  method: post\n  operationId: checkBitcoinEvidenceCheckpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/verify-claim\n  method: post\n  operationId: verifyBitcoinClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/evidence-pack\n  method: post\n  operationId: getBitcoinEvidencePack\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/timeline\n  method: post\n  operationId: buildBitcoinTimeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/deep-ground\n  method: post\n  operationId: deepGroundBitcoin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/batch\n  method: post\n  operationId: batchBitcoinResearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/coverage\n  method: get\n  operationId: getBitcoinKnowledgeCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/sources\n  method: get\n  operationId: listBitcoinSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: californiaBitcoinMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/californiabitcoin-org/agentic-access/californiabitcoin-org-agentic-access.yml
summary_line: 17 operations · 10 acting
tags:
- Bitcoin
- Education
- Cryptocurrency
- Learning
- Community
---
