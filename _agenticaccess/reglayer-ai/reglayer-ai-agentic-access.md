---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 7
api_specs:
- filename: reglayer-ai-agent-api-openapi.yml
  format: yaml
  label: RegLayer Agent API
  slug: reglayer-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reglayer-ai/openapi/reglayer-ai-agent-api-openapi.yml
consequence_counts:
  physical: 2
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RegLayer Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent/v1/checks
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent/v1/instant-briefs
operation_count: 9
overview: 'RegLayer exposes 9 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RegLayer
provider_slug: reglayer-ai
slug: reglayer-ai-agentic-access
source_filename: reglayer-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/reglayer-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 7\n    acting: 2\n  by_consequence:\n    read: 7\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/agent/v1/products\n  method: get\n  operationId: listAgentProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/instant-briefs\n  method: post\n  operationId: purchaseInstantBrief\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/instant-briefs/{order_id}\n  method: get\n  operationId: getInstantBriefStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/instant-briefs/{order_id}/result\n  method: get\n  operationId: getInstantBriefResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/instant-briefs/{order_id}/pdf\n  method: get\n  operationId: downloadInstantBriefPdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/checks\n  method: post\n  operationId:\
  \ purchaseRegLayerCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/checks/{check_order_id}\n  method: get\n  operationId: getRegLayerCheckStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/checks/{check_order_id}/result\n  method: get\n  operationId: getRegLayerCheckResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/checks/{check_order_id}/pdf\n  method: get\n  operationId: downloadRegLayerCheckPdf\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/reglayer-ai/agentic-access/reglayer-ai-agentic-access.yml
summary_line: 9 operations · 2 acting
tags:
- Data
- Artificial Intelligence
- Regulatory
- Compliance
- Data Center
---
