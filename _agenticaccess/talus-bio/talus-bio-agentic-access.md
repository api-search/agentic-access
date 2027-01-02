---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 13
api_specs:
- filename: talus-bio-balance-api-openapi.yml
  format: yaml
  label: Talus Bio Balance API
  slug: talus-bio-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talus-bio/openapi/talus-bio-balance-api-openapi.yml
- filename: talus-bio-compound-collections-api-openapi.yml
  format: yaml
  label: Talus Bio Compound Collections API
  slug: talus-bio-compound-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talus-bio/openapi/talus-bio-compound-collections-api-openapi.yml
- filename: talus-bio-proteins-api-openapi.yml
  format: yaml
  label: Talus Bio Proteins API
  slug: talus-bio-proteins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talus-bio/openapi/talus-bio-proteins-api-openapi.yml
- filename: talus-bio-reference-api-openapi.yml
  format: yaml
  label: Talus Bio Reference API
  slug: talus-bio-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talus-bio/openapi/talus-bio-reference-api-openapi.yml
- filename: talus-bio-screens-api-openapi.yml
  format: yaml
  label: Talus Bio Screens API
  slug: talus-bio-screens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talus-bio/openapi/talus-bio-screens-api-openapi.yml
consequence_counts:
  read: 13
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Talus Bio Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Talus Bio exposes 17 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Talus Bio
provider_slug: talus-bio
slug: talus-bio-agentic-access
source_filename: talus-bio-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/talus-bio-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 13\n    acting: 4\n  by_consequence:\n    read: 13\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/reference\n  method: get\n  operationId: reference_build_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/proteins\n  method: get\n  operationId: list_proteins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compound-collections\n\
  \  method: get\n  operationId: list_compound_collections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compound-collections\n  method: post\n  operationId: upload_compound_collection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/compound-collections/{collection_id}\n  method: get\n  operationId: get_compound_collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compound-collections/{collection_id}\n  method: delete\n  operationId: delete_compound_collection\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/compound-collections/{collection_id}/compounds\n  method: get\n  operationId: list_collection_compounds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/balance\n  method: get\n  operationId: get_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screens/estimate\n  method: post\n  operationId: estimate_screen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screens\n  method: post\n  operationId: create_screen\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/screens\n  method: get\n  operationId: list_screens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screens/{screen_id}\n  method: get\n  operationId: get_screen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screens/{screen_id}/cancel\n  method: post\n  operationId: cancel_screen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/screens/{screen_id}/hits\n  method: get\n  operationId: get_screen_hits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screens/{screen_id}/download\n  method: get\n  operationId: get_screen_download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screens/downloads\n  method: post\n  operationId: get_screen_downloads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screens/{screen_id}/compounds/{compound_id}\n  method: get\n  operationId: get_screen_compound_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/talus-bio/agentic-access/talus-bio-agentic-access.yml
summary_line: 17 operations · 4 acting
tags:
- Company
- Drug Discovery
- Biotechnology
- Artificial Intelligence
- Proteomics
- Machine Learning
- MCP
- Life Sciences
---
