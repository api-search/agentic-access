---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 7
api_specs:
- filename: professionalaiagents-com-public-api-api-openapi.yml
  format: yaml
  label: Professional AI Agents LLC Public API
  slug: professionalaiagents-com-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/professionalaiagents-com/openapi/professionalaiagents-com-public-api-api-openapi.yml
consequence_counts:
  read: 7
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Professional AI Agents LLC Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Professional AI Agents LLC exposes 8 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Professional AI Agents LLC
provider_slug: professionalaiagents-com
slug: professionalaiagents-com-agentic-access
source_filename: professionalaiagents-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/seneca-research-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 1\n    connected: 7\n  by_consequence:\n    write: 1\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/research\n  method: post\n  operationId: create_research_v1_research_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/research/{run_id}\n  method: get\n  operationId: get_research_v1_research__run_id__get\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/{run_id}/result\n  method: get\n  operationId: get_research_result_v1_research__run_id__result_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/{run_id}/responses\n  method: get\n  operationId: list_research_responses_v1_research__run_id__responses_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/{run_id}/responses/text\n  method: get\n  operationId: get_research_response_text_v1_research__run_id__responses_text_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/{run_id}/responses/export\n\
  \  method: get\n  operationId: export_research_responses_v1_research__run_id__responses_export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: get\n  operationId: get_account_v1_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: get_usage_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/professionalaiagents-com/agentic-access/professionalaiagents-com-agentic-access.yml
summary_line: 8 operations · 1 acting
tags:
- Artificial Intelligence
- Automation
- Enterprise
- Digital agents
- B2B
---
