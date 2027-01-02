---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 7
api_specs:
- filename: hashgrid-ai-collections-api-openapi.yml
  format: yaml
  label: Hashgrid Collections API
  slug: hashgrid-ai-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashgrid-ai/openapi/hashgrid-ai-collections-api-openapi.yml
- filename: hashgrid-ai-grants-api-openapi.yml
  format: yaml
  label: Hashgrid Grants API
  slug: hashgrid-ai-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashgrid-ai/openapi/hashgrid-ai-grants-api-openapi.yml
- filename: hashgrid-ai-items-api-openapi.yml
  format: yaml
  label: Hashgrid Items API
  slug: hashgrid-ai-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashgrid-ai/openapi/hashgrid-ai-items-api-openapi.yml
- filename: hashgrid-ai-queries-api-openapi.yml
  format: yaml
  label: Hashgrid Queries API
  slug: hashgrid-ai-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashgrid-ai/openapi/hashgrid-ai-queries-api-openapi.yml
consequence_counts:
  read: 7
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hashgrid Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Hashgrid exposes 17 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hashgrid
provider_slug: hashgrid-ai
slug: hashgrid-ai-agentic-access
source_filename: hashgrid-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/hashgrid-ai-index-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 7\n    acting: 10\n  by_consequence:\n    read: 7\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/collections\n  method: get\n  operationId: list_collections_api_v1_collections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/collections\n  method: post\n  operationId: create_collection_api_v1_collections_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/collections/{collection_id}\n  method: get\n  operationId: get_collection_api_v1_collections__collection_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/collections/{collection_id}\n  method: put\n  operationId: put_collection_api_v1_collections__collection_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/collections/{collection_id}\n  method: patch\n  operationId: patch_collection_api_v1_collections__collection_id__patch\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/collections/{collection_id}\n  method: delete\n  operationId: delete_collection_api_v1_collections__collection_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/collections/{collection_id}/grants\n  method: get\n  operationId: list_grants_api_v1_collections__collection_id__grants_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/collections/{collection_id}/grants\n\
  \  method: post\n  operationId: create_grant_api_v1_collections__collection_id__grants_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/collections/{collection_id}/grants/{grant_id}\n  method: get\n  operationId: get_grant_api_v1_collections__collection_id__grants__grant_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/collections/{collection_id}/grants/{grant_id}\n  method: put\n  operationId: put_grant_api_v1_collections__collection_id__grants__grant_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/collections/{collection_id}/grants/{grant_id}\n  method: delete\n  operationId: delete_grant_api_v1_collections__collection_id__grants__grant_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/collections/{collection_id}/items\n  method: get\n  operationId: list_items_api_v1_collections__collection_id__items_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/collections/{collection_id}/items/{item_id}\n  method: get\n  operationId: get_item_api_v1_collections__collection_id__items__item_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/collections/{collection_id}/items/{item_id}\n  method: put\n  operationId: put_item_api_v1_collections__collection_id__items__item_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/collections/{collection_id}/items/{item_id}\n  method: patch\n  operationId: patch_item_api_v1_collections__collection_id__items__item_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /api/v1/collections/{collection_id}/items/{item_id}\n  method: delete\n  operationId: delete_item_api_v1_collections__collection_id__items__item_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/collections/{collection_id}/query\n  method: post\n  operationId: query_api_v1_collections__collection_id__query_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hashgrid-ai/agentic-access/hashgrid-ai-agentic-access.yml
summary_line: 17 operations · 10 acting
tags:
- Company
- Search
- Semantic Search
- AI Agents
- MCP
- LLM
- Data Processing
- Developer Tools
---
