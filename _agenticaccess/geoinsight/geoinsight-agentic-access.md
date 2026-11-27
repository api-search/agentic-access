---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 24
api_specs:
- filename: geoinsight-collection-id-api-openapi.yml
  format: yaml
  label: GeoInsight Collection ID API
  slug: geoinsight-collection-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-collection-id-api-openapi.yml
- filename: geoinsight-collections-api-openapi.yml
  format: yaml
  label: GeoInsight Collections API
  slug: geoinsight-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-collections-api-openapi.yml
- filename: geoinsight-data-api-openapi.yml
  format: yaml
  label: GeoInsight Data API
  slug: geoinsight-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-data-api-openapi.yml
- filename: geoinsight-dggrs-id-api-openapi.yml
  format: yaml
  label: GeoInsight DGGRS ID API
  slug: geoinsight-dggrs-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-dggrs-id-api-openapi.yml
- filename: geoinsight-dggs-api-openapi.yml
  format: yaml
  label: GeoInsight DGGS API
  slug: geoinsight-dggs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-dggs-api-openapi.yml
- filename: geoinsight-items-api-openapi.yml
  format: yaml
  label: GeoInsight Items API
  slug: geoinsight-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-items-api-openapi.yml
- filename: geoinsight-root-api-openapi.yml
  format: yaml
  label: GeoInsight Root API
  slug: geoinsight-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-root-api-openapi.yml
- filename: geoinsight-zone-id-api-openapi.yml
  format: yaml
  label: GeoInsight Zone ID API
  slug: geoinsight-zone-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-zone-id-api-openapi.yml
- filename: geoinsight-zones-api-openapi.yml
  format: yaml
  label: GeoInsight Zones API
  slug: geoinsight-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-zones-api-openapi.yml
- filename: geoinsight-concept-id-api-openapi.yml
  format: yaml
  label: GeoInsight Concept ID API
  slug: geoinsight-concept-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-concept-id-api-openapi.yml
- filename: geoinsight-concepts-api-openapi.yml
  format: yaml
  label: GeoInsight Concepts API
  slug: geoinsight-concepts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-concepts-api-openapi.yml
- filename: geoinsight-conformance-api-openapi.yml
  format: yaml
  label: GeoInsight Conformance API
  slug: geoinsight-conformance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-conformance-api-openapi.yml
- filename: geoinsight-orders-api-openapi.yml
  format: yaml
  label: GeoInsight Orders API
  slug: geoinsight-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-orders-api-openapi.yml
consequence_counts:
  physical: 1
  read: 24
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GeoInsight Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
operation_count: 26
overview: 'GeoInsight exposes 26 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GeoInsight
provider_slug: geoinsight
slug: geoinsight-agentic-access
source_filename: geoinsight-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/geoinsight-collection-id-api-openapi.yml, openapi/geoinsight-collections-api-openapi.yml,\n  openapi/geoinsight-concept-id-api-openapi.yml, openapi/geoinsight-concepts-api-openapi.yml,\n  openapi/geoinsight-conformance-api-openapi.yml, openapi/geoinsight-data-api-openapi.yml, openapi/geoinsight-dggrs-id-api-openapi.yml,\n  openapi/geoinsight-dggs-api-openapi.yml, openapi/geoinsight-items-api-openapi.yml, openapi/geoinsight-orders-api-openapi.yml,\n  openapi/geoinsight-root-api-openapi.yml, openapi/geoinsight-zone-id-api-openapi.yml, openapi/geoinsight-zones-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 24\n    acting: 2\n  by_consequence:\n\
  \    read: 24\n    write: 1\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /collections/{collection_id}\n  method: get\n  operationId: collection_id_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections\n  method: get\n  operationId: utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}/queryables\n  method: get\n  operationId: queryables_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}/schema\n  method: get\n  operationId: schema_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /concepts/{concept_id}\n  method: get\n  operationId: concept_id_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /concepts\n  method: get\n  operationId: concepts_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conformance\n  method: get\n  operationId: conformance_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}/dggs/{dggrs_id}/zones/{zone_id}/data\n  method: get\n  operationId: collection_id_dggrs_id_zone_id_data_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /dggs/{dggrs_id}/zones/{zone_id}/data\n  method: get\n  operationId: dggs_id_zone_id_data_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dggs/{dggrs_id}/zones/{zone_id}/data\n  method: post\n  operationId: dggs_id_zone_id_data_post_utoipa_doc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collections/{collection_id}/dggs/{dggrs_id}\n  method: get\n  operationId: collection_id_dggrs_id_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dggs/{dggrs_id}\n  method: get\n  operationId: dggrs_id_utoipa_doc\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}/dggs\n  method: get\n  operationId: collection_id_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dggs\n  method: get\n  operationId: utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}/items\n  method: get\n  operationId: items_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}/items/{feature_id}\n  method: get\n  operationId: item_id_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: get\n  operationId: orders_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: post\n  operationId: create_order_utoipa_doc\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{order_id}\n  method: get\n  operationId: order_id_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{order_id}/jobs\n  method: get\n  operationId: jobs_utoipa_doc\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{order_id}/jobs/{job_id}\n  method: get\n  operationId: job_id_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: root_handler\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}/dggs/{dggrs_id}/zones/{zone_id}\n  method: get\n  operationId: collection_id_dggrs_id_zone_id_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dggs/{dggrs_id}/zones/{zone_id}\n  method: get\n  operationId: dggrs_id_zone_id_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}/dggs/{dggrs_id}/zones\n  method: get\n  operationId: collection_id_dggrs_id_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dggs/{dggrs_id}/zones\n  method: get\n  operationId: dggrs_id_utoipa_doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/geoinsight/agentic-access/geoinsight-agentic-access.yml
summary_line: 26 operations · 2 acting
tags:
- Geospatial
- DGGS
- Discrete Global Grid System
- Earth Observation
- Remote Sensing
- Spatial Data
- GIS
- Artificial Intelligence
- Machine Learning
- Analysis-ready data
- Spatial Tokens
- Sentinel-2
- Copernicus
- OGC
- STAC
- GeoParquet
- H3
---
