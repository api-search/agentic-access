---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 10
api_specs:
- filename: magicmaster-pro-agents-api-openapi.yml
  format: yaml
  label: Magic Master Agents API
  slug: magicmaster-pro-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmaster-pro/openapi/magicmaster-pro-agents-api-openapi.yml
- filename: magicmaster-pro-auth-api-openapi.yml
  format: yaml
  label: Magic Master Auth API
  slug: magicmaster-pro-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmaster-pro/openapi/magicmaster-pro-auth-api-openapi.yml
- filename: magicmaster-pro-health-api-openapi.yml
  format: yaml
  label: Magic Master Health API
  slug: magicmaster-pro-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmaster-pro/openapi/magicmaster-pro-health-api-openapi.yml
- filename: magicmaster-pro-mastering-api-openapi.yml
  format: yaml
  label: Magic Master Mastering API
  slug: magicmaster-pro-mastering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmaster-pro/openapi/magicmaster-pro-mastering-api-openapi.yml
- filename: magicmaster-pro-presets-api-openapi.yml
  format: yaml
  label: Magic Master Presets API
  slug: magicmaster-pro-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmaster-pro/openapi/magicmaster-pro-presets-api-openapi.yml
- filename: magicmaster-pro-tokens-api-openapi.yml
  format: yaml
  label: Magic Master Tokens API
  slug: magicmaster-pro-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmaster-pro/openapi/magicmaster-pro-tokens-api-openapi.yml
- filename: magicmaster-pro-version-api-openapi.yml
  format: yaml
  label: Magic Master Version API
  slug: magicmaster-pro-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmaster-pro/openapi/magicmaster-pro-version-api-openapi.yml
consequence_counts:
  read: 10
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Magic Master Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'Magic Master exposes 22 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Magic Master
provider_slug: magicmaster-pro
slug: magicmaster-pro-agentic-access
source_filename: magicmaster-pro-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/magicmaster-pro-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 10\n    acting: 12\n  by_consequence:\n    read: 10\n    write: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /api/tokens/packages\n  method: get\n  operationId: api_tokens_packages_api_tokens_packages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/presets\n  method: get\n  operationId: get_presets_api_presets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/auth/register\n  method: post\n  operationId: api_auth_register_api_auth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/login\n  method: post\n  operationId: api_auth_login_api_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/master\n  method: post\n  operationId: api_master_v2_api_v2_master_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/batch\n  method: post\n  operationId: api_v2_batch_api_v2_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/master/stems\n  method: post\n  operationId: api_v2_master_stems_api_v2_master_stems_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/keybpm\n  method: post\n  operationId: api_v2_keybpm_api_v2_keybpm_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/multipreview\n  method: post\n  operationId: api_v2_multipreview_api_v2_multipreview_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/master/preview/{job_id}/{style}\n  method: get\n  operationId: api_master_preview_api_master_preview__job_id___style__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/clean\n  method: post\n  operationId: api_v2_clean_api_v2_clean_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/master/auto\n  method: post\n  operationId: api_v2_master_auto_api_v2_master_auto_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/chain/default\n  method: get\n  operationId: api_v2_chain_default_api_v2_chain_default_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/analyze\n  method: post\n  operationId: api_v2_analyze_api_v2_analyze_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/reference-match\n  method: post\n  operationId: api_v2_reference_match_api_v2_reference_match_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/master/status/{job_id}\n  method: get\n  operationId: api_master_status_api_master_status__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/master/progress/{job_id}\n  method: get\n  operationId: api_master_progress_sse_api_master_progress__job_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/master/result/{job_id}\n  method: get\n  operationId: api_master_result_api_master_result__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/limits\n  method: get\n  operationId: api_v2_limits_api_v2_limits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/register\n  method: post\n  operationId: agents_register_api_agents_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/version\n  method: get\n  operationId: api_version_api_version_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: api_health_api_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/magicmaster-pro/agentic-access/magicmaster-pro-agentic-access.yml
summary_line: 22 operations · 12 acting
tags:
- Audio
- Artificial Intelligence
- Mastering
- Online Service
- Free
---
