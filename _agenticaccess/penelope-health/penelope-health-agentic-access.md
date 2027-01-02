---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 10
api_specs:
- filename: penelope-health-health-checks-api-openapi.yml
  format: yaml
  label: Penelope Health Health checks API
  slug: penelope-health-health-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penelope-health/openapi/penelope-health-health-checks-api-openapi.yml
- filename: penelope-health-insurance-plans-api-openapi.yml
  format: yaml
  label: Penelope Health Insurance plans API
  slug: penelope-health-insurance-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penelope-health/openapi/penelope-health-insurance-plans-api-openapi.yml
- filename: penelope-health-policies-api-openapi.yml
  format: yaml
  label: Penelope Health Policies API
  slug: penelope-health-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penelope-health/openapi/penelope-health-policies-api-openapi.yml
consequence_counts:
  read: 10
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Penelope Health Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Penelope Health exposes 11 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Penelope Health
provider_slug: penelope-health
slug: penelope-health-agentic-access
source_filename: penelope-health-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/penelope-health-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 10\n    acting: 1\n  by_consequence:\n    read: 10\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/payers\n  method: get\n  operationId: list_payers_v1_payers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lobs\n  method: get\n  operationId: list_lobs_v1_lobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/policies/filter\n\
  \  method: post\n  operationId: list_policies_v1_policies_filter_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/policies/{policy_id}/download-url\n  method: get\n  operationId: get_policy_download_url_v1_policies__policy_id__download_url_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/policies/{policy_id}/criteria-trees\n  method: get\n  operationId: get_policy_criteria_trees_v1_policies__policy_id__criteria_trees_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/policies/{policy_id}\n  method: get\n  operationId: get_policy_v1_policies__policy_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/provider-guidance\n  method: post\n  operationId: get_provider_guidance_v1_provider_guidance_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lobs/resolve\n  method: post\n  operationId: resolve_lob_v1_lobs_resolve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/criteria-trees\n  method: post\n  operationId: get_criteria_trees_v1_criteria_trees_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ready\n  method: get\n  operationId: ready_check_ready_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/penelope-health/agentic-access/penelope-health-agentic-access.yml
summary_line: 11 operations · 1 acting
tags:
- Company
- Healthcare
- Health Insurance
- Payer Policies
- Prior Authorization
- Medical Coverage
- Revenue Cycle Management
- MCP
---
