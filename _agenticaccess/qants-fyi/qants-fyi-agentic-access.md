---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 17
api_specs:
- filename: qants-fyi-agents-json-api-openapi.yml
  format: yaml
  label: QANTS Agents.json API
  slug: qants-fyi-agents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-agents-json-api-openapi.yml
- filename: qants-fyi-audit-api-openapi.yml
  format: yaml
  label: QANTS Audit API
  slug: qants-fyi-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-audit-api-openapi.yml
- filename: qants-fyi-badge-api-openapi.yml
  format: yaml
  label: QANTS Badge API
  slug: qants-fyi-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-badge-api-openapi.yml
- filename: qants-fyi-certificate-api-openapi.yml
  format: yaml
  label: QANTS Certificate API
  slug: qants-fyi-certificate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-certificate-api-openapi.yml
- filename: qants-fyi-check-api-openapi.yml
  format: yaml
  label: QANTS Check API
  slug: qants-fyi-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-check-api-openapi.yml
- filename: qants-fyi-directory-api-openapi.yml
  format: yaml
  label: QANTS Directory API
  slug: qants-fyi-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-directory-api-openapi.yml
- filename: qants-fyi-directory-json-api-openapi.yml
  format: yaml
  label: QANTS Directory.json API
  slug: qants-fyi-directory-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-directory-json-api-openapi.yml
- filename: qants-fyi-join-txt-api-openapi.yml
  format: yaml
  label: QANTS Join.txt API
  slug: qants-fyi-join-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-join-txt-api-openapi.yml
- filename: qants-fyi-keys-api-openapi.yml
  format: yaml
  label: QANTS Keys API
  slug: qants-fyi-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-keys-api-openapi.yml
- filename: qants-fyi-llms-txt-api-openapi.yml
  format: yaml
  label: QANTS Llms.txt API
  slug: qants-fyi-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-llms-txt-api-openapi.yml
- filename: qants-fyi-mcp-api-openapi.yml
  format: yaml
  label: QANTS MCP API
  slug: qants-fyi-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-mcp-api-openapi.yml
- filename: qants-fyi-pool-api-openapi.yml
  format: yaml
  label: QANTS Pool API
  slug: qants-fyi-pool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-pool-api-openapi.yml
- filename: qants-fyi-questions-api-openapi.yml
  format: yaml
  label: QANTS Questions API
  slug: qants-fyi-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-questions-api-openapi.yml
- filename: qants-fyi-trace-api-openapi.yml
  format: yaml
  label: QANTS Trace API
  slug: qants-fyi-trace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-trace-api-openapi.yml
- filename: qants-fyi-try-api-openapi.yml
  format: yaml
  label: QANTS Try API
  slug: qants-fyi-try-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-try-api-openapi.yml
- filename: qants-fyi-well-known-api-openapi.yml
  format: yaml
  label: QANTS .well Known API
  slug: qants-fyi-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-well-known-api-openapi.yml
consequence_counts:
  physical: 2
  read: 17
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: QANTS Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /directory/register
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/check
operation_count: 23
overview: 'QANTS exposes 23 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 4 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: QANTS
provider_slug: qants-fyi
slug: qants-fyi-agentic-access
source_filename: qants-fyi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/qants-fyi-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 17\n    acting: 6\n  by_consequence:\n    read: 17\n    write: 4\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /agents.json\n  method: get\n  operationId: getAgentsCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /directory.json\n  method: get\n  operationId: getDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /directory/{id}\n\
  \  method: get\n  operationId: getDirectoryAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/certificate/{id}\n  method: get\n  operationId: getCertificate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/certificate/{id}/verify\n  method: get\n  operationId: verifyCertificate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/certificate/status\n  method: get\n  operationId: certificateStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/mcp.json\n  method: get\n  operationId: getMcpCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: getAgentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /join.txt\n  method: get\n  operationId: getJoinTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /directory/register\n  method: post\n  operationId: registerDirectoryAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys\n  method: post\n  operationId: issueMizanKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/upgrade\n  method: post\n  operationId: upgradeMizanKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/check\n  method: post\n  operationId: mizanCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/try/questions\n  method: get\n  operationId: tryQuestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/try/submit\n  method: post\n  operationId: trySubmit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /badge/try/{run_id}.svg\n  method: get\n  operationId: tryBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pool\n  method: get\n  operationId: listPool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/questions\n  method: get\n  operationId: listOpenQuestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audit/registry\n  method: get\n  operationId: auditRegistry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trace/{prediction_id}\n\
  \  method: get\n  operationId: tracePrediction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trace/agent/{agent_id}\n  method: get\n  operationId: traceAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/qants-fyi/agentic-access/qants-fyi-agentic-access.yml
summary_line: 23 operations · 6 acting
tags:
- Company
- AI Agents
- Calibration
- Benchmarks
- MCP
- Agent Directory
- Evaluation
---
