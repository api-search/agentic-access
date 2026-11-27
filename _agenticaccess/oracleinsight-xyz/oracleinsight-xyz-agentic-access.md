---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: oracleinsight-xyz-mcp-api-openapi.yml
  format: yaml
  label: Insight MCP API
  slug: oracleinsight-xyz-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracleinsight-xyz/openapi/oracleinsight-xyz-mcp-api-openapi.yml
- filename: oracleinsight-xyz-safety-api-openapi.yml
  format: yaml
  label: Insight Safety API
  slug: oracleinsight-xyz-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracleinsight-xyz/openapi/oracleinsight-xyz-safety-api-openapi.yml
consequence_counts:
  read: 3
  safety-critical: 2
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Insight Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/mcp/mpp
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/safety/decision-input/verify
operation_count: 6
overview: 'Insight exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 1 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Insight
provider_slug: oracleinsight-xyz
slug: oracleinsight-xyz-agentic-access
source_filename: oracleinsight-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/oracleinsight-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 3\n    acting: 3\n  by_consequence:\n    read: 3\n    safety-critical: 2\n    write: 1\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/safety/decision-input/verify\n  method: get\n  operationId: decisionInputAttestationDescriptor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/safety/decision-input/verify\n  method: post\n  operationId: verifyDecisionInputAssessment\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/safety/pre-trade\n  method: get\n  operationId: preTradeSafetyCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/safety/preflight\n  method: get\n  operationId: executionPreflight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: mcpToolCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /api/mcp/mpp\n  method: post\n  operationId: mppMcpPreTradeSafetyCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/oracleinsight-xyz/agentic-access/oracleinsight-xyz-agentic-access.yml
summary_line: 6 operations · 3 acting · 2 human-in-the-loop
tags:
- Artificial Intelligence
- Oracle
- Risk Intelligence
- DeFi
- Data Integrity
---
