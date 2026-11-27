---
acting_count: 35
action_class_counts:
  acting: 35
  connected: 30
api_specs:
- filename: mem0-agents-api-openapi.yml
  format: yaml
  label: Mem0 Agents API
  slug: mem0-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-agents-api-openapi.yml
- filename: mem0-apps-api-openapi.yml
  format: yaml
  label: Mem0 Apps API
  slug: mem0-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-apps-api-openapi.yml
- filename: mem0-entities-api-openapi.yml
  format: yaml
  label: Mem0 Entities API
  slug: mem0-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-entities-api-openapi.yml
- filename: mem0-events-api-openapi.yml
  format: yaml
  label: Mem0 Events API
  slug: mem0-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-events-api-openapi.yml
- filename: mem0-exports-api-openapi.yml
  format: yaml
  label: Mem0 Exports API
  slug: mem0-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-exports-api-openapi.yml
- filename: mem0-feedback-api-openapi.yml
  format: yaml
  label: Mem0 Feedback API
  slug: mem0-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-feedback-api-openapi.yml
- filename: mem0-memories-api-openapi.yml
  format: yaml
  label: Mem0 Memories API
  slug: mem0-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-memories-api-openapi.yml
- filename: mem0-organizations-api-openapi.yml
  format: yaml
  label: Mem0 Organizations API
  slug: mem0-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-organizations-api-openapi.yml
- filename: mem0-project-api-openapi.yml
  format: yaml
  label: Mem0 Project API
  slug: mem0-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-project-api-openapi.yml
- filename: mem0-projects-api-openapi.yml
  format: yaml
  label: Mem0 Projects API
  slug: mem0-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-projects-api-openapi.yml
- filename: mem0-runs-api-openapi.yml
  format: yaml
  label: Mem0 Runs API
  slug: mem0-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-runs-api-openapi.yml
- filename: mem0-stats-api-openapi.yml
  format: yaml
  label: Mem0 Stats API
  slug: mem0-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-stats-api-openapi.yml
- filename: mem0-users-api-openapi.yml
  format: yaml
  label: Mem0 Users API
  slug: mem0-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-users-api-openapi.yml
- filename: mem0-webhooks-api-openapi.yml
  format: yaml
  label: Mem0 Webhooks API
  slug: mem0-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-webhooks-api-openapi.yml
- filename: mem0-dream-api-openapi.yml
  format: yaml
  label: Mem0 Dream API
  slug: mem0-dream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-dream-api-openapi.yml
- filename: mem0-profiles-api-openapi.yml
  format: yaml
  label: Mem0 Profiles API
  slug: mem0-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-profiles-api-openapi.yml
consequence_counts:
  read: 30
  write: 35
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mem0 Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 65
overview: 'Mem0 exposes 65 API operations that an AI agent could call, of which 35 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read and 35 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mem0
provider_slug: mem0
slug: mem0-agentic-access
source_filename: mem0-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/mem0-agents-api-openapi.yml, openapi/mem0-apps-api-openapi.yml, openapi/mem0-dream-api-openapi.yml,\n  openapi/mem0-entities-api-openapi.yml, openapi/mem0-events-api-openapi.yml, openapi/mem0-exports-api-openapi.yml,\n  openapi/mem0-feedback-api-openapi.yml, openapi/mem0-memories-api-openapi.yml, openapi/mem0-organizations-api-openapi.yml,\n  openapi/mem0-profiles-api-openapi.yml, openapi/mem0-project-api-openapi.yml, openapi/mem0-projects-api-openapi.yml,\n  openapi/mem0-runs-api-openapi.yml, openapi/mem0-stats-api-openapi.yml, openapi/mem0-users-api-openapi.yml,\n  openapi/mem0-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 65\n  by_action_class:\n    acting:\
  \ 35\n    connected: 30\n  by_consequence:\n    write: 35\n    read: 30\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/agents/\n  method: post\n  operationId: agents_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/\n  method: post\n  operationId: apps_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orgs/organizations/{org_id}/projects/{project_id}/dream/config/\n  method: get\n  operationId: get_dream_config\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/organizations/{org_id}/projects/{project_id}/dream/config/\n  method: patch\n  operationId: update_dream_config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orgs/organizations/{org_id}/projects/{project_id}/dream/stats/\n  method: get\n  operationId: get_dream_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/organizations/{org_id}/projects/{project_id}/dream/activity/\n  method: get\n  operationId: get_dream_activity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/organizations/{org_id}/projects/{project_id}/dream/runs/\n  method: get\n  operationId: get_dream_runs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/organizations/{org_id}/projects/{project_id}/dream/runs/{run_id}/memories/\n  method: get\n  operationId: get_dream_run_memories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/organizations/{org_id}/projects/{project_id}/dream/memory/{memory_id}/sources/\n  method: get\n  operationId: get_dream_memory_sources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/organizations/{org_id}/projects/{project_id}/dream/preview/\n  method:\
  \ post\n  operationId: dream_preview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/\n  method: get\n  operationId: entities_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/filters/\n  method: get\n  operationId: entities_filters_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/entities/{entity_type}/{entity_id}/\n  method: get\n  operationId: entities_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/entities/{entity_type}/{entity_id}/\n  method: delete\n  operationId: entities_delete\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/\n  method: get\n  operationId: events_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/event/{event_id}/\n  method: get\n  operationId: event_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exports/\n  method: post\n  operationId: exports_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/exports/get\n  method: post\n  operationId: exports_list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feedback/\n  method: post\n  operationId: submit_feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/\n  method: get\n  operationId: memories_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memories/\n  method: post\n  operationId: memories_create\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/\n  method: delete\n  operationId: memories_delete_all\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/memories/\n  method: post\n  operationId: memories_list_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/events/\n  method:\
  \ get\n  operationId: memories_events_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memories/search/\n  method: post\n  operationId: memories_search_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/memories/search/\n  method: post\n  operationId: memories_search_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/memories/\n  method: post\n  operationId: memories_list_v3\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/memories/add/\n  method: post\n  operationId: memories_add_v3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/memories/search/\n  method: post\n  operationId: memories_search_v3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memories/{entity_type}/{entity_id}/\n  method: get\n  operationId: memories_entity_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memories/{memory_id}/\n  method: get\n\
  \  operationId: memories_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memories/{memory_id}/\n  method: put\n  operationId: memories_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/{memory_id}/\n  method: delete\n  operationId: memories_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/{memory_id}/history/\n  method: get\n  operationId: memories_history_list\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batch/\n  method: put\n  operationId: memories_batch_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batch/\n  method: delete\n  operationId: memories_batch_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orgs/organizations/\n  method: get\n  operationId: organizations_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/organizations/\n  method: post\n  operationId: create_organization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orgs/organizations/{org_id}/\n  method: get\n  operationId: get_organization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/organizations/{org_id}/\n  method: delete\n  operationId: delete_organization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/orgs/organizations/{org_id}/members/\n  method: get\n  operationId: get_organization_members\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/organizations/{org_id}/members/\n  method: put\n  operationId: update_organization_member_role\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orgs/organizations/{org_id}/members/\n  method: post\n  operationId: add_organization_member\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orgs/organizations/{org_id}/members/\n  method: delete\n  operationId: remove_organization_member\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/entities/{entity_type}/{entity_id}/profile/\n  method: get\n  operationId: profiles_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/profiles/settings/\n  method: get\n  operationId: profiles_settings_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/profiles/settings/\n  method: post\n  operationId:\
  \ profiles_settings_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/profiles/jobs/\n  method: post\n  operationId: profiles_create_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/profiles/jobs/{job_id}/\n  method: get\n  operationId: profiles_get_job\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/organizations/{org_id}/projects/{project_id}/members/\n  method: delete\n  operationId:\
  \ deleteProjectMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orgs/organizations/{org_id}/projects/\n  method: get\n  operationId: get_projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/organizations/{org_id}/projects/\n  method: post\n  operationId: create_project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orgs/organizations/{org_id}/projects/{project_id}/\n  method:\
  \ get\n  operationId: get_project\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/organizations/{org_id}/projects/{project_id}/\n  method: patch\n  operationId: update_project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orgs/organizations/{org_id}/projects/{project_id}/\n  method: delete\n  operationId: delete_project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orgs/organizations/{org_id}/projects/{project_id}/members/\n\
  \  method: get\n  operationId: get_project_members\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/organizations/{org_id}/projects/{project_id}/members/\n  method: post\n  operationId: add_project_member\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orgs/organizations/{org_id}/projects/{project_id}/members/\n  method: put\n  operationId: update_project_member\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/runs/\n  method: post\n  operationId: runs_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/stats/\n  method: get\n  operationId: stats_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/\n  method: post\n  operationId: users_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/projects/{project_id}/\n  method: get\n  operationId: get_project_webhooks\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/projects/{project_id}/\n  method: post\n  operationId: create_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{webhook_id}/\n  method: put\n  operationId: update_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{webhook_id}/\n  method: delete\n  operationId: delete_webhook\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/mem0/agentic-access/mem0-agentic-access.yml
summary_line: 65 operations · 35 acting
tags:
- Memory
- AI Agents
- Agent Memory
- Context
- LLM
- Retrieval
- Vectors
- LangChain
- CrewAI
- AutoGen
- LlamaIndex
- Open Source
- Infrastructure
---
