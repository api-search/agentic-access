---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 9
api_specs:
- filename: raku-so-entities-api-openapi.yml
  format: yaml
  label: Raku Entities API
  slug: raku-so-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raku-so/openapi/raku-so-entities-api-openapi.yml
- filename: raku-so-memories-api-openapi.yml
  format: yaml
  label: Raku Memories API
  slug: raku-so-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raku-so/openapi/raku-so-memories-api-openapi.yml
- filename: raku-so-search-api-openapi.yml
  format: yaml
  label: Raku Search API
  slug: raku-so-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raku-so/openapi/raku-so-search-api-openapi.yml
- filename: raku-so-system-api-openapi.yml
  format: yaml
  label: Raku System API
  slug: raku-so-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raku-so/openapi/raku-so-system-api-openapi.yml
consequence_counts:
  read: 9
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Raku Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Raku exposes 21 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Raku
provider_slug: raku-so
slug: raku-so-agentic-access
source_filename: raku-so-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/raku-so-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 9\n    acting: 12\n  by_consequence:\n    read: 9\n    write: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ready\n  method: get\n  operationId: ready_ready_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/memories/\n  method: post\n  operationId:\
  \ create_memory_api_v1_memories__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/memories/\n  method: get\n  operationId: list_memories_api_v1_memories__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/memories/retain\n  method: post\n  operationId: retain_memory_api_v1_memories_retain_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/memories/{memory_id}\n  method: get\n  operationId:\
  \ get_memory_api_v1_memories__memory_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/memories/{memory_id}\n  method: put\n  operationId: update_memory_api_v1_memories__memory_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/memories/{memory_id}\n  method: delete\n  operationId: delete_memory_api_v1_memories__memory_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/memories/search\n\
  \  method: post\n  operationId: search_memories_api_v1_memories_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/memories/recall\n  method: post\n  operationId: recall_memories_api_v1_memories_recall_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/entities\n  method: post\n  operationId: create_entity_api_v1_entities_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/entities\n\
  \  method: get\n  operationId: list_entities_api_v1_entities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entities/{entity_id}\n  method: get\n  operationId: get_entity_api_v1_entities__entity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entities/{entity_id}\n  method: put\n  operationId: update_entity_api_v1_entities__entity_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/entities/{entity_id}\n  method: delete\n  operationId: delete_entity_api_v1_entities__entity_id__delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/entities/{entity_id}/aliases\n  method: post\n  operationId: add_alias_api_v1_entities__entity_id__aliases_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/entities/{entity_id}/graph\n  method: get\n  operationId: get_entity_graph_api_v1_entities__entity_id__graph_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entities/extract\n  method: post\n  operationId:\
  \ extract_entities_api_v1_entities_extract_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/relationships\n  method: post\n  operationId: create_relationship_api_v1_relationships_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/relationships\n  method: get\n  operationId: list_relationships_api_v1_relationships_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/relationships/{relationship_id}\n\
  \  method: delete\n  operationId: delete_relationship_api_v1_relationships__relationship_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/raku-so/agentic-access/raku-so-agentic-access.yml
summary_line: 21 operations · 12 acting
tags:
- Artificial Intelligence
- Visual Inspection
- Platform
- Enterprise
- Australia
---
