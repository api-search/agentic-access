---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 7
api_specs:
- filename: domainguard-getingeniousai-com-actions-api-openapi.yml
  format: yaml
  label: DomainGuard (Ingenious AI) Actions API
  slug: domainguard-getingeniousai-com-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domainguard-getingeniousai-com/openapi/domainguard-getingeniousai-com-actions-api-openapi.yml
- filename: domainguard-getingeniousai-com-events-api-openapi.yml
  format: yaml
  label: DomainGuard (Ingenious AI) Events API
  slug: domainguard-getingeniousai-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domainguard-getingeniousai-com/openapi/domainguard-getingeniousai-com-events-api-openapi.yml
- filename: domainguard-getingeniousai-com-health-api-openapi.yml
  format: yaml
  label: DomainGuard (Ingenious AI) Health API
  slug: domainguard-getingeniousai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domainguard-getingeniousai-com/openapi/domainguard-getingeniousai-com-health-api-openapi.yml
- filename: domainguard-getingeniousai-com-scans-api-openapi.yml
  format: yaml
  label: DomainGuard (Ingenious AI) Scans API
  slug: domainguard-getingeniousai-com-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domainguard-getingeniousai-com/openapi/domainguard-getingeniousai-com-scans-api-openapi.yml
- filename: domainguard-getingeniousai-com-usage-api-openapi.yml
  format: yaml
  label: DomainGuard (Ingenious AI) Usage API
  slug: domainguard-getingeniousai-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domainguard-getingeniousai-com/openapi/domainguard-getingeniousai-com-usage-api-openapi.yml
consequence_counts:
  read: 7
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DomainGuard (Ingenious AI) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'DomainGuard (Ingenious AI) exposes 8 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DomainGuard (Ingenious AI)
provider_slug: domainguard-getingeniousai-com
slug: domainguard-getingeniousai-com-agentic-access
source_filename: domainguard-getingeniousai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/domainguard-getingeniousai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 7\n    acting: 1\n  by_consequence:\n    read: 7\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: apigw_health_api_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/scans\n  method: post\n  operationId: apigw_create_scan_api_v1_scans_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/scans\n  method: get\n  operationId: apigw_list_scans_api_v1_scans_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/scans/{job_id}\n  method: get\n  operationId: apigw_get_scan_api_v1_scans__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  operationId: apigw_usage_api_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events\n  method: get\n  operationId: api_v1_events_api_v1_events_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/{event_id}\n  method: get\n  operationId: api_v1_event_api_v1_events__event_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/actions\n  method: get\n  operationId: api_v1_actions_api_v1_actions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/domainguard-getingeniousai-com/agentic-access/domainguard-getingeniousai-com-agentic-access.yml
summary_line: 8 operations · 1 acting
tags:
- Domain Impersonation
- Certificate Transparency
- Typosquat Monitoring
- DNS CAA
- Phishing Defense
- Small Business Security
---
