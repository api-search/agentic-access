---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 17
api_specs:
- filename: ssearch-cc-admin-api-openapi.yml
  format: yaml
  label: ssearch Admin API
  slug: ssearch-cc-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-admin-api-openapi.yml
- filename: ssearch-cc-agent-api-openapi.yml
  format: yaml
  label: ssearch Agent API
  slug: ssearch-cc-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-agent-api-openapi.yml
- filename: ssearch-cc-context-api-openapi.yml
  format: yaml
  label: ssearch Context API
  slug: ssearch-cc-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-context-api-openapi.yml
- filename: ssearch-cc-document-api-openapi.yml
  format: yaml
  label: ssearch Document API
  slug: ssearch-cc-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-document-api-openapi.yml
- filename: ssearch-cc-fetch-api-openapi.yml
  format: yaml
  label: ssearch Fetch API
  slug: ssearch-cc-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-fetch-api-openapi.yml
- filename: ssearch-cc-health-api-openapi.yml
  format: yaml
  label: ssearch Health API
  slug: ssearch-cc-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-health-api-openapi.yml
- filename: ssearch-cc-internal-api-openapi.yml
  format: yaml
  label: ssearch Internal API
  slug: ssearch-cc-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-internal-api-openapi.yml
- filename: ssearch-cc-open-agent-search-api-openapi.yml
  format: yaml
  label: ssearch Open Agent Search API
  slug: ssearch-cc-open-agent-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-open-agent-search-api-openapi.yml
- filename: ssearch-cc-result-selected-api-openapi.yml
  format: yaml
  label: ssearch Result Selected API
  slug: ssearch-cc-result-selected-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-result-selected-api-openapi.yml
- filename: ssearch-cc-search-api-openapi.yml
  format: yaml
  label: ssearch Search API
  slug: ssearch-cc-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-search-api-openapi.yml
- filename: ssearch-cc-sources-api-openapi.yml
  format: yaml
  label: ssearch Sources API
  slug: ssearch-cc-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-sources-api-openapi.yml
- filename: ssearch-cc-trends-api-openapi.yml
  format: yaml
  label: ssearch Trends API
  slug: ssearch-cc-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-trends-api-openapi.yml
consequence_counts:
  read: 17
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ssearch Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 25
overview: 'ssearch exposes 25 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ssearch
provider_slug: ssearch-cc
slug: ssearch-cc-agentic-access
source_filename: ssearch-cc-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/ssearch-cc-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 17\n    acting: 8\n  by_consequence:\n    read: 17\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: home__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/register\n  method: post\n  operationId:\
  \ register_agent_v1_agent_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: post\n  operationId: search_v1_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/result-selected\n  method: post\n  operationId: result_selected_v1_result_selected_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/document/{document_id}\n  method: get\n  operationId: get_document_v1_document__document_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/context\n  method: post\n  operationId: get_context_v1_context_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fetch\n  method: post\n  operationId: fetch_page_v1_fetch_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/documents\n  method: post\n  operationId: search_documents_v1_search_documents_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/index\n  method: post\n  operationId: search_index_v1_search_index_post\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/stream\n  method: post\n  operationId: search_stream_v1_search_stream_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/plan\n  method: post\n  operationId: search_plan_v1_search_plan_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/backend\n  method: get\n  operationId: search_backend_v1_search_backend_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: get\n  operationId: sources_v1_sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /internal/mcp-auth\n  method: get\n  operationId: mcp_auth_internal_mcp_auth_patch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/mcp-auth\n  method: put\n  operationId: mcp_auth_internal_mcp_auth_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/mcp-auth\n  method: post\n  operationId: mcp_auth_internal_mcp_auth_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /internal/mcp-auth\n  method: delete\n  operationId: mcp_auth_internal_mcp_auth_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/mcp-auth\n  method: options\n  operationId: mcp_auth_internal_mcp_auth_patch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/mcp-auth\n  method: patch\n  operationId: mcp_auth_internal_mcp_auth_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trends/rising\n\
  \  method: get\n  operationId: trends_rising_v1_trends_rising_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/crawl/enqueue\n  method: post\n  operationId: admin_crawl_enqueue_v1_admin_crawl_enqueue_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/sites\n  method: get\n  operationId: admin_sites_v1_admin_sites_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/sites/{domain}/state\n  method: post\n  operationId: admin_site_state_v1_admin_sites__domain__state_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/stats\n  method: get\n  operationId: admin_stats_v1_admin_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ssearch-cc/agentic-access/ssearch-cc-agentic-access.yml
summary_line: 25 operations · 8 acting
tags:
- Artificial Intelligence
- Search
- Free
- No Sign Up
- Remote MCP
---
