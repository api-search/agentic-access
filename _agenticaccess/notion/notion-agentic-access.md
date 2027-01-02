---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 11
api_specs:
- filename: notion-blocks-api-openapi.yml
  format: yaml
  label: Notion Blocks API
  slug: notion-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-blocks-api-openapi.yml
- filename: notion-comments-api-openapi.yml
  format: yaml
  label: Notion Comments API
  slug: notion-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-comments-api-openapi.yml
- filename: notion-databases-api-openapi.yml
  format: yaml
  label: Notion Databases API
  slug: notion-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-databases-api-openapi.yml
- filename: notion-pages-api-openapi.yml
  format: yaml
  label: Notion Pages API
  slug: notion-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-pages-api-openapi.yml
- filename: notion-search-api-openapi.yml
  format: yaml
  label: Notion Search API
  slug: notion-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-search-api-openapi.yml
- filename: notion-users-api-openapi.yml
  format: yaml
  label: Notion Users API
  slug: notion-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-users-api-openapi.yml
- filename: notion-agent-skills-api-openapi.yml
  format: yaml
  label: Notion Agent Skills API
  slug: notion-agent-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-agent-skills-api-openapi.yml
- filename: notion-agents-api-openapi.yml
  format: yaml
  label: Notion Agents API
  slug: notion-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-agents-api-openapi.yml
- filename: notion-async-tasks-api-openapi.yml
  format: yaml
  label: Notion Async tasks API
  slug: notion-async-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-async-tasks-api-openapi.yml
- filename: notion-comment-webhooks-api-openapi.yml
  format: yaml
  label: Notion Comment webhooks API
  slug: notion-comment-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-comment-webhooks-api-openapi.yml
- filename: notion-custom-block-definitions-api-openapi.yml
  format: yaml
  label: Notion Custom block definitions API
  slug: notion-custom-block-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-custom-block-definitions-api-openapi.yml
- filename: notion-custom-emojis-api-openapi.yml
  format: yaml
  label: Notion Custom emojis API
  slug: notion-custom-emojis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-custom-emojis-api-openapi.yml
- filename: notion-data-source-webhooks-api-openapi.yml
  format: yaml
  label: Notion Data source webhooks API
  slug: notion-data-source-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-data-source-webhooks-api-openapi.yml
- filename: notion-data-sources-api-openapi.yml
  format: yaml
  label: Notion Data sources API
  slug: notion-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-data-sources-api-openapi.yml
- filename: notion-database-webhooks-api-openapi.yml
  format: yaml
  label: Notion Database webhooks API
  slug: notion-database-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-database-webhooks-api-openapi.yml
- filename: notion-file-upload-webhooks-api-openapi.yml
  format: yaml
  label: Notion File upload webhooks API
  slug: notion-file-upload-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-file-upload-webhooks-api-openapi.yml
- filename: notion-file-uploads-api-openapi.yml
  format: yaml
  label: Notion File uploads API
  slug: notion-file-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-file-uploads-api-openapi.yml
- filename: notion-meeting-notes-api-openapi.yml
  format: yaml
  label: Notion Meeting notes API
  slug: notion-meeting-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-meeting-notes-api-openapi.yml
- filename: notion-oauth-api-openapi.yml
  format: yaml
  label: Notion OAuth API
  slug: notion-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-oauth-api-openapi.yml
- filename: notion-page-webhooks-api-openapi.yml
  format: yaml
  label: Notion Page webhooks API
  slug: notion-page-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-page-webhooks-api-openapi.yml
- filename: notion-sessions-api-openapi.yml
  format: yaml
  label: Notion Sessions API
  slug: notion-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-sessions-api-openapi.yml
- filename: notion-view-webhooks-api-openapi.yml
  format: yaml
  label: Notion View webhooks API
  slug: notion-view-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-view-webhooks-api-openapi.yml
- filename: notion-views-api-openapi.yml
  format: yaml
  label: Notion Views API
  slug: notion-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-views-api-openapi.yml
consequence_counts:
  read: 11
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Notion Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'Notion exposes 19 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Notion
provider_slug: notion
slug: notion-agentic-access
source_filename: notion-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-09-23'\nmethod: generated\nsource: openapi/notion-blocks-api-openapi.yml, openapi/notion-comments-api-openapi.yml, openapi/notion-databases-api-openapi.yml,\n  openapi/notion-pages-api-openapi.yml, openapi/notion-search-api-openapi.yml, openapi/notion-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 11\n    acting: 8\n  by_consequence:\n    read: 11\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /blocks/{block_id}\n  method: get\n  operationId: retrieveBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blocks/{block_id}\n  method: patch\n\
  \  operationId: updateBlock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blocks/{block_id}\n  method: delete\n  operationId: deleteBlock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blocks/{block_id}/children\n  method: get\n  operationId: retrieveBlockChildren\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blocks/{block_id}/children\n  method: patch\n  operationId: appendBlockChildren\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /comments\n  method: get\n  operationId: listComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comments\n  method: post\n  operationId: createComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /databases\n  method: post\n  operationId: createDatabase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /databases/{database_id}\n  method: get\n  operationId: retrieveDatabase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /databases/{database_id}\n  method: patch\n  operationId: updateDatabase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /databases/{database_id}/query\n  method: post\n  operationId: queryDatabase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pages\n  method: post\n\
  \  operationId: createPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pages/{page_id}\n  method: get\n  operationId: retrievePage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pages/{page_id}\n  method: patch\n  operationId: updatePage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pages/{page_id}/properties/{property_id}\n  method: get\n  operationId: retrievePageProperty\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{user_id}\n  method: get\n  operationId: retrieveUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/me\n  method: get\n  operationId: retrieveBotUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/notion/agentic-access/notion-agentic-access.yml
summary_line: 19 operations · 8 acting
tags:
- Collaboration
- Database
- Ideas
- Notes
- Productivity
- Project
- T1
- Task
- Wiki
- Workspace
- Knowledge Management
---
