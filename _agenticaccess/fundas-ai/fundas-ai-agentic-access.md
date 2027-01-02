---
acting_count: 41
action_class_counts:
  acting: 41
  connected: 72
api_specs:
- filename: fundas-ai-account-api-openapi.yml
  format: yaml
  label: Fundas Account API
  slug: fundas-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-account-api-openapi.yml
- filename: fundas-ai-alerts-api-openapi.yml
  format: yaml
  label: Fundas Alerts API
  slug: fundas-ai-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-alerts-api-openapi.yml
- filename: fundas-ai-answers-api-openapi.yml
  format: yaml
  label: Fundas Answers API
  slug: fundas-ai-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-answers-api-openapi.yml
- filename: fundas-ai-any-metric-api-openapi.yml
  format: yaml
  label: Fundas Any metric API
  slug: fundas-ai-any-metric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-any-metric-api-openapi.yml
- filename: fundas-ai-delta-loads-api-openapi.yml
  format: yaml
  label: Fundas Delta loads API
  slug: fundas-ai-delta-loads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-delta-loads-api-openapi.yml
- filename: fundas-ai-freight-supply-chains-api-openapi.yml
  format: yaml
  label: Fundas Freight & supply chains API
  slug: fundas-ai-freight-supply-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-freight-supply-chains-api-openapi.yml
- filename: fundas-ai-housing-construction-api-openapi.yml
  format: yaml
  label: Fundas Housing & construction API
  slug: fundas-ai-housing-construction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-housing-construction-api-openapi.yml
- filename: fundas-ai-mcp-api-openapi.yml
  format: yaml
  label: Fundas MCP API
  slug: fundas-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-mcp-api-openapi.yml
- filename: fundas-ai-metadata-api-openapi.yml
  format: yaml
  label: Fundas Metadata API
  slug: fundas-ai-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-metadata-api-openapi.yml
- filename: fundas-ai-public-companies-api-openapi.yml
  format: yaml
  label: Fundas Public companies API
  slug: fundas-ai-public-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-public-companies-api-openapi.yml
- filename: fundas-ai-query-api-openapi.yml
  format: yaml
  label: Fundas Query API
  slug: fundas-ai-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-query-api-openapi.yml
- filename: fundas-ai-restaurants-food-api-openapi.yml
  format: yaml
  label: Fundas Restaurants & food API
  slug: fundas-ai-restaurants-food-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-restaurants-food-api-openapi.yml
- filename: fundas-ai-retail-e-commerce-api-openapi.yml
  format: yaml
  label: Fundas Retail & e-commerce API
  slug: fundas-ai-retail-e-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-retail-e-commerce-api-openapi.yml
- filename: fundas-ai-small-business-loans-api-openapi.yml
  format: yaml
  label: Fundas Small business loans API
  slug: fundas-ai-small-business-loans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-small-business-loans-api-openapi.yml
- filename: fundas-ai-travel-tourism-api-openapi.yml
  format: yaml
  label: Fundas Travel & tourism API
  slug: fundas-ai-travel-tourism-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-travel-tourism-api-openapi.yml
- filename: fundas-ai-world-economy-api-openapi.yml
  format: yaml
  label: Fundas World economy API
  slug: fundas-ai-world-economy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-world-economy-api-openapi.yml
consequence_counts:
  physical: 4
  read: 72
  safety-critical: 1
  write: 36
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Fundas Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/account/keys/{prefix}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/account/push/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/auth/start
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/site-screen/trade-area
operation_count: 113
overview: 'Fundas exposes 113 API operations that an AI agent could call, of which 41 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 72 read, 36 write, 4 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fundas
provider_slug: fundas-ai
slug: fundas-ai-agentic-access
source_filename: fundas-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/fundas-ai-skyread-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 113\n  by_action_class:\n    connected: 72\n    acting: 41\n  by_consequence:\n    read: 72\n    write: 36\n    physical: 4\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/macro/worldbank\n  method: get\n  operationId: api_worldbank_api_v1_macro_worldbank_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/retail/cpi\n  method: get\n  operationId: api_cpi_api_v1_retail_cpi_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/food/recalls\n  method: get\n  operationId: api_recalls_api_v1_food_recalls_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/food/commodities\n  method: get\n  operationId: api_commodities_api_v1_food_commodities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/logistics/ports\n  method: get\n  operationId: api_ports_api_v1_logistics_ports_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cruise/sanitation\n  method: get\n  operationId: api_sanitation_api_v1_cruise_sanitation_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/loans/outcomes\n  method: get\n  operationId: api_loan_outcomes_api_v1_loans_outcomes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/fundamentals\n  method: get\n  operationId: api_fundamentals_api_v1_companies_fundamentals_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/lookup\n  method: get\n  operationId: api_company_lookup_api_v1_companies_lookup_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/lookup\n  method: post\n  operationId: api_company_lookup_post_api_v1_companies_lookup_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/companies/peers\n  method: get\n  operationId: api_company_peers_api_v1_companies_peers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/benchmarks\n  method: get\n  operationId: api_company_benchmarks_api_v1_companies_benchmarks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/establishments\n  method: get\n  operationId: api_establishments_api_v1_establishments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/logistics/rivers\n  method: get\n  operationId: api_rivers_api_v1_logistics_rivers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/logistics/weather-alerts\n  method: get\n  operationId: api_weather_alerts_api_v1_logistics_weather_alerts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/logistics/trade\n  method: get\n  operationId: api_trade_api_v1_logistics_trade_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/housing/market\n  method: get\n  operationId: api_housing_api_v1_housing_market_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/series/{metric_id}\n  method: get\n  operationId: api_series_api_v1_series__metric_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/series/{metric_id}\n  method: get\n  operationId: api_series_csv_api_v1_export_series__metric_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/metadata/ontology\n  method: get\n  operationId: api_ontology_api_v1_metadata_ontology_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/metadata/sources\n  method: get\n  operationId: api_sources_api_v1_metadata_sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/metadata/licensing\n  method: get\n  operationId: api_licensing_api_v1_metadata_licensing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/metadata/master\n  method: get\n  operationId: api_master_api_v1_metadata_master_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/metadata/catalog\n  method: get\n  operationId: api_catalog_api_v1_metadata_catalog_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/metadata/metric/{metric_id}\n  method: get\n  operationId: api_metric_api_v1_metadata_metric__metric_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/metadata/metric/{metric_id}/entities\n  method: get\n  operationId: api_metric_entities_api_v1_metadata_metric__metric_id__entities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/metadata/datasets\n  method: get\n  operationId: api_datasets_api_v1_metadata_datasets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/delta\n  method: get\n  operationId: api_delta_summary_api_v1_delta_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/delta/{dataset}\n  method: get\n  operationId: api_delta_api_v1_delta__dataset__get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sql\n  method: post\n  operationId: api_sql_api_v1_sql_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/industries\n  method: get\n  operationId: api_industries_api_v1_industries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/local/areas\n  method: get\n  operationId: api_local_areas_api_v1_local_areas_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/local/areas\n  method: post\n  operationId:\
  \ api_local_areas_post_api_v1_local_areas_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/local/profile\n  method: get\n  operationId: api_local_profile_api_v1_local_profile_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/local/profile\n  method: post\n  operationId: api_local_profile_post_api_v1_local_profile_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/local/demand\n  method: get\n  operationId: api_local_demand_api_v1_local_demand_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/local/rank\n  method: get\n  operationId: api_local_rank_api_v1_local_rank_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/site-screen\n  method: get\n  operationId: api_site_screen_api_v1_site_screen_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/site-screen/lookalike\n  method: post\n  operationId: api_site_lookalike_api_v1_site_screen_lookalike_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/site-screen/templates\n\
  \  method: get\n  operationId: api_site_screen_templates_api_v1_site_screen_templates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/site-screen/trade-area\n  method: get\n  operationId: api_site_trade_area_api_v1_site_screen_trade_area_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/site-screen/trade-area\n  method: post\n  operationId: api_site_trade_area_post_api_v1_site_screen_trade_area_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/site-screen/compare\n\
  \  method: get\n  operationId: api_site_compare_api_v1_site_screen_compare_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/site-screen/compare\n  method: post\n  operationId: api_site_compare_post_api_v1_site_screen_compare_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/site-screen/map\n  method: get\n  operationId: api_site_map_api_v1_site_screen_map_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/site-screen/report-card\n  method: post\n  operationId: api_site_report_card_api_v1_site_screen_report_card_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/site-screen/resolve\n  method: get\n  operationId: api_site_resolve_api_v1_site_screen_resolve_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/site-screen/resolve\n  method: post\n  operationId: api_site_resolve_post_api_v1_site_screen_resolve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/site-screen/housing-profile\n  method: get\n\
  \  operationId: api_site_housing_profile_api_v1_site_screen_housing_profile_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/site-screen/housing-map\n  method: get\n  operationId: api_site_housing_map_api_v1_site_screen_housing_map_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/briefings\n  method: get\n  operationId: api_briefing_topics_api_v1_briefings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/briefings/{topic}\n  method: get\n  operationId: api_briefing_api_v1_briefings__topic__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/briefings/{topic}/my-costs\n  method: get\n  operationId: api_my_costs_api_v1_briefings__topic__my_costs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/briefings/{topic}/what-if\n  method: post\n  operationId: api_what_if_api_v1_briefings__topic__what_if_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/procurement/audit-dispute/series\n  method: get\n  operationId: api_audit_dispute_series_api_v1_procurement_audit_dispute_series_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/procurement/audit-dispute\n\
  \  method: post\n  operationId: api_audit_dispute_api_v1_procurement_audit_dispute_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/search\n  method: get\n  operationId: api_search_api_v1_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: post\n  operationId: api_search_post_api_v1_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports\n  method: get\n  operationId: api_report_list_api_v1_reports_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/{industry}\n  method: get\n  operationId: api_report_api_v1_reports__industry__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/industry-codes\n  method: get\n  operationId: api_industry_codes_api_v1_industry_codes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/industry-codes/{code}\n  method: get\n  operationId: api_industry_code_api_v1_industry_codes__code__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/industry-codes/portfolio\n  method: post\n  operationId: api_industry_portfolio_api_v1_industry_codes_portfolio_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/industry-codes/{code}/memo.docx\n  method: get\n  operationId: api_industry_code_memo_api_v1_industry_codes__code__memo_docx_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/industry-codes/{code}/memo\n  method: get\n  operationId: api_industry_code_memo_json_api_v1_industry_codes__code__memo_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/graph\n  method: get\n  operationId: api_graph_api_v1_graph_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/graph/nodes/{node}\n  method: get\n  operationId: api_graph_node_api_v1_graph_nodes__node__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/graph/impacts/{industry}\n  method: get\n  operationId: api_graph_impacts_api_v1_graph_impacts__industry__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sensitivities\n  method: get\n  operationId: api_sensitivities_api_v1_sensitivities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alerts\n  method: get\n  operationId: api_alerts_api_v1_alerts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alerts\n  method: post\n  operationId: api_create_alert_api_v1_alerts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/alerts/events\n  method: get\n  operationId: api_alert_events_api_v1_alerts_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alerts/{alert_id}\n  method: delete\n  operationId: api_delete_alert_api_v1_alerts__alert_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/cost-structure/{topic}\n  method: get\n  operationId: api_cost_structure_api_v1_account_cost_structure__topic__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/cost-structure/{topic}\n  method: put\n  operationId: api_save_cost_structure_api_v1_account_cost_structure__topic__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/cost-structure/{topic}\n  method: delete\n  operationId: api_delete_cost_structure_api_v1_account_cost_structure__topic__delete\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account\n  method: get\n  operationId: api_account_api_v1_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account\n  method: delete\n  operationId: api_account_delete_api_v1_account_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/start-suggestion\n  method: get\n  operationId: api_start_suggestion_api_v1_account_start_suggestion_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/accept-terms\n  method: post\n  operationId: api_accept_terms_api_v1_account_accept_terms_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/push/key\n  method: get\n  operationId: api_push_key_api_v1_push_key_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/push\n  method: post\n  operationId: api_push_on_api_v1_account_push_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/push/status\n  method: post\n  operationId: api_push_status_api_v1_account_push_status_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/push/off\n  method: post\n  operationId: api_push_off_api_v1_account_push_off_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/push/test\n  method: post\n  operationId: api_push_test_api_v1_account_push_test_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/keys\n  method: post\n  operationId: api_account_new_key_api_v1_account_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/keys/{prefix}\n  method: delete\n  operationId: api_account_revoke_key_api_v1_account_keys__prefix__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange:\
  \ true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/account/disconnect-assistants\n  method: post\n  operationId: api_account_disconnect_api_v1_account_disconnect_assistants_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/export\n  method: get\n  operationId: api_account_export_api_v1_account_export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/restart\n  method: post\n  operationId: api_account_restart_api_v1_account_restart_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/upgrade\n  method: post\n  operationId: api_account_upgrade_api_v1_account_upgrade_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/site-addon\n  method: post\n  operationId: api_site_addon_add_api_v1_account_site_addon_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/account/site-addon\n  method: delete\n  operationId: api_site_addon_remove_api_v1_account_site_addon_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/members\n  method: get\n  operationId: api_members_api_v1_account_members_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/members\n  method: post\n  operationId: api_invite_api_v1_account_members_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/account/members/{member_id}\n  method: delete\n  operationId: api_remove_member_api_v1_account_members__member_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/members/{member_id}/owner\n  method: post\n  operationId: api_make_owner_api_v1_account_members__member_id__owner_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/start\n  method: post\n  operationId: api_sign_in_start_api_v1_auth_start_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/verify\n  method: post\n  operationId: api_sign_in_verify_api_v1_auth_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/providers\n  method: get\n  operationId: api_auth_providers_api_v1_auth_providers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/handoff\n  method: post\n  operationId: api_handoff_start_api_v1_auth_handoff_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/handoff/claim\n  method: post\n  operationId: api_handoff_claim_api_v1_auth_handoff_claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/handoff/cancel\n  method: post\n  operationId: api_handoff_cancel_api_v1_auth_handoff_cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/sign-out\n  method: post\n  operationId: api_sign_out_api_v1_auth_sign_out_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/me\n  method: get\n  operationId: api_auth_me_api_v1_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/billing-portal\n  method: post\n  operationId: api_billing_portal_api_v1_account_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/phone\n  method: post\n  operationId: api_phone_confirm_api_v1_billing_phone_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/checkout\n  method: post\n  operationId: api_checkout_api_v1_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (33 KB total) ---\n# Full source: https://artifacts.apis.io/fundas-ai/agentic-access/fundas-ai-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/fundas-ai/agentic-access/fundas-ai-agentic-access.yml
summary_line: 113 operations · 41 acting · 1 human-in-the-loop
tags:
- Company
- Customer Intelligence
- E-Commerce
- Economic Data
- Public Data
- MCP
- Shopify
- BigCommerce
- Site Selection
- AI Agents
---
