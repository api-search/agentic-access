---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 7
api_specs:
- filename: modulos-ai-booking-api-openapi.yml
  format: yaml
  label: Modulos Booking API
  slug: modulos-ai-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modulos-ai/openapi/modulos-ai-booking-api-openapi.yml
- filename: modulos-ai-evaluation-api-openapi.yml
  format: yaml
  label: Modulos Evaluation API
  slug: modulos-ai-evaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modulos-ai/openapi/modulos-ai-evaluation-api-openapi.yml
- filename: modulos-ai-leads-api-openapi.yml
  format: yaml
  label: Modulos Leads API
  slug: modulos-ai-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modulos-ai/openapi/modulos-ai-leads-api-openapi.yml
consequence_counts:
  read: 7
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Modulos Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Modulos exposes 10 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Modulos
provider_slug: modulos-ai
slug: modulos-ai-agentic-access
source_filename: modulos-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/modulos-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 7\n    acting: 3\n  by_consequence:\n    read: 7\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/capabilities/\n  method: get\n  operationId: getCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/trust/\n  method: get\n  operationId: getTrustEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/comparisons/\n\
  \  method: get\n  operationId: listCompetitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/comparisons/{slug}/\n  method: get\n  operationId: getComparison\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/knowledge/\n  method: get\n  operationId: listKnowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/knowledge/{slug}/\n  method: get\n  operationId: getKnowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/fit/\n  method: post\n  operationId: checkFit\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/slots/\n  method: get\n  operationId: listSlots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/book/\n  method: post\n  operationId: bookSlot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/request-demo/\n  method: post\n  operationId: requestDemo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/modulos-ai/agentic-access/modulos-ai-agentic-access.yml
summary_line: 10 operations · 3 acting
tags:
- Company
- AI Governance
- Enterprise
- ISO 42001
- Risk Management
---
