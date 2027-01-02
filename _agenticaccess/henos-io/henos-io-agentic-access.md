---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 25
api_specs:
- filename: henos-io-actions-api-openapi.yml
  format: yaml
  label: henosis Actions API
  slug: henos-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-actions-api-openapi.yml
- filename: henos-io-connections-api-openapi.yml
  format: yaml
  label: henosis Connections API
  slug: henos-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-connections-api-openapi.yml
- filename: henos-io-documents-api-openapi.yml
  format: yaml
  label: henosis Documents API
  slug: henos-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-documents-api-openapi.yml
- filename: henos-io-entities-api-openapi.yml
  format: yaml
  label: henosis Entities API
  slug: henos-io-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-entities-api-openapi.yml
- filename: henos-io-explorer-api-openapi.yml
  format: yaml
  label: henosis Explorer API
  slug: henos-io-explorer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-explorer-api-openapi.yml
- filename: henos-io-graph-api-openapi.yml
  format: yaml
  label: henosis Graph API
  slug: henos-io-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-graph-api-openapi.yml
- filename: henos-io-health-api-openapi.yml
  format: yaml
  label: henosis Health API
  slug: henos-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-health-api-openapi.yml
- filename: henos-io-observations-api-openapi.yml
  format: yaml
  label: henosis Observations API
  slug: henos-io-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-observations-api-openapi.yml
- filename: henos-io-ontology-api-openapi.yml
  format: yaml
  label: henosis Ontology API
  slug: henos-io-ontology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-ontology-api-openapi.yml
- filename: henos-io-project-api-openapi.yml
  format: yaml
  label: henosis Project API
  slug: henos-io-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-project-api-openapi.yml
- filename: henos-io-relationships-api-openapi.yml
  format: yaml
  label: henosis Relationships API
  slug: henos-io-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-relationships-api-openapi.yml
- filename: henos-io-search-api-openapi.yml
  format: yaml
  label: henosis Search API
  slug: henos-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-search-api-openapi.yml
- filename: henos-io-select-api-openapi.yml
  format: yaml
  label: henosis Select API
  slug: henos-io-select-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-select-api-openapi.yml
- filename: henos-io-stream-api-openapi.yml
  format: yaml
  label: henosis Stream API
  slug: henos-io-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-stream-api-openapi.yml
consequence_counts:
  read: 25
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: henosis Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 30
overview: 'henosis exposes 30 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: henosis
provider_slug: henos-io
slug: henos-io-agentic-access
source_filename: henos-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/henos-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 25\n    acting: 5\n  by_consequence:\n    read: 25\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /explorer\n  method: get\n  operationId: _index_explorer_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/action-requests\n  method: get\n\
  \  operationId: list_action_requests_v1_action_requests_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/action-requests/{request_id}/approve\n  method: post\n  operationId: approve_action_request_v1_action_requests__request_id__approve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/action-requests/{request_id}/reject\n  method: post\n  operationId: reject_action_request_v1_action_requests__request_id__reject_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/actions\n  method: get\n  operationId: list_actions_v1_actions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/actions/{action}\n  method: get\n  operationId: describe_action_v1_actions__action__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/actions/{action}\n  method: post\n  operationId: perform_action_v1_actions__action__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections\n  method: get\n  operationId: list_connections_v1_connections_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{name}/test\n  method: post\n  operationId: test_connection_v1_connections__name__test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/entities/{type}\n  method: get\n  operationId: list_entities_v1_entities__type__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{type}/facets/{field}\n  method: get\n  operationId: facet_values_v1_entities__type__facets__field__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{type}/search\n  method: post\n  operationId: search_entities_v1_entities__type__search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{type}/{id}\n  method: get\n  operationId: get_entity_v1_entities__type___id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{type}/{id}/actions/{action}\n  method: post\n  operationId: perform_action_on_entity_v1_entities__type___id__actions__action__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/entities/{type}/{id}/documents/{name}\n  method: get\n  operationId: get_document_v1_entities__type___id__documents__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{type}/{id}/impact\n  method: get\n  operationId: impact_v1_entities__type___id__impact_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{type}/{id}/observations\n  method: get\n  operationId: get_observations_v1_entities__type___id__observations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{type}/{id}/observations/latest\n  method: get\n  operationId: get_latest_observation_v1_entities__type___id__observations_latest_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{type}/{id}/relationships\n  method: get\n  operationId: get_relationships_v1_entities__type___id__relationships_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{type}/{id}/traverse\n  method: get\n  operationId: traverse_v1_entities__type___id__traverse_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/graph\n  method: get\n  operationId: network_graph_v1_graph_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mix\n  method: get\n  operationId: get_mix_v1_mix_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/project\n  method: get\n  operationId: project_v1_project_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: search_entities_v1_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/select\n  method: get\n  operationId: select_v1_select_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: get\n  operationId: sources_v1_sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/stream\n  method: get\n  operationId: stream_v1_stream_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/types\n  method: get\n  operationId: list_types_v1_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/types/{name}\n  method: get\n  operationId: get_type_v1_types__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/henos-io/agentic-access/henos-io-agentic-access.yml
summary_line: 30 operations · 5 acting
tags:
- Company
- Asset Management
- Digital Twin
- Knowledge Graph
- Ontology
- MCP
- Open Source
- Industrial Data
- Python
---
