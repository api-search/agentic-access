---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 21
api_specs:
- filename: chroma-system-api-openapi.yml
  format: yaml
  label: Chroma System API
  slug: chroma-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chroma/openapi/chroma-system-api-openapi.yml
- filename: chroma-authentication-api-openapi.yml
  format: yaml
  label: Chroma Authentication API
  slug: chroma-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chroma/openapi/chroma-authentication-api-openapi.yml
- filename: chroma-collection-api-openapi.yml
  format: yaml
  label: Chroma Collection API
  slug: chroma-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chroma/openapi/chroma-collection-api-openapi.yml
- filename: chroma-database-api-openapi.yml
  format: yaml
  label: Chroma Database API
  slug: chroma-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chroma/openapi/chroma-database-api-openapi.yml
- filename: chroma-function-api-openapi.yml
  format: yaml
  label: Chroma Function API
  slug: chroma-function-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chroma/openapi/chroma-function-api-openapi.yml
- filename: chroma-record-api-openapi.yml
  format: yaml
  label: Chroma Record API
  slug: chroma-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chroma/openapi/chroma-record-api-openapi.yml
- filename: chroma-tenant-api-openapi.yml
  format: yaml
  label: Chroma Tenant API
  slug: chroma-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chroma/openapi/chroma-tenant-api-openapi.yml
consequence_counts:
  read: 21
  safety-critical: 1
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Chroma Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v2/reset
operation_count: 39
overview: 'Chroma exposes 39 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 17 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Chroma
provider_slug: chroma
slug: chroma-agentic-access
source_filename: chroma-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/chroma-authentication-api-openapi.yml, openapi/chroma-collection-api-openapi.yml,\n  openapi/chroma-database-api-openapi.yml, openapi/chroma-function-api-openapi.yml, openapi/chroma-record-api-openapi.yml,\n  openapi/chroma-system-api-openapi.yml, openapi/chroma-tenant-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    connected: 21\n    acting: 18\n  by_consequence:\n    read: 21\n    write: 17\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v2/auth/identity\n  method: get\n  operationId: get_user_identity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/collections/{crn}\n  method: get\n  operationId: get_collection_by_crn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections\n  method: get\n  operationId: list_collections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections\n  method: post\n  operationId: create_collection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/by-id/{collection_id}\n\
  \  method: get\n  operationId: get_collection_by_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}\n  method: get\n  operationId: get_collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}\n  method: put\n  operationId: update_collection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}\n  method: delete\n  operationId: delete_collection\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}/fork\n  method: post\n  operationId: fork_collection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}/fork_count\n  method: get\n  operationId: fork_count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections_count\n\
  \  method: get\n  operationId: count_collections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tenants/{tenant}/databases\n  method: get\n  operationId: list_databases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tenants/{tenant}/databases\n  method: post\n  operationId: create_database\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/tenants/{tenant}/databases/by-id/{database_id}\n  method: get\n  operationId: get_database_by_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tenants/{tenant}/databases/{database}\n  method: get\n  operationId: get_database\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tenants/{tenant}/databases/{database}\n  method: delete\n  operationId: delete_database\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}/attached_functions/{name}/add_input\n  method: post\n  operationId: add_attached_function_input\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}/attached_functions/{name}/detach\n  method: post\n  operationId: detach_function\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}/functions/attach\n  method: post\n  operationId: attach_function\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}/functions/{function_name}\n  method: get\n  operationId: get_attached_function\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}/add\n  method: post\n  operationId: collection_add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}/conditional/commit\n  method: post\n  operationId: collection_conditional_commit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}/conditional/get\n  method: post\n  operationId: collection_conditional_get\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}/count\n  method: get\n  operationId: collection_count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}/delete\n  method: post\n  operationId:\
  \ collection_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}/get\n  method: post\n  operationId: collection_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}/indexing_status\n  method: get\n  operationId: indexing_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}/query\n  method: post\n  operationId: collection_query\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}/search\n  method: post\n  operationId: collection_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}/update\n  method: post\n  operationId: collection_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/tenants/{tenant}/databases/{database}/collections/{collection_id}/upsert\n  method: post\n  operationId: collection_upsert\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/healthcheck\n  method: get\n  operationId: healthcheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/heartbeat\n  method: get\n  operationId: heartbeat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/pre-flight-checks\n  method: get\n  operationId: pre_flight_checks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/reset\n  method: post\n  operationId: reset\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/version\n  method: get\n  operationId: version\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tenants\n  method: post\n  operationId: create_tenant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/tenants/{tenant_name}\n  method: get\n  operationId: get_tenant\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tenants/{tenant_name}\n  method: patch\n  operationId: update_tenant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/chroma/agentic-access/chroma-agentic-access.yml
summary_line: 39 operations · 18 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- AI-native
- Apache 2.0
- Cloud
- Embeddings
- Hybrid Search
- JavaScript
- LLM
- Machine Learning
- Multi-Modal
- Open Source
- Python
- RAG
- Retrieval
- SDK
- Search
- Serverless
- TypeScript
- Vector Search
- Database
---
