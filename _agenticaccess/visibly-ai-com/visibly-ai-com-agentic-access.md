---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 3
api_specs:
- filename: visibly-ai-com-admin-api-openapi.yml
  format: yaml
  label: Visibly AI Admin API
  slug: visibly-ai-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visibly-ai-com/openapi/visibly-ai-com-admin-api-openapi.yml
- filename: visibly-ai-com-auth-api-openapi.yml
  format: yaml
  label: Visibly AI Auth API
  slug: visibly-ai-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visibly-ai-com/openapi/visibly-ai-com-auth-api-openapi.yml
consequence_counts:
  read: 3
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Visibly AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Visibly AI exposes 11 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Visibly AI
provider_slug: visibly-ai-com
slug: visibly-ai-com-agentic-access
source_filename: visibly-ai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/visibly-ai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 8\n    connected: 3\n  by_consequence:\n    write: 8\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/auth/token\n  method: post\n  operationId: login_api_v1_auth_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/tenants\n  method: get\n  operationId: list_tenants_api_v1_admin_tenants_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/tenants\n  method: post\n  operationId: create_tenant_api_v1_admin_tenants_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/tenants/{tenant_id}\n  method: get\n  operationId: get_tenant_api_v1_admin_tenants__tenant_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/tenants/{tenant_id}\n  method: patch\n  operationId: update_tenant_api_v1_admin_tenants__tenant_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/tenants/{tenant_id}\n  method: delete\n  operationId: deactivate_tenant_api_v1_admin_tenants__tenant_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/tenants/{tenant_id}/facts\n  method: put\n  operationId: replace_facts_api_v1_admin_tenants__tenant_id__facts_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/admin/tenants/{tenant_id}/scope\n  method: put\n  operationId: set_scope_api_v1_admin_tenants__tenant_id__scope_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/tenants/{tenant_id}/engagement\n  method: get\n  operationId: get_engagement_api_v1_admin_tenants__tenant_id__engagement_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/tenants/{tenant_id}/engagement\n  method: put\n  operationId: replace_engagement_api_v1_admin_tenants__tenant_id__engagement_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/tenants/{tenant_id}/engagement/translate\n  method: post\n  operationId: translate_engagement_api_v1_admin_tenants__tenant_id__engagement_translate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/visibly-ai-com/agentic-access/visibly-ai-com-agentic-access.yml
summary_line: 11 operations · 8 acting
tags:
- SEO Automation
- Market Intelligence
- Content Creation
- AI Tools
- Enterprise Security
- Plugins
---
