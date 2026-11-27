---
acting_count: 0
action_class_counts:
  connected: 37
api_specs:
- filename: gridstatus-api-info-api-openapi.yml
  format: yaml
  label: Grid Status API Info API
  slug: gridstatus-api-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridstatus/openapi/gridstatus-api-info-api-openapi.yml
- filename: gridstatus-api-usage-api-openapi.yml
  format: yaml
  label: Grid Status API Usage API
  slug: gridstatus-api-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridstatus/openapi/gridstatus-api-usage-api-openapi.yml
- filename: gridstatus-block-pricing-data-api-openapi.yml
  format: yaml
  label: Grid Status Block Pricing Data API
  slug: gridstatus-block-pricing-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridstatus/openapi/gridstatus-block-pricing-data-api-openapi.yml
- filename: gridstatus-constraints-api-openapi.yml
  format: yaml
  label: Grid Status Constraints API
  slug: gridstatus-constraints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridstatus/openapi/gridstatus-constraints-api-openapi.yml
- filename: gridstatus-csv-exports-api-openapi.yml
  format: yaml
  label: Grid Status CSV Exports API
  slug: gridstatus-csv-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridstatus/openapi/gridstatus-csv-exports-api-openapi.yml
- filename: gridstatus-dataset-audit-api-openapi.yml
  format: yaml
  label: Grid Status Dataset Audit API
  slug: gridstatus-dataset-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridstatus/openapi/gridstatus-dataset-audit-api-openapi.yml
- filename: gridstatus-dataset-metadata-api-openapi.yml
  format: yaml
  label: Grid Status Dataset Metadata API
  slug: gridstatus-dataset-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridstatus/openapi/gridstatus-dataset-metadata-api-openapi.yml
- filename: gridstatus-dataset-updates-api-openapi.yml
  format: yaml
  label: Grid Status Dataset Updates API
  slug: gridstatus-dataset-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridstatus/openapi/gridstatus-dataset-updates-api-openapi.yml
- filename: gridstatus-pricing-locations-api-openapi.yml
  format: yaml
  label: Grid Status Pricing Locations API
  slug: gridstatus-pricing-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridstatus/openapi/gridstatus-pricing-locations-api-openapi.yml
- filename: gridstatus-query-data-api-openapi.yml
  format: yaml
  label: Grid Status Query Data API
  slug: gridstatus-query-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridstatus/openapi/gridstatus-query-data-api-openapi.yml
- filename: gridstatus-reports-api-openapi.yml
  format: yaml
  label: Grid Status Reports API
  slug: gridstatus-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridstatus/openapi/gridstatus-reports-api-openapi.yml
- filename: gridstatus-outages-api-openapi.yml
  format: yaml
  label: Grid Status Outages API
  slug: gridstatus-outages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridstatus/openapi/gridstatus-outages-api-openapi.yml
consequence_counts:
  read: 37
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Grid Status Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 37
overview: 'Grid Status exposes 37 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 37 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Grid Status
provider_slug: gridstatus
slug: gridstatus-agentic-access
source_filename: gridstatus-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/gridstatus-api-info-api-openapi.yml, openapi/gridstatus-api-usage-api-openapi.yml,\n  openapi/gridstatus-block-pricing-data-api-openapi.yml, openapi/gridstatus-constraints-api-openapi.yml,\n  openapi/gridstatus-csv-exports-api-openapi.yml, openapi/gridstatus-dataset-audit-api-openapi.yml,\n  openapi/gridstatus-dataset-metadata-api-openapi.yml, openapi/gridstatus-dataset-updates-api-openapi.yml,\n  openapi/gridstatus-outages-api-openapi.yml, openapi/gridstatus-pricing-locations-api-openapi.yml,\n  openapi/gridstatus-query-data-api-openapi.yml, openapi/gridstatus-reports-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 37\n  by_consequence:\n\
  \    read: 37\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: api_info_v1__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api_usage\n  method: get\n  operationId: get_api_usage_endpoint_v1_api_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /block-pricing/{iso}\n  method: get\n  operationId: get_block_pricing_v1_block_pricing__iso__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /constraints\n  method: get\n  operationId: list_constraints_v1_constraints_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /constraints/contingencies\n\
  \  method: get\n  operationId: list_contingencies_v1_constraints_contingencies_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /constraints/locations/{location_gs_entity_id}/shift-factors\n  method: get\n  operationId: list_shift_factors_for_location_v1_constraints_locations__location_gs_entity_id__shift_factors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /constraints/locations/{location_gs_entity_id}/constraint-costs\n  method: get\n  operationId: list_constraint_costs_for_location_v1_constraints_locations__location_gs_entity_id__constraint_costs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /constraints/{constraint_id}/shift-factors\n  method: get\n \
  \ operationId: list_shift_factors_v1_constraints__constraint_id__shift_factors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /constraints/{constraint_id}/location\n  method: get\n  operationId: get_constraint_location_v1_constraints__constraint_id__location_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /constraints/binding\n  method: get\n  operationId: list_constraint_binding_rows_v1_constraints_binding_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /constraints/binding/locations\n  method: get\n  operationId: list_binding_constraints_with_locations_v1_constraints_binding_locations_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /constraints/{constraint_id}/binding_intervals_by_hour\n  method: get\n  operationId: list_constraint_binding_intervals_by_hour_v1_constraints__constraint_id__binding_intervals_by_hour_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /constraints/{constraint_id}/stats\n  method: get\n  operationId: list_constraint_stats_by_interval_v1_constraints__constraint_id__stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /constraints/binding/counts\n  method: get\n  operationId: list_constraint_binding_counts_by_period_v1_constraints_binding_counts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /constraints/binding/absolute-costs\n  method: get\n  operationId: list_constraint_binding_absolute_costs_by_period_v1_constraints_binding_absolute_costs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /constraints/binding/heat_map\n  method: get\n  operationId: get_constraint_binding_heat_map_v1_constraints_binding_heat_map_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /constraints/{gs_entity_id}\n  method: get\n  operationId: get_constraint_v1_constraints__gs_entity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /constraints/{constraint_id}/intervals\n  method: get\n  operationId: get_constraint_intervals_v1_constraints__constraint_id__intervals_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /constraints/{constraint_id}/contingencies\n  method: get\n  operationId: list_contingencies_for_constraint_v1_constraints__constraint_id__contingencies_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /csv-exports/{dataset_id}/{export_date}\n  method: get\n  operationId: get_export_presigned_url_v1_csv_exports__dataset_id___export_date__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /csv-exports/{dataset_id}\n  method: get\n  operationId: list_dataset_exports_v1_csv_exports__dataset_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /datasets/{dataset_id}/audit\n  method: get\n  operationId: get_dataset_audit_v1_datasets__dataset_id__audit_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets\n  method: get\n  operationId: list_datasets_v1_datasets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{dataset_id}\n  method: get\n  operationId: get_dataset_metadata_v1_datasets__dataset_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset-updates/{dataset_id}\n  method: get\n  operationId: dataset_updates_v1_dataset_updates__dataset_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /outages/ercot/active\n  method: get\n  operationId: list_ercot_active_outages_v1_outages_ercot_active_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outages/{market_id}/active\n  method: get\n  operationId: list_active_outages_v1_outages__market_id__active_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outages/pjm/search\n  method: get\n  operationId: search_pjm_outage_tickets_v1_outages_pjm_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outages/pjm/equipment\n  method: get\n  operationId: search_pjm_equipment_v1_outages_pjm_equipment_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outages/pjm/equipment/related-constraints\n  method: get\n  operationId: get_pjm_equipment_related_constraints_v1_outages_pjm_equipment_related_constraints_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outages/pjm/{ticket_id}\n  method: get\n  operationId: get_pjm_outage_ticket_detail_v1_outages_pjm__ticket_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing_locations\n  method: get\n  operationId: list_pricing_locations_v1_pricing_locations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing_locations/nearby\n  method: get\n  operationId: list_nearby_pricing_locations_v1_pricing_locations_nearby_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing_locations/{gs_entity_id}\n  method: get\n  operationId: get_pricing_location_v1_pricing_locations__gs_entity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{dataset_id}/query\n  method: get\n  operationId: query_dataset_v1_datasets__dataset_id__query_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{dataset_id}/query/{filter_column_id}/{filter_value_path}\n  method: get\n  operationId: query_dataset_column_value_v1_datasets__dataset_id__query__filter_column_id___filter_value_path__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/daily_peak/{iso}\n  method: get\n  operationId: get_daily_peak_report_v1_reports_daily_peak__iso__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gridstatus/agentic-access/gridstatus-agentic-access.yml
summary_line: 37 operations
tags:
- Day-Ahead Prices
- Electricity
- Grid Data
- Energy Markets
- LMP
- Load
- Fuel Mix
- Open Source
---
