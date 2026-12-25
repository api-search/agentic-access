---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 32
api_specs:
- filename: umbralabinc-client-credentials-api-openapi.yml
  format: yaml
  label: Umbra Client Credentials API
  slug: umbralabinc-client-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-client-credentials-api-openapi.yml
- filename: umbralabinc-collections-api-openapi.yml
  format: yaml
  label: Umbra Collections API
  slug: umbralabinc-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-collections-api-openapi.yml
- filename: umbralabinc-collectmetadata-api-openapi.yml
  format: yaml
  label: Umbra Collect Metadata API
  slug: umbralabinc-collectmetadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-collectmetadata-api-openapi.yml
- filename: umbralabinc-collects-api-openapi.yml
  format: yaml
  label: Umbra Collects API
  slug: umbralabinc-collects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-collects-api-openapi.yml
- filename: umbralabinc-contracts-api-openapi.yml
  format: yaml
  label: Umbra Contracts API
  slug: umbralabinc-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-contracts-api-openapi.yml
- filename: umbralabinc-deliveryconfig-api-openapi.yml
  format: yaml
  label: Umbra Delivery Config API
  slug: umbralabinc-deliveryconfig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-deliveryconfig-api-openapi.yml
- filename: umbralabinc-direct-downlink-comms-api-openapi.yml
  format: yaml
  label: Umbra Direct Downlink Comms API
  slug: umbralabinc-direct-downlink-comms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-direct-downlink-comms-api-openapi.yml
- filename: umbralabinc-direct-downlink-sites-api-openapi.yml
  format: yaml
  label: Umbra Direct Downlink Sites API
  slug: umbralabinc-direct-downlink-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-direct-downlink-sites-api-openapi.yml
- filename: umbralabinc-feasibility-api-openapi.yml
  format: yaml
  label: Umbra Feasibility API
  slug: umbralabinc-feasibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-feasibility-api-openapi.yml
- filename: umbralabinc-organizations-api-openapi.yml
  format: yaml
  label: Umbra Organizations API
  slug: umbralabinc-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-organizations-api-openapi.yml
- filename: umbralabinc-preview-image-api-openapi.yml
  format: yaml
  label: Umbra Preview Image API
  slug: umbralabinc-preview-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-preview-image-api-openapi.yml
- filename: umbralabinc-product-constraints-api-openapi.yml
  format: yaml
  label: Umbra Product Constraints API
  slug: umbralabinc-product-constraints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-product-constraints-api-openapi.yml
- filename: umbralabinc-redelivery-api-openapi.yml
  format: yaml
  label: Umbra Redelivery API
  slug: umbralabinc-redelivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-redelivery-api-openapi.yml
- filename: umbralabinc-restricted-access-areas-api-openapi.yml
  format: yaml
  label: Umbra Restricted Access Areas API
  slug: umbralabinc-restricted-access-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-restricted-access-areas-api-openapi.yml
- filename: umbralabinc-rev-passes-api-openapi.yml
  format: yaml
  label: Umbra Rev Passes API
  slug: umbralabinc-rev-passes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-rev-passes-api-openapi.yml
- filename: umbralabinc-search-api-openapi.yml
  format: yaml
  label: Umbra Search API
  slug: umbralabinc-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-search-api-openapi.yml
- filename: umbralabinc-tasks-api-openapi.yml
  format: yaml
  label: Umbra Tasks API
  slug: umbralabinc-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-tasks-api-openapi.yml
- filename: umbralabinc-thumbnail-api-openapi.yml
  format: yaml
  label: Umbra Thumbnail API
  slug: umbralabinc-thumbnail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-thumbnail-api-openapi.yml
consequence_counts:
  read: 32
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Umbra Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 49
overview: 'Umbra exposes 49 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Umbra
provider_slug: umbralabinc
slug: umbralabinc-agentic-access
source_filename: umbralabinc-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/umbralabinc-admin-api-openapi.yml, openapi/umbralabinc-delivery-api-openapi.yml,\n  openapi/umbralabinc-stac-api-v2-api-openapi.yml, openapi/umbralabinc-stac-archive-api-openapi.yml,\n  openapi/umbralabinc-tasking-api-openapi.yml, openapi/umbralabinc-tiles-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 49\n  by_action_class:\n    connected: 32\n    acting: 17\n  by_consequence:\n    read: 32\n    write: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /contracts\n  method: get\n  operationId: get_contracts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /contracts/{contract_id}\n  method: get\n  operationId: get_contracts_by_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/{contract_id}/geofences\n  method: get\n  operationId: list_contract_geofences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /m2m/token\n  method: get\n  operationId: get_token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /m2m/token\n  method: put\n  operationId: rotate_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /m2m/token\n  method: post\n  operationId: create_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /m2m/token\n  method: delete\n  operationId: delete_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/constraints\n  method: get\n  operationId: list_all_product_constraints_for_logged_in_org\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/settings\n\
  \  method: get\n  operationId: get_organization_settings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product-constraints/constraints\n  method: get\n  operationId: get_constraints_for_contract_or_org_default\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collect-metadata/schema\n  method: get\n  operationId: get_schema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /delivery-config/\n  method: get\n  operationId: list_delivery_configs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /delivery-config/\n  method: post\n  operationId: post_delivery_config\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /delivery-config/{delivery_config_id}\n  method: delete\n  operationId: delete_delivery_config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /delivery-config/{delivery_config_id}/verify\n  method: post\n  operationId: verify_delivery_config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /redelivery/\n  method: post\n  operationId: request_redelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: Landing_Page__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections\n  method: get\n  operationId: Get_Collections_collections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}\n  method: get\n  operationId: Get_Collection_collections__collection_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}/items\n  method: get\n  operationId: Get_ItemCollection_collections__collection_id__items_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}/items/{item_id}\n  method: get\n  operationId: Get_Item_collections__collection_id__items__item_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  operationId: Search_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: Search_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections\n  method: get\n  operationId: Get_Collections_collections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}\n  method: get\n  operationId: Get_Collection_collections__collection_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}/items\n  method: get\n  operationId: Get_ItemCollection_collections__collection_id__items_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}/items/{item_id}\n  method: get\n  operationId: Get_Item_collections__collection_id__items__item_id__get\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  operationId: Search_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: Search_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /thumbnail/{archive_id}\n  method: get\n  operationId: get_thumbnail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collects/search\n  method: post\n  operationId: post_search_collects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collects/{id}\n  method: get\n  operationId: get_collect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /direct-downlink-comms\n  method: get\n  operationId: get_direct_downlink_comms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /direct-downlink-comms/{id}\n  method: patch\n  operationId: update_direct_downlink_comm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /direct-downlink-sites\n  method: post\n\
  \  operationId: post_direct_downlink_site\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /direct-downlink-sites/search\n  method: post\n  operationId: post_search_direct_downlink_sites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /direct-downlink-sites/{id}\n  method: get\n  operationId: get_direct_downlink_site\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /direct-downlink-sites/{id}\n  method: patch\n  operationId:\
  \ patch_direct_downlink_site\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feasibilities\n  method: post\n  operationId: create_feasibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feasibilities/{id}\n  method: get\n  operationId: get_feasibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /restricted-access-areas\n  method: get\n  operationId: get_restricted_access_areas\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rev-passes\n  method: get\n  operationId: get_rev_passes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rev-passes/{id}/axe-blades\n  method: get\n  operationId: get_rev_pass_axe_blades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks\n  method: post\n  operationId: create_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/archive-tasks\n  method: post\n  operationId: create_archive_tasks\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/search\n  method: post\n  operationId: post_search_tasks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}\n  method: get\n  operationId: get_task\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{id}/cancel\n  method: patch\n  operationId: cancel_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cog/preview\n  method: get\n  operationId: preview_cog_preview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/umbralabinc/agentic-access/umbralabinc-agentic-access.yml
summary_line: 49 operations · 17 acting
tags:
- Company
- Space
- Satellites
- Synthetic Aperture Radar
- Remote Sensing
- Earth Observation
- Geospatial
---
