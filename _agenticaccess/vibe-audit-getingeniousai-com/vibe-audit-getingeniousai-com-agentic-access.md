---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 8
api_specs:
- filename: vibe-audit-getingeniousai-com-audits-api-openapi.yml
  format: yaml
  label: Ingenious AI Audits API
  slug: vibe-audit-getingeniousai-com-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibe-audit-getingeniousai-com/openapi/vibe-audit-getingeniousai-com-audits-api-openapi.yml
- filename: vibe-audit-getingeniousai-com-health-api-openapi.yml
  format: yaml
  label: Ingenious AI Health API
  slug: vibe-audit-getingeniousai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibe-audit-getingeniousai-com/openapi/vibe-audit-getingeniousai-com-health-api-openapi.yml
- filename: vibe-audit-getingeniousai-com-usage-api-openapi.yml
  format: yaml
  label: Ingenious AI Usage API
  slug: vibe-audit-getingeniousai-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibe-audit-getingeniousai-com/openapi/vibe-audit-getingeniousai-com-usage-api-openapi.yml
consequence_counts:
  read: 8
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ingenious AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Ingenious AI exposes 9 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ingenious AI
provider_slug: vibe-audit-getingeniousai-com
slug: vibe-audit-getingeniousai-com-agentic-access
source_filename: vibe-audit-getingeniousai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/vibe-audit-getingeniousai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 8\n    acting: 1\n  by_consequence:\n    read: 8\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: apigw_health_api_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: head\n  operationId: apigw_health_api_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /api/v1/audits\n  method: post\n  operationId: apigw_create_audit_api_v1_audits_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/audits\n  method: head\n  operationId: apigw_list_audits_api_v1_audits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/audits\n  method: get\n  operationId: apigw_list_audits_api_v1_audits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/audits/{job_id}\n  method: head\n  operationId: apigw_get_audit_api_v1_audits__job_id__get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/audits/{job_id}\n  method: get\n  operationId: apigw_get_audit_api_v1_audits__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  operationId: apigw_usage_api_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: head\n  operationId: apigw_usage_api_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vibe-audit-getingeniousai-com/agentic-access/vibe-audit-getingeniousai-com-agentic-access.yml
summary_line: 9 operations · 1 acting
tags:
- Company
- Security
- Artificial Intelligence
- Code Scanning
- Automation
---
