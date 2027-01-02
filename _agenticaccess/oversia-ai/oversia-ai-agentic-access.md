---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 9
api_specs:
- filename: oversia-ai-approvals-api-openapi.yml
  format: yaml
  label: Oversia Approvals API
  slug: oversia-ai-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-approvals-api-openapi.yml
- filename: oversia-ai-decisions-api-openapi.yml
  format: yaml
  label: Oversia Decisions API
  slug: oversia-ai-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-decisions-api-openapi.yml
- filename: oversia-ai-evidence-api-openapi.yml
  format: yaml
  label: Oversia Evidence API
  slug: oversia-ai-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-evidence-api-openapi.yml
- filename: oversia-ai-gate-api-openapi.yml
  format: yaml
  label: Oversia Gate API
  slug: oversia-ai-gate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-gate-api-openapi.yml
- filename: oversia-ai-reports-api-openapi.yml
  format: yaml
  label: Oversia Reports API
  slug: oversia-ai-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-reports-api-openapi.yml
- filename: oversia-ai-systems-api-openapi.yml
  format: yaml
  label: Oversia Systems API
  slug: oversia-ai-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-systems-api-openapi.yml
- filename: oversia-ai-usage-api-openapi.yml
  format: yaml
  label: Oversia Usage API
  slug: oversia-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-usage-api-openapi.yml
- filename: oversia-ai-verify-api-openapi.yml
  format: yaml
  label: Oversia Verify API
  slug: oversia-ai-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-verify-api-openapi.yml
- filename: oversia-ai-webhooks-api-openapi.yml
  format: yaml
  label: Oversia Webhooks API
  slug: oversia-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-webhooks-api-openapi.yml
consequence_counts:
  read: 9
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Oversia Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Oversia exposes 17 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Oversia
provider_slug: oversia-ai
slug: oversia-ai-agentic-access
source_filename: oversia-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/oversia-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    acting: 8\n    connected: 9\n  by_consequence:\n    write: 8\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/decisions\n  method: post\n  operationId: logDecision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decisions\n  method: get\n  operationId: listDecisions\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decisions/{id}\n  method: get\n  operationId: getDecision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decisions/{id}/review\n  method: post\n  operationId: reviewDecision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/systems\n  method: get\n  operationId: listSystems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/systems\n  method: post\n  operationId: createSystem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/systems/{system}/limits\n  method: get\n  operationId: listLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/systems/{system}/limits\n  method: post\n  operationId: addLimit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/systems/{system}\n  method: patch\n  operationId: updateSystem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evidence\n  method: get\n  operationId: evidencePack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: addWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gate\n  method: post\n  operationId: gate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/gate/{id}\n  method: get\n  operationId: collectGate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/{month}\n  method: get\n  operationId: monthlyReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/approvals/verify\n  method: post\n  operationId: verifyApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/verify/{id}\n  method: get\n  operationId: verify\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/oversia-ai/agentic-access/oversia-ai-agentic-access.yml
summary_line: 17 operations · 8 acting
tags:
- Company
- Artificial Intelligence
- AI Governance
- Compliance
- EU AI Act
- Human-in-the-loop
- MCP
- Agents
- Audit Trail
- Approvals
---
