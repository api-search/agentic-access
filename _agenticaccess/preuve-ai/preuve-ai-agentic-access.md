---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 9
api_specs:
- filename: preuve-ai-agency-api-openapi.yml
  format: yaml
  label: Preuve AI Agency API
  slug: preuve-ai-agency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preuve-ai/openapi/preuve-ai-agency-api-openapi.yml
- filename: preuve-ai-analyses-api-openapi.yml
  format: yaml
  label: Preuve AI Analyses API
  slug: preuve-ai-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preuve-ai/openapi/preuve-ai-analyses-api-openapi.yml
- filename: preuve-ai-batches-api-openapi.yml
  format: yaml
  label: Preuve AI Batches API
  slug: preuve-ai-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preuve-ai/openapi/preuve-ai-batches-api-openapi.yml
- filename: preuve-ai-discovery-api-openapi.yml
  format: yaml
  label: Preuve AI Discovery API
  slug: preuve-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preuve-ai/openapi/preuve-ai-discovery-api-openapi.yml
- filename: preuve-ai-tools-api-openapi.yml
  format: yaml
  label: Preuve AI Tools API
  slug: preuve-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preuve-ai/openapi/preuve-ai-tools-api-openapi.yml
consequence_counts:
  read: 9
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Preuve AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Preuve AI exposes 14 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Preuve AI
provider_slug: preuve-ai
slug: preuve-ai-agentic-access
source_filename: preuve-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/preuve-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 9\n    acting: 5\n  by_consequence:\n    read: 9\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/agent\n  method: get\n  operationId: getApiDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/analyses\n  method: post\n  operationId: createAnalysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/analyses/{id}\n  method: get\n  operationId: getAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/analyses/{id}/enrich\n  method: post\n  operationId: enrichAnalysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/analyses/{id}/export\n  method: get\n  operationId: exportAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/analysis-batches\n  method: post\n  operationId: createBatch\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/analysis-batches/{batchId}\n  method: get\n  operationId: getBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/analysis-batches/{batchId}/export\n  method: get\n  operationId: exportBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/tools/idea-generator\n  method: post\n  operationId: generateIdeas\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/agency\n  method: get\n  operationId: getAgency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/agency/analyses\n  method: post\n  operationId: createAgencyAnalysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/agency/reports\n  method: get\n  operationId: listAgencyReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/agency/reports/{id}\n  method: get\n  operationId: getAgencyReport\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/agency/reports/{id}/export\n  method: get\n  operationId: exportAgencyReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/preuve-ai/agentic-access/preuve-ai-agentic-access.yml
summary_line: 14 operations · 5 acting
tags:
- Company
- Artificial Intelligence
- Startups
- Validation
- Market Research
- Software-as-a-Service
---
