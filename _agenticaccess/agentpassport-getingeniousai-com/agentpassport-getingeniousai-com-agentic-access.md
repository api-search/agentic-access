---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: agentpassport-getingeniousai-com-lookup-api-openapi.yml
  format: yaml
  label: Agent Passport (Ingenious AI) Lookup API
  slug: agentpassport-getingeniousai-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpassport-getingeniousai-com/openapi/agentpassport-getingeniousai-com-lookup-api-openapi.yml
- filename: agentpassport-getingeniousai-com-passports-api-openapi.yml
  format: yaml
  label: Agent Passport (Ingenious AI) Passports API
  slug: agentpassport-getingeniousai-com-passports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpassport-getingeniousai-com/openapi/agentpassport-getingeniousai-com-passports-api-openapi.yml
- filename: agentpassport-getingeniousai-com-reports-api-openapi.yml
  format: yaml
  label: Agent Passport (Ingenious AI) Reports API
  slug: agentpassport-getingeniousai-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpassport-getingeniousai-com/openapi/agentpassport-getingeniousai-com-reports-api-openapi.yml
- filename: agentpassport-getingeniousai-com-usage-api-openapi.yml
  format: yaml
  label: Agent Passport (Ingenious AI) Usage API
  slug: agentpassport-getingeniousai-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpassport-getingeniousai-com/openapi/agentpassport-getingeniousai-com-usage-api-openapi.yml
- filename: agentpassport-getingeniousai-com-verify-api-openapi.yml
  format: yaml
  label: Agent Passport (Ingenious AI) Verify API
  slug: agentpassport-getingeniousai-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpassport-getingeniousai-com/openapi/agentpassport-getingeniousai-com-verify-api-openapi.yml
consequence_counts:
  read: 4
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Agent Passport (Ingenious AI) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Agent Passport (Ingenious AI) exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Agent Passport (Ingenious AI)
provider_slug: agentpassport-getingeniousai-com
slug: agentpassport-getingeniousai-com-agentic-access
source_filename: agentpassport-getingeniousai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/agentpassport-getingeniousai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 4\n    acting: 1\n  by_consequence:\n    read: 4\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/usage\n  method: get\n  operationId: api_usage_api_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify/{public_id}\n  method: get\n  operationId: api_verify_api_v1_verify__public_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /api/v1/lookup\n  method: get\n  operationId: api_lookup_api_v1_lookup_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports\n  method: post\n  operationId: file_report_api_v1_reports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/passports/{public_id}/history\n  method: get\n  operationId: api_history_api_v1_passports__public_id__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/agentpassport-getingeniousai-com/agentic-access/agentpassport-getingeniousai-com-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Company
- Artificial Intelligence
- Identity
- Registry
- Verification
---
