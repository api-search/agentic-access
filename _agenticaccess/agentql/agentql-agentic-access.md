---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 8
api_specs:
- filename: agentql-query-data-api-openapi.yml
  format: yaml
  label: AgentQL Query Data API
  slug: agentql-query-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentql/openapi/agentql-query-data-api-openapi.yml
- filename: agentql-query-document-api-openapi.yml
  format: yaml
  label: AgentQL Query Document API
  slug: agentql-query-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentql/openapi/agentql-query-document-api-openapi.yml
- filename: agentql-remote-browser-api-openapi.yml
  format: yaml
  label: AgentQL Remote Browser API
  slug: agentql-remote-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentql/openapi/agentql-remote-browser-api-openapi.yml
- filename: agentql-agentql-rest-api-api-openapi.yml
  format: yaml
  label: AgentQL AgentQL REST API
  slug: agentql-agentql-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentql/openapi/agentql-agentql-rest-api-api-openapi.yml
- filename: agentql-agentql-tetra-remote-chrome-browser-api-openapi.yml
  format: yaml
  label: AgentQL AgentQL Tetra (Remote Chrome Browser) API
  slug: agentql-agentql-tetra-remote-chrome-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentql/openapi/agentql-agentql-tetra-remote-chrome-browser-api-openapi.yml
consequence_counts:
  read: 8
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AgentQL Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'AgentQL exposes 11 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AgentQL
provider_slug: agentql
slug: agentql-agentic-access
source_filename: agentql-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/agentql-agentql-rest-api-api-openapi.yml, openapi/agentql-agentql-tetra-remote-chrome-browser-api-openapi.yml,\n  openapi/agentql-query-data-api-openapi.yml, openapi/agentql-query-document-api-openapi.yml,\n  openapi/agentql-remote-browser-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 8\n    acting: 3\n  by_consequence:\n    read: 8\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/query-data\n  method: post\n  operationId: query_data_service_v1_query_data_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/usage\n  method: get\n  operationId: get_usage_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /query-data\n  method: post\n  operationId: query_data_service_query_data_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: get_usage_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tetra/sessions\n  method: post\n  operationId: create_session_v1_tetra_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/tetra/usage\n  method: get\n  operationId: list_session_usage_v1_tetra_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tetra/sessions\n  method: post\n  operationId: create_session_tetra_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tetra/usage\n  method: get\n  operationId: list_session_usage_tetra_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /query-data\n  method: post\n  operationId: queryWebPageData\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /query-document\n  method: post\n  operationId: queryDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tetra/sessions\n  method: post\n  operationId: createRemoteBrowserSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/agentql/agentic-access/agentql-agentic-access.yml
summary_line: 11 operations · 3 acting
tags:
- Agents
- Artificial Intelligence
- Web Scraping
- Data Extraction
- Browser Automation
- REST API
---
