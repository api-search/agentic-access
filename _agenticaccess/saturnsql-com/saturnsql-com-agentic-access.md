---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 15
api_specs:
- filename: saturnsql-com-api-keys-api-openapi.yml
  format: yaml
  label: SaturnSQL API Keys API
  slug: saturnsql-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-api-keys-api-openapi.yml
- filename: saturnsql-com-authentication-api-openapi.yml
  format: yaml
  label: SaturnSQL Authentication API
  slug: saturnsql-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-authentication-api-openapi.yml
- filename: saturnsql-com-connections-api-openapi.yml
  format: yaml
  label: SaturnSQL Connections API
  slug: saturnsql-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-connections-api-openapi.yml
- filename: saturnsql-com-context-api-openapi.yml
  format: yaml
  label: SaturnSQL Context API
  slug: saturnsql-com-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-context-api-openapi.yml
- filename: saturnsql-com-governance-api-openapi.yml
  format: yaml
  label: SaturnSQL Governance API
  slug: saturnsql-com-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-governance-api-openapi.yml
- filename: saturnsql-com-queries-api-openapi.yml
  format: yaml
  label: SaturnSQL Queries API
  slug: saturnsql-com-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-queries-api-openapi.yml
- filename: saturnsql-com-reports-api-openapi.yml
  format: yaml
  label: SaturnSQL Reports API
  slug: saturnsql-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-reports-api-openapi.yml
- filename: saturnsql-com-schedules-api-openapi.yml
  format: yaml
  label: SaturnSQL Schedules API
  slug: saturnsql-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-schedules-api-openapi.yml
- filename: saturnsql-com-schema-api-openapi.yml
  format: yaml
  label: SaturnSQL Schema API
  slug: saturnsql-com-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-schema-api-openapi.yml
consequence_counts:
  read: 15
  safety-critical: 2
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: SaturnSQL Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api-keys/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /governance/edit-requests
operation_count: 37
overview: 'SaturnSQL exposes 37 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 20 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SaturnSQL
provider_slug: saturnsql-com
slug: saturnsql-com-agentic-access
source_filename: saturnsql-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/saturnsql-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    acting: 22\n    connected: 15\n  by_consequence:\n    safety-critical: 2\n    read: 15\n    write: 20\n  human_in_the_loop_required: 2\noperations:\n- path: /api-keys/{id}\n  method: delete\n  operationId: delete_api_keys\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api-keys\n  method: get\n  operationId: list_api_keys\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys\n  method: post\n  operationId: create_api_keys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/login\n  method: post\n  operationId: create_auth_login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/mfa/login\n  method: post\n  operationId: create_auth_mfa_login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/refresh\n  method: post\n  operationId: create_auth_refresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections\n  method: get\n  operationId: list_connections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /context/{connectionId}/definitions/{definitionId}\n  method: patch\n  operationId: update_context_definitions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /context/{connectionId}/definitions/{definitionId}\n  method: delete\n  operationId: delete_context_definitions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /context/{connectionId}/definitions\n  method: get\n  operationId: get_context_definitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /context/{connectionId}/definitions\n  method: post\n  operationId: create_context_definitions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /context/{connectionId}/descriptions\n  method: put\n  operationId: update_context_descriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /context/{connectionId}/export\n  method: get\n  operationId: get_context_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /context/{connectionId}/import\n  method: post\n  operationId: create_context_import\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /context/{connectionId}\n  method: get\n  operationId: get_context\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /context/{connectionId}\n  method: patch\n  operationId: update_context\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /context/{connectionId}/summary\n  method: get\n  operationId: get_context_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /governance/edit-requests/{id}\n\
  \  method: get\n  operationId: get_governance_edit_requests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /governance/edit-requests\n  method: post\n  operationId: create_governance_edit_requests\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /governance/edit-requests\n  method: delete\n  operationId: delete_governance_edit_requests\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n-\
  \ path: /queries/{id}/chart\n  method: put\n  operationId: update_queries_chart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /queries/{id}/report\n  method: get\n  operationId: get_queries_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /queries/{id}\n  method: get\n  operationId: get_queries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /queries/{id}/run\n  method: post\n  operationId: create_queries_run\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /queries/execute\n  method: post\n  operationId: create_queries_execute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /queries/history\n  method: get\n  operationId: list_queries_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /queries\n  method: get\n  operationId: list_queries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /queries\n  method: post\n  operationId: create_queries\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /queries\n  method: put\n  operationId: update_queries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules/{id}\n  method: get\n  operationId: get_schedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedules/{id}\n  method: put\n  operationId: update_schedules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules/{id}\n  method: delete\n  operationId: delete_schedules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules/{id}/run\n  method: post\n  operationId: create_schedules_run\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules\n  method: get\n  operationId: list_schedules\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedules\n  method: post\n  operationId: create_schedules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schema/{connectionId}\n  method: get\n  operationId: get_schema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schema/context\n  method: get\n  operationId: list_schema_context\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/saturnsql-com/agentic-access/saturnsql-com-agentic-access.yml
summary_line: 37 operations · 22 acting · 2 human-in-the-loop
tags:
- Database
- Collaboration
- AI Assistant
- Analytics
- Software-as-a-Service
---
