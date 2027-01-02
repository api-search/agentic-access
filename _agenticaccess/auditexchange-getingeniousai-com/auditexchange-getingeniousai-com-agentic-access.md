---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 5
api_specs:
- filename: auditexchange-getingeniousai-com-auditexchange-openapi.yml
  format: yaml
  label: AI Audit Exchange API
  slug: ai-audit-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auditexchange-getingeniousai-com/openapi/auditexchange-getingeniousai-com-auditexchange-openapi.yml
- filename: auditexchange-getingeniousai-com-admt-openapi.yml
  format: yaml
  label: ADMT API
  slug: admt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auditexchange-getingeniousai-com/openapi/auditexchange-getingeniousai-com-admt-openapi.yml
- filename: auditexchange-getingeniousai-com-agentblock-openapi.yml
  format: yaml
  label: AgentBlock API
  slug: agentblock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auditexchange-getingeniousai-com/openapi/auditexchange-getingeniousai-com-agentblock-openapi.yml
consequence_counts:
  read: 5
  safety-critical: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: AI Audit Exchange (Ingenious AI) Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/keys/{key_id}/revoke
operation_count: 7
overview: 'AI Audit Exchange (Ingenious AI) exposes 7 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 1 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AI Audit Exchange (Ingenious AI)
provider_slug: auditexchange-getingeniousai-com
slug: auditexchange-getingeniousai-com-agentic-access
source_filename: auditexchange-getingeniousai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/auditexchange-getingeniousai-com-admt-openapi.json, openapi/auditexchange-getingeniousai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 5\n    acting: 2\n  by_consequence:\n    read: 5\n    write: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/usage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rooms\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rooms/{public_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/keys\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/keys/{key_id}/revoke\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/auditexchange-getingeniousai-com/agentic-access/auditexchange-getingeniousai-com-agentic-access.yml
summary_line: 7 operations · 2 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Audit
- Platform
- California
---
