---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 21
api_specs:
- filename: boldo-io-access-domains-api-openapi.yml
  format: yaml
  label: Boldo Access Domains API
  slug: boldo-io-access-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-access-domains-api-openapi.yml
- filename: boldo-io-analytics-api-openapi.yml
  format: yaml
  label: Boldo Analytics API
  slug: boldo-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-analytics-api-openapi.yml
- filename: boldo-io-api-keys-api-openapi.yml
  format: yaml
  label: Boldo API Keys API
  slug: boldo-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-api-keys-api-openapi.yml
- filename: boldo-io-assets-api-openapi.yml
  format: yaml
  label: Boldo Assets API
  slug: boldo-io-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-assets-api-openapi.yml
- filename: boldo-io-bulk-operations-api-openapi.yml
  format: yaml
  label: Boldo Bulk Operations API
  slug: boldo-io-bulk-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-bulk-operations-api-openapi.yml
- filename: boldo-io-meta-api-openapi.yml
  format: yaml
  label: Boldo Meta API
  slug: boldo-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-meta-api-openapi.yml
- filename: boldo-io-metamodel-api-openapi.yml
  format: yaml
  label: Boldo Metamodel API
  slug: boldo-io-metamodel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-metamodel-api-openapi.yml
- filename: boldo-io-relationships-api-openapi.yml
  format: yaml
  label: Boldo Relationships API
  slug: boldo-io-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-relationships-api-openapi.yml
- filename: boldo-io-roles-api-openapi.yml
  format: yaml
  label: Boldo Roles API
  slug: boldo-io-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-roles-api-openapi.yml
- filename: boldo-io-scenarios-api-openapi.yml
  format: yaml
  label: Boldo Scenarios API
  slug: boldo-io-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-scenarios-api-openapi.yml
- filename: boldo-io-users-api-openapi.yml
  format: yaml
  label: Boldo Users API
  slug: boldo-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-users-api-openapi.yml
consequence_counts:
  read: 21
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Boldo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 45
overview: 'Boldo exposes 45 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read and 24 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Boldo
provider_slug: boldo-io
slug: boldo-io-agentic-access
source_filename: boldo-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/boldo-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 21\n    acting: 24\n  by_consequence:\n    read: 21\n    write: 24\n  human_in_the_loop_required: 0\noperations:\n- path: /assets\n  method: get\n  operationId: list_assets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets\n  method: post\n  operationId: create_asset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets/{id}\n  method: get\n  operationId: get_asset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets/{id}\n  method: patch\n  operationId: update_asset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets/{id}\n  method: delete\n  operationId: delete_asset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /relationships\n\
  \  method: get\n  operationId: list_relationships\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /relationships\n  method: post\n  operationId: create_relationship\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /metamodel/asset-types/{asset_type_key}\n  method: get\n  operationId: get_asset_type\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /access-domains\n  method: get\n  operationId: list_access_domains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /analytics/assets/aggregate\n  method: post\n  operationId: aggregate_asset_analytics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analytics/assets/impact\n  method: post\n  operationId: impact_asset_analytics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/{id}\n  method: get\n  operationId: get_api_key\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys/{id}\n  method:\
  \ patch\n  operationId: update_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/{id}\n  method: delete\n  operationId: delete_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/{id}/rotate\n  method: post\n  operationId: rotate_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api-keys\n  method: post\n  operationId: create_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys\n  method: get\n  operationId: list_api_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets/{id}/attest\n  method: post\n  operationId: attest_asset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets/{id}/restore\n  method: post\n  operationId: restore_asset\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk/assets/archive\n  method: post\n  operationId: archive_bulk_assets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk/assets/attest\n  method: post\n  operationId: attest_bulk_assets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /bulk/assets/restore\n  method: post\n  operationId: restore_bulk_assets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk/assets\n  method: post\n  operationId: create_bulk_assets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk/assets\n  method: patch\n  operationId: patch_bulk_assets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /bulk/relationships/archive\n  method: post\n  operationId: archive_bulk_relationships\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk/relationships/restore\n  method: post\n  operationId: restore_bulk_relationships\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk/relationships\n  method: post\n  operationId: create_bulk_relationships\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk/relationships\n  method: patch\n  operationId: update_bulk_relationships\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /metamodel/asset-types\n  method: get\n  operationId: list_asset_types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metamodel/relationship-types/{relationship_type_key}\n  method: get\n  operationId: get_relationship_type\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /metamodel/relationship-types\n  method: get\n  operationId: list_relationship_types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metamodel\n  method: get\n  operationId: get_metamodel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /relationships/{id}/restore\n  method: post\n  operationId: restore_relationship\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /relationships/{id}\n  method: get\n  operationId: get_relationship\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /relationships/{id}\n  method: patch\n  operationId: update_relationship\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /relationships/{id}\n  method: delete\n  operationId: delete_relationship\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /roles\n  method: get\n  operationId: list_roles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scenarios\n  method:\
  \ get\n  operationId: list_scenarios\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/assets\n  method: post\n  operationId: search_assets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/relationships\n  method: post\n  operationId: search_relationships\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: get\n  operationId: list_users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/base.json\n  method: get\n  operationId: get_openapi_base_spec_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/base.yaml\n  method: get\n  operationId: get_openapi_base_spec_yaml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/typed.json\n  method: get\n  operationId: get_openapi_typed_spec_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/typed.yaml\n  method: get\n  operationId: get_openapi_typed_spec_yaml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/boldo-io/agentic-access/boldo-io-agentic-access.yml
summary_line: 45 operations · 24 acting
tags:
- Company
- Enterprise Architecture
- IT Mapping
- Application Portfolio Management
- CMDB
- MCP
- Software-as-a-Service
- France
---
