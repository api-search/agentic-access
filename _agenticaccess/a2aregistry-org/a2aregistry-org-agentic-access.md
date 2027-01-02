---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 26
api_specs:
- filename: a2aregistry-org-a2a-registry-api-api-openapi.yml
  format: yaml
  label: A2A Registry A2A Registry API
  slug: a2aregistry-org-a2a-registry-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-a2a-registry-api-api-openapi.yml
- filename: a2aregistry-org-admin-api-openapi.yml
  format: yaml
  label: A2A Registry Admin API
  slug: a2aregistry-org-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-admin-api-openapi.yml
- filename: a2aregistry-org-agents-api-openapi.yml
  format: yaml
  label: A2A Registry Agents API
  slug: a2aregistry-org-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-agents-api-openapi.yml
- filename: a2aregistry-org-categories-api-openapi.yml
  format: yaml
  label: A2A Registry Categories API
  slug: a2aregistry-org-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-categories-api-openapi.yml
- filename: a2aregistry-org-health-api-openapi.yml
  format: yaml
  label: A2A Registry Health API
  slug: a2aregistry-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-health-api-openapi.yml
- filename: a2aregistry-org-stats-api-openapi.yml
  format: yaml
  label: A2A Registry Stats API
  slug: a2aregistry-org-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-stats-api-openapi.yml
consequence_counts:
  read: 26
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: A2A Registry Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 46
overview: 'A2A Registry exposes 46 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read and 20 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: A2A Registry
provider_slug: a2aregistry-org
slug: a2aregistry-org-agentic-access
source_filename: a2aregistry-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/a2aregistry-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    connected: 26\n    acting: 20\n  by_consequence:\n    read: 26\n    write: 20\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/preview\n  method: post\n  operationId:\
  \ preview_agent_agents_preview_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/register\n  method: post\n  operationId: register_agent_simple_agents_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents\n  method: post\n  operationId: register_agent_full_agents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents\n  method: get\n  operationId: list_agents_agents_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: get\n  operationId: list_categories_categories_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/snapshot\n  method: get\n  operationId: get_registry_snapshot_admin_snapshot_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}\n  method: get\n  operationId: get_agent_agents__agent_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}\n  method: put\n  operationId: update_agent_agents__agent_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}\n  method: delete\n  operationId: delete_agent_agents__agent_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/recheck\n  method: post\n  operationId: recheck_agent_agents__agent_id__recheck_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/agents/{agent_id}/restore\n\
  \  method: post\n  operationId: restore_agent_admin_agents__agent_id__restore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/health\n  method: get\n  operationId: get_agent_health_agents__agent_id__health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/uptime\n  method: get\n  operationId: get_agent_uptime_agents__agent_id__uptime_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: get_registry_stats_stats_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/flag\n  method: post\n  operationId: flag_agent_agents__agent_id__flag_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/chat\n  method: post\n  operationId: chat_with_agent_agents__agent_id__chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/notes\n  method: patch\n  operationId: update_maintainer_notes_agents__agent_id__notes_patch\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/flags\n  method: get\n  operationId: list_flags_admin_flags_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/review\n  method: get\n  operationId: list_review_queue_admin_review_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/agents/{agent_id}/review\n  method: post\n  operationId: decide_review_admin_agents__agent_id__review_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/agents/{agent_id}/review\n  method: get\n  operationId: get_admin_review_admin_agents__agent_id__review_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/\n  method: get\n  operationId: root_api__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: health_check_api_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/preview\n  method: post\n  operationId: preview_agent_api_agents_preview_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/register\n  method: post\n  operationId: register_agent_simple_api_agents_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents\n  method: post\n  operationId: register_agent_full_api_agents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents\n  method: get\n  operationId: list_agents_api_agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/categories\n  method: get\n  operationId: list_categories_api_categories_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/snapshot\n  method: get\n  operationId: get_registry_snapshot_api_admin_snapshot_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agent_id}\n  method: get\n  operationId: get_agent_api_agents__agent_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agent_id}\n  method: put\n  operationId: update_agent_api_agents__agent_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{agent_id}\n  method: delete\n  operationId: delete_agent_api_agents__agent_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{agent_id}/recheck\n  method: post\n  operationId: recheck_agent_api_agents__agent_id__recheck_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/agents/{agent_id}/restore\n  method: post\n  operationId:\
  \ restore_agent_api_admin_agents__agent_id__restore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{agent_id}/health\n  method: get\n  operationId: get_agent_health_api_agents__agent_id__health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agent_id}/uptime\n  method: get\n  operationId: get_agent_uptime_api_agents__agent_id__uptime_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats\n  method: get\n  operationId: get_registry_stats_api_stats_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agent_id}/flag\n  method: post\n  operationId: flag_agent_api_agents__agent_id__flag_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{agent_id}/chat\n  method: post\n  operationId: chat_with_agent_api_agents__agent_id__chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{agent_id}/notes\n  method: patch\n  operationId: update_maintainer_notes_api_agents__agent_id__notes_patch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/flags\n  method: get\n  operationId: list_flags_api_admin_flags_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/review\n  method: get\n  operationId: list_review_queue_api_admin_review_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/agents/{agent_id}/review\n  method: post\n  operationId: decide_review_api_admin_agents__agent_id__review_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/agents/{agent_id}/review\n  method: get\n  operationId: get_admin_review_api_admin_agents__agent_id__review_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/a2aregistry-org/agentic-access/a2aregistry-org-agentic-access.yml
summary_line: 46 operations · 20 acting
tags:
- A2A
- Agent Registry
- AI Agents
- Agent Discovery
- Agent Cards
- MCP
---
