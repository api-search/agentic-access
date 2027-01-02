---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 55
api_specs:
- filename: invariant-ai-com-air-permits-api-openapi.yml
  format: yaml
  label: Isotach AI Air Permits API
  slug: invariant-ai-com-air-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-air-permits-api-openapi.yml
- filename: invariant-ai-com-cre-api-openapi.yml
  format: yaml
  label: Isotach AI Commercial Real Estate API
  slug: invariant-ai-com-cre-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-cre-api-openapi.yml
- filename: invariant-ai-com-data-centers-api-openapi.yml
  format: yaml
  label: Isotach AI Data Centers API
  slug: invariant-ai-com-data-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-data-centers-api-openapi.yml
- filename: invariant-ai-com-geocode-api-openapi.yml
  format: yaml
  label: Isotach AI Geocode API
  slug: invariant-ai-com-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-geocode-api-openapi.yml
- filename: invariant-ai-com-health-api-openapi.yml
  format: yaml
  label: Isotach AI Health API
  slug: invariant-ai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-health-api-openapi.yml
- filename: invariant-ai-com-imagery-api-openapi.yml
  format: yaml
  label: Isotach AI Imagery API
  slug: invariant-ai-com-imagery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-imagery-api-openapi.yml
- filename: invariant-ai-com-keys-api-openapi.yml
  format: yaml
  label: Isotach AI Keys API
  slug: invariant-ai-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-keys-api-openapi.yml
- filename: invariant-ai-com-lookup-api-openapi.yml
  format: yaml
  label: Isotach AI Lookup API
  slug: invariant-ai-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-lookup-api-openapi.yml
- filename: invariant-ai-com-marine-api-openapi.yml
  format: yaml
  label: Isotach AI Marine API
  slug: invariant-ai-com-marine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-marine-api-openapi.yml
- filename: invariant-ai-com-mcp-api-openapi.yml
  format: yaml
  label: Isotach AI MCP API
  slug: invariant-ai-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-mcp-api-openapi.yml
- filename: invariant-ai-com-parcels-api-openapi.yml
  format: yaml
  label: Isotach AI Parcels API
  slug: invariant-ai-com-parcels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-parcels-api-openapi.yml
- filename: invariant-ai-com-permits-api-openapi.yml
  format: yaml
  label: Isotach AI Permits API
  slug: invariant-ai-com-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-permits-api-openapi.yml
- filename: invariant-ai-com-reach-api-openapi.yml
  format: yaml
  label: Isotach AI Reach API
  slug: invariant-ai-com-reach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-reach-api-openapi.yml
- filename: invariant-ai-com-requests-api-openapi.yml
  format: yaml
  label: Isotach AI Requests API
  slug: invariant-ai-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-requests-api-openapi.yml
consequence_counts:
  read: 55
  safety-critical: 1
  write: 30
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Isotach AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/keys/me
operation_count: 86
overview: 'Isotach AI exposes 86 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 55 read, 30 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Isotach AI
provider_slug: invariant-ai-com
slug: invariant-ai-com-agentic-access
source_filename: invariant-ai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/invariant-ai-com-air-permits-api-openapi.yml, openapi/invariant-ai-com-cre-api-openapi.yml,\n  openapi/invariant-ai-com-data-centers-api-openapi.yml, openapi/invariant-ai-com-geocode-api-openapi.yml,\n  openapi/invariant-ai-com-health-api-openapi.yml, openapi/invariant-ai-com-imagery-api-openapi.yml,\n  openapi/invariant-ai-com-keys-api-openapi.yml, openapi/invariant-ai-com-lookup-api-openapi.yml,\n  openapi/invariant-ai-com-marine-api-openapi.yml, openapi/invariant-ai-com-mcp-api-openapi.yml,\n  openapi/invariant-ai-com-parcels-api-openapi.yml, openapi/invariant-ai-com-permits-api-openapi.yml,\n  openapi/invariant-ai-com-reach-api-openapi.yml, openapi/invariant-ai-com-requests-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\n\
  summary:\n  operations: 86\n  by_action_class:\n    connected: 55\n    acting: 31\n  by_consequence:\n    read: 55\n    write: 30\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/air-permits/search\n  method: post\n  operationId: search_facilities_v1_air_permits_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/air-permits/facilities/{facility_key}\n  method: get\n  operationId: facility_detail_v1_air_permits_facilities__facility_key__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/air-permits/actions\n  method: post\n  operationId: search_permit_actions_v1_air_permits_actions_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/air-permits/stats\n  method: post\n  operationId: air_stats_v1_air_permits_stats_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/air-permits/agencies\n  method: get\n  operationId: list_agencies_v1_air_permits_agencies_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cre/catalog\n  method: get\n  operationId: catalog_v1_cre_catalog_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cre/financing\n  method: get\n  operationId: financing_v1_cre_financing_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cre/lenders\n  method: get\n  operationId: lenders_v1_cre_lenders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cre/markets\n  method: get\n  operationId: markets_v1_cre_markets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cre/permits/timelines\n  method: get\n  operationId: permit_timelines_v1_cre_permits_timelines_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cre/activity\n  method: get\n  operationId: activity_v1_cre_activity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/cre/contractors\n  method: get\n  operationId: contractors_v1_cre_contractors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cre/submarkets\n  method: get\n  operationId: submarkets_v1_cre_submarkets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cre/listings\n  method: get\n  operationId: listings_v1_cre_listings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cre/lease-comps\n  method: get\n  operationId: lease_comps_v1_cre_lease_comps_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cre/transit\n\
  \  method: get\n  operationId: transit_v1_cre_transit_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cre/gse-multifamily\n  method: get\n  operationId: gse_multifamily_v1_cre_gse_multifamily_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cre/reit-portfolios\n  method: get\n  operationId: reit_portfolios_v1_cre_reit_portfolios_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cre/ucc-liens\n  method: get\n  operationId: ucc_liens_v1_cre_ucc_liens_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cre/owners/unmask\n  method: get\n  operationId:\
  \ owners_unmask_v1_cre_owners_unmask_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cre/valuation\n  method: get\n  operationId: cre_valuation_v1_cre_valuation_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data-centers/search\n  method: post\n  operationId: search_v1_data_centers_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data-centers/stats\n  method: post\n  operationId: stats_v1_data_centers_stats_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geocode\n  method: get\n  operationId: geocode_v1_geocode_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: readyz_readyz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/imagery/collections\n  method: get\n  operationId: list_collections_v1_imagery_collections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/imagery/search\n  method: post\n  operationId: search_imagery_v1_imagery_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/imagery/fetch\n  method: post\n  operationId: fetch_imagery_at_date_v1_imagery_fetch_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/imagery/timeline\n  method: post\n  operationId: imagery_timeline_v1_imagery_timeline_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/imagery/coverage\n  method: post\n  operationId: imagery_coverage_v1_imagery_coverage_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/imagery/scenes/{scene_id}\n  method: get\n  operationId: get_scene_v1_imagery_scenes__scene_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/imagery/scenes/{scene_id}/crop\n  method: get\n  operationId: crop_scene_v1_imagery_scenes__scene_id__crop_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/imagery/comparisons\n  method: post\n  operationId: create_comparison_v1_imagery_comparisons_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/imagery/comparisons/{comparison_id}\n\
  \  method: get\n  operationId: get_comparison_v1_imagery_comparisons__comparison_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/imagery/comparisons/{comparison_id}/composite\n  method: get\n  operationId: get_comparison_composite_v1_imagery_comparisons__comparison_id__composite_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/imagery/diff\n  method: post\n  operationId: diff_imagery_v1_imagery_diff_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/imagery/comparisons/{comparison_id}/diff.png\n  method: get\n  operationId:\
  \ get_comparison_diff_png_v1_imagery_comparisons__comparison_id__diff_png_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/imagery/understand\n  method: post\n  operationId: understand_imagery_site_v1_imagery_understand_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/imagery/understand/{understand_id}/annotated.png\n  method: get\n  operationId: get_understand_annotated_png_v1_imagery_understand__understand_id__annotated_png_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/imagery/portfolio/triage\n  method: post\n  operationId:\
  \ triage_imagery_portfolio_v1_imagery_portfolio_triage_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/imagery/analyze\n  method: post\n  operationId: analyze_imagery_temporal_v1_imagery_analyze_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/imagery/analyze/{analyze_id}/timeline.png\n  method: get\n  operationId: get_analyze_timeline_png_v1_imagery_analyze__analyze_id__timeline_png_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/imagery/embeddings/trajectory\n  method: post\n  operationId: embedding_trajectory_v1_imagery_embeddings_trajectory_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/imagery/parcels/screen\n  method: post\n  operationId: screen_changed_parcels_v1_imagery_parcels_screen_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/imagery/watches\n  method: get\n  operationId: list_watches_v1_imagery_watches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/imagery/watches\n  method: post\n  operationId: create_watch_v1_imagery_watches_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/verify-email\n  method: post\n  operationId: verify_email_v1_keys_verify_email_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/signup-config\n  method: get\n  operationId: signup_config_v1_keys_signup_config_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: create_key_v1_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/me\n  method: get\n  operationId: key_me_v1_keys_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/me\n  method: delete\n  operationId: revoke_me_v1_keys_me_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /v1/agent-signup\n  method: post\n  operationId: agent_signup_v1_agent_signup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-signup/token\n  method: post\n  operationId: agent_token_v1_agent_signup_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lookup\n  method: get\n  operationId: lookup_get_v1_lookup_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/lookup\n  method: post\n  operationId: lookup_post_v1_lookup_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/layers\n  method: get\n  operationId: layers_v1_layers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/marine/meta/fields\n  method: get\n  operationId: meta_fields_v1_marine_meta_fields_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/marine/point\n  method: post\n  operationId: point_v1_marine_point_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /v1/marine/vessel/{vessel_id}\n  method: get\n  operationId: screen_vessel_v1_marine_vessel__vessel_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/marine/route\n  method: post\n  operationId: route_v1_marine_route_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/marine/portfolio\n  method: post\n  operationId: portfolio_v1_marine_portfolio_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp_mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/parcels\n  method: get\n  operationId: parcels_get_v1_parcels_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parcels\n  method: post\n  operationId: parcels_post_v1_parcels_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/parcels/comps\n\
  \  method: post\n  operationId: parcel_comps_v1_parcels_comps_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/parcels/history\n  method: post\n  operationId: parcel_history_post_v1_parcels_history_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/parcels/diff\n  method: post\n  operationId: parcel_diff_post_v1_parcels_diff_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/parcels/fields\n  method: get\n  operationId: parcel_fields_v1_parcels_fields_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parcels/{parcel_id}/history\n  method: get\n  operationId: parcel_history_by_id_v1_parcels__parcel_id__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parcels/{parcel_id}\n  method: get\n  operationId: parcel_by_id_v1_parcels__parcel_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/permits/vocabulary\n  method: get\n  operationId: vocabulary_v1_permits_vocabulary_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/permits/coverage\n  method: get\n  operationId: coverage_v1_permits_coverage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/permits/changes\n  method: get\n  operationId: changes_v1_permits_changes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/permits/authorities\n  method: get\n  operationId: authorities_v1_permits_authorities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/permits/search\n  method: post\n  operationId: search_v1_permits_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/permits/stats\n  method: post\n  operationId: stats_v1_permits_stats_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/permits/parcels\n  method: post\n  operationId: parcels_v1_permits_parcels_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/permits\n  method: get\n  operationId: many_v1_permits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/permits/{permit_id}\n  method: get\n  operationId: get_permit_v1_permits__permit_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reach/matrix\n  method: post\n  operationId: matrix_v1_reach_matrix_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reach/nearest\n  method: post\n  operationId: nearest_v1_reach_nearest_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reach/screen\n\
  \  method: post\n  operationId: screen_v1_reach_screen_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reach/labor-shed\n  method: post\n  operationId: labor_shed_v1_reach_labor_shed_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/requests\n  method: post\n  operationId: ask_v1_requests_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/requests/{request_id}\n  method: get\n  operationId: status_v1_requests__request_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/invariant-ai-com/agentic-access/invariant-ai-com-agentic-access.yml
summary_line: 86 operations · 31 acting · 1 human-in-the-loop
tags:
- Company
- Data
- Geospatial
- Infrastructure
- Real Estate
- Energy
- MCP
---
