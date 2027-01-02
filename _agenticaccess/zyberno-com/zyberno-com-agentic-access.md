---
acting_count: 36
action_class_counts:
  acting: 36
  connected: 79
api_specs:
- filename: zyberno-com-admin-api-openapi.yml
  format: yaml
  label: Zyberno Admin API
  slug: zyberno-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-admin-api-openapi.yml
- filename: zyberno-com-dashboard-api-openapi.yml
  format: yaml
  label: Zyberno Dashboard API
  slug: zyberno-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-dashboard-api-openapi.yml
- filename: zyberno-com-data-viewer-api-openapi.yml
  format: yaml
  label: Zyberno Data Viewer API
  slug: zyberno-com-data-viewer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-data-viewer-api-openapi.yml
- filename: zyberno-com-debug-api-openapi.yml
  format: yaml
  label: Zyberno Debug API
  slug: zyberno-com-debug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-debug-api-openapi.yml
- filename: zyberno-com-edgar-api-openapi.yml
  format: yaml
  label: Zyberno Edgar API
  slug: zyberno-com-edgar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-edgar-api-openapi.yml
- filename: zyberno-com-health-api-openapi.yml
  format: yaml
  label: Zyberno Health API
  slug: zyberno-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-health-api-openapi.yml
- filename: zyberno-com-mcp-api-openapi.yml
  format: yaml
  label: Zyberno MCP API
  slug: zyberno-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-mcp-api-openapi.yml
- filename: zyberno-com-newsletter-api-openapi.yml
  format: yaml
  label: Zyberno Newsletter API
  slug: zyberno-com-newsletter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-newsletter-api-openapi.yml
- filename: zyberno-com-og-image-api-openapi.yml
  format: yaml
  label: Zyberno Og Image API
  slug: zyberno-com-og-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-og-image-api-openapi.yml
- filename: zyberno-com-public-api-api-openapi.yml
  format: yaml
  label: Zyberno Public API
  slug: zyberno-com-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-public-api-api-openapi.yml
- filename: zyberno-com-robots-txt-api-openapi.yml
  format: yaml
  label: Zyberno Robots.txt API
  slug: zyberno-com-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-robots-txt-api-openapi.yml
- filename: zyberno-com-screener-api-api-openapi.yml
  format: yaml
  label: Zyberno Screener API
  slug: zyberno-com-screener-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-screener-api-api-openapi.yml
- filename: zyberno-com-screener-api-openapi.yml
  format: yaml
  label: Zyberno Screener API
  slug: zyberno-com-screener-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-screener-api-openapi.yml
- filename: zyberno-com-screener-test-api-openapi.yml
  format: yaml
  label: Zyberno Screener Test API
  slug: zyberno-com-screener-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-screener-test-api-openapi.yml
- filename: zyberno-com-sec-edgar-financial-data-api-api-openapi.yml
  format: yaml
  label: Zyberno SEC EDGAR Financial Data API
  slug: zyberno-com-sec-edgar-financial-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-sec-edgar-financial-data-api-api-openapi.yml
- filename: zyberno-com-stocks-api-openapi.yml
  format: yaml
  label: Zyberno Stocks API
  slug: zyberno-com-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-stocks-api-openapi.yml
- filename: zyberno-com-visits-api-openapi.yml
  format: yaml
  label: Zyberno Visits API
  slug: zyberno-com-visits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-visits-api-openapi.yml
- filename: zyberno-com-well-known-api-openapi.yml
  format: yaml
  label: Zyberno .well Known API
  slug: zyberno-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyberno-com/openapi/zyberno-com-well-known-api-openapi.yml
consequence_counts:
  physical: 1
  read: 79
  safety-critical: 4
  write: 31
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Zyberno Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/reset-positions
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dashboard/api/control/{action}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dashboard/api/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dashboard/api/reset-circuit-breakers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /newsletter/digest/send
operation_count: 115
overview: 'Zyberno exposes 115 API operations that an AI agent could call, of which 36 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 79 read, 31 write, 1 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Zyberno
provider_slug: zyberno-com
slug: zyberno-com-agentic-access
source_filename: zyberno-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/zyberno-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 115\n  by_action_class:\n    connected: 79\n    acting: 36\n  by_consequence:\n    read: 79\n    write: 31\n    safety-critical: 4\n    physical: 1\n  human_in_the_loop_required: 4\noperations:\n- path: /{path}\n  method: options\n  operationId: options_handler__path__options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edgar/company/{ticker}\n  method: get\n  operationId: get_company_info_edgar_company__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edgar/filings/{ticker}\n  method: get\n  operationId: get_company_filings_edgar_filings__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edgar/form4/{accession_number}\n  method: get\n  operationId: get_form4_edgar_form4__accession_number__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edgar/companies\n  method: get\n  operationId: get_all_companies_edgar_companies_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edgar/stock/{ticker}/market-data\n  method: get\n  operationId: get_market_data_edgar_stock__ticker__market_data_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edgar/stock/{ticker}/time-series\n  method: get\n  operationId: get_time_series_data_edgar_stock__ticker__time_series_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edgar/stock/{ticker}/screening-metrics\n  method: get\n  operationId: get_screening_metrics_edgar_stock__ticker__screening_metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edgar/stock/{ticker}/full-analysis\n  method: get\n  operationId: get_full_analysis_edgar_stock__ticker__full_analysis_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edgar/stock/{ticker}/optimized\n  method: get\n\
  \  operationId: get_optimized_stock_data_edgar_stock__ticker__optimized_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edgar/stocks/bulk-optimized\n  method: post\n  operationId: get_bulk_optimized_stocks_edgar_stocks_bulk_optimized_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edgar/screen\n  method: post\n  operationId: screen_stocks_edgar_screen_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /edgar/screen/sectors\n  method: get\n  operationId: get_available_sectors_edgar_screen_sectors_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edgar/admin/consolidate-cache\n  method: post\n  operationId: consolidate_cache_data_edgar_admin_consolidate_cache_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /edgar/cache/stats\n  method: get\n  operationId: get_cache_statistics_edgar_cache_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/mcp-stats\n  method: get\n  operationId: mcp_stats_admin_mcp_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /admin/stocks\n  method: get\n  operationId: get_stocks_to_cache_admin_stocks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/stocks\n  method: post\n  operationId: add_stock_to_cache_admin_stocks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/stocks/{symbol}\n  method: delete\n  operationId: remove_stock_admin_stocks__symbol__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/reset-positions\n\
  \  method: post\n  operationId: reset_processing_positions_admin_reset_positions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/rebuild-from-source\n  method: post\n  operationId: rebuild_from_source_admin_rebuild_from_source_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/refresh-stocks\n  method: post\n  operationId: refresh_stocks_admin_refresh_stocks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/rebuild-filter-indexes\n  method: post\n  operationId: rebuild_filter_indexes_admin_rebuild_filter_indexes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/recompute-momentum\n  method: post\n  operationId: recompute_momentum_admin_recompute_momentum_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/recompute-moat\n\
  \  method: post\n  operationId: recompute_moat_admin_recompute_moat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/dependency-fields\n  method: post\n  operationId: upload_dependency_fields_admin_dependency_fields_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/visits\n  method: get\n  operationId: visits_report_admin_visits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/purge-status\n\
  \  method: get\n  operationId: purge_status_admin_purge_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/purge-all-tickers\n  method: post\n  operationId: purge_all_tickers_admin_purge_all_tickers_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/field-monitor\n  method: get\n  operationId: get_field_monitor_history_admin_field_monitor_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/field-monitor/current\n  method: get\n  operationId: get_field_monitor_current_admin_field_monitor_current_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/\n  method: get\n  operationId: dashboard_home_dashboard__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard\n  method: get\n  operationId: dashboard_home_dashboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/basic\n  method: get\n  operationId: basic_dashboard_dashboard_basic_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/api/stats\n  method: get\n  operationId: get_basic_stats_dashboard_api_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/api/stocks\n  method: get\n  operationId: get_stocks_list_dashboard_api_stocks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/api/cache\n  method: get\n  operationId: get_cache_info_dashboard_api_cache_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/api/status\n  method: get\n  operationId: get_simple_status_dashboard_api_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/api/start\n  method: post\n  operationId: start_service_dashboard_api_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/api/pause\n  method: post\n  operationId: pause_service_dashboard_api_pause_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/api/reset\n  method: post\n  operationId: reset_service_dashboard_api_reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dashboard/api/force-update\n\
  \  method: post\n  operationId: force_update_dashboard_api_force_update_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/api/frequencies\n  method: post\n  operationId: update_frequencies_dashboard_api_frequencies_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/api/batch-sizes\n  method: post\n  operationId: update_batch_sizes_dashboard_api_batch_sizes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/api/control/{action}\n  method: post\n  operationId: control_service_dashboard_api_control__action__post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dashboard/api/enhanced-status\n  method: get\n  operationId: get_enhanced_status_dashboard_api_enhanced_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/api/background-status\n  method: get\n  operationId: get_background_status_dashboard_api_background_status_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/api/background-mode\n  method: post\n  operationId: set_background_mode_dashboard_api_background_mode_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/api/background-frequencies\n  method: post\n  operationId: update_background_frequencies_dashboard_api_background_frequencies_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/api/trigger-initial-population\n\
  \  method: post\n  operationId: trigger_initial_population_dashboard_api_trigger_initial_population_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/api/api-usage\n  method: get\n  operationId: get_api_usage_status_dashboard_api_api_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/api/price-audit\n  method: get\n  operationId: get_price_audit_dashboard_api_price_audit_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/api/update-frequencies\n  method: post\n  operationId: update_frequencies_enhanced_dashboard_api_update_frequencies_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/api/force-edgar-update\n  method: post\n  operationId: force_edgar_update_dashboard_api_force_edgar_update_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/api/upstash-stats\n  method: get\n  operationId: get_upstash_stats_dashboard_api_upstash_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/api/screener-cache-stats\n  method:\
  \ get\n  operationId: get_screener_cache_stats_dashboard_api_screener_cache_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/api/detailed-processing-stats\n  method: get\n  operationId: get_detailed_processing_stats_dashboard_api_detailed_processing_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/api/reset-circuit-breakers\n  method: post\n  operationId: reset_api_circuit_breakers_dashboard_api_reset_circuit_breakers_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path:\
  \ /dashboard/api/cache/fail-fast-mode\n  method: post\n  operationId: set_cache_fail_fast_mode_dashboard_api_cache_fail_fast_mode_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data-viewer/stock/{symbol}/view\n  method: get\n  operationId: view_stock_metrics_data_viewer_stock__symbol__view_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-viewer/stock/{symbol}/data\n  method: get\n  operationId: get_stock_data_json_data_viewer_stock__symbol__data_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-viewer/\n  method: get\n\
  \  operationId: data_viewer_index_data_viewer__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener-test/screen\n  method: post\n  operationId: screen_stocks_test_screener_test_screen_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /screener-test/preset/{preset_id}\n  method: post\n  operationId: apply_preset_test_screener_test_preset__preset_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /screener-test/stock/{symbol}\n\
  \  method: get\n  operationId: get_stock_detail_test_screener_test_stock__symbol__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener-test/sectors\n  method: get\n  operationId: get_sectors_test_screener_test_sectors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener-test/industries\n  method: get\n  operationId: get_industries_test_screener_test_industries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener-test/health\n  method: get\n  operationId: screener_health_check_test_screener_test_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /screener-test/bulk-stocks\n  method: get\n  operationId: get_bulk_stocks_test_screener_test_bulk_stocks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener-test/presets\n  method: get\n  operationId: get_presets_test_screener_test_presets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/screen\n  method: post\n  operationId: screen_stocks_screener_api_screen_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /screener/api/stock/{symbol}\n  method: get\n  operationId: get_stock_detail_screener_api_stock__symbol__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/sectors\n  method: get\n  operationId: get_sectors_screener_api_sectors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/industries\n  method: get\n  operationId: get_industries_screener_api_industries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/countries\n  method: get\n  operationId: get_countries_screener_api_countries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/exchanges\n  method: get\n  operationId: get_exchanges_screener_api_exchanges_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/health\n  method: get\n  operationId: screener_health_check_screener_api_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/suggestions\n  method: get\n  operationId: get_screening_suggestions_screener_api_suggestions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/distribution/{metric}\n  method: get\n  operationId: get_metric_distribution_screener_api_distribution__metric__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/validate\n  method: post\n\
  \  operationId: validate_filters_screener_api_validate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/presets\n  method: get\n  operationId: list_filter_presets_screener_api_presets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/presets/{preset_name}\n  method: get\n  operationId: get_preset_filters_screener_api_presets__preset_name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/screen/preset/{preset_name}\n  method: post\n  operationId: screen_with_preset_screener_api_screen_preset__preset_name__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /screener/api/statistics\n  method: get\n  operationId: get_screening_statistics_screener_api_statistics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/metrics\n  method: get\n  operationId: get_supported_metrics_screener_api_metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/sitemap/generate\n  method: get\n  operationId: generate_stock_sitemap_screener_api_sitemap_generate_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/sitemap/stocks\n  method:\
  \ get\n  operationId: get_sitemap_stocks_screener_api_sitemap_stocks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/sitemap/stocks/{metric}\n  method: get\n  operationId: get_sitemap_stocks_for_metric_screener_api_sitemap_stocks__metric__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/ticker-redirects\n  method: get\n  operationId: get_ticker_redirects_screener_api_ticker_redirects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/api/market-map\n  method: get\n  operationId: get_market_map_screener_api_market_map_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /screener/api/browse\n  method: get\n  operationId: get_browse_directory_screener_api_browse_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/\n  method: get\n  operationId: screener_root_screener__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debug/metrics/{symbol}\n  method: get\n  operationId: view_stock_metrics_debug_metrics__symbol__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debug/metrics\n  method: get\n  operationId: metrics_index_debug_metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /og/{symbol}/{metric}.png\n  method: get\n  operationId: og_image_og__symbol___metric__png_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /newsletter/subscribe\n  method: post\n  operationId: subscribe_newsletter_subscribe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /newsletter/digest/preview\n  method: get\n  operationId: digest_preview_newsletter_digest_preview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /newsletter/digest/data\n  method: get\n  operationId: digest_data_newsletter_digest_data_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /newsletter/digest/send\n  method: post\n  operationId: digest_send_newsletter_digest_send_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/stock/{symbol}\n  method: get\n  operationId: v1_stock_v1_stock__symbol__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brina-gap/{symbol}\n  method: get\n  operationId: v1_brina_gap_v1_brina_gap__symbol__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/movers\n  method: get\n  operationId: v1_movers_v1_movers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-valuation\n  method: get\n  operationId: v1_market_valuation_v1_market_valuation_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/visit\n  method: post\n  operationId: visit_v1_visit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: mcp_get_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp_endpoint_mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: delete\n  operationId: mcp_delete_mcp_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/openai-apps-challenge\n  method: get\n  operationId: openai_apps_challenge__well_known_openai_apps_challenge_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /robots.txt\n  method: get\n  operationId: serve_robots_robots_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_check_endpoint_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (32 KB total) ---\n# Full source: https://artifacts.apis.io/zyberno-com/agentic-access/zyberno-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/zyberno-com/agentic-access/zyberno-com-agentic-access.yml
summary_line: 115 operations · 36 acting · 4 human-in-the-loop
tags:
- Finance
- Stock Tools
- Market Data
- Investment
- Free
---
