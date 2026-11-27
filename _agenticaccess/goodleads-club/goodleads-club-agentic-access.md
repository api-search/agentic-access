---
acting_count: 97
action_class_counts:
  acting: 97
  connected: 105
api_specs:
- filename: goodleads-club-account-api-openapi.yml
  format: yaml
  label: GoodLeads Account API
  slug: goodleads-club-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-account-api-openapi.yml
- filename: goodleads-club-admin-api-openapi.yml
  format: yaml
  label: GoodLeads Admin API
  slug: goodleads-club-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-admin-api-openapi.yml
- filename: goodleads-club-agents-api-openapi.yml
  format: yaml
  label: GoodLeads Agents API
  slug: goodleads-club-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-agents-api-openapi.yml
- filename: goodleads-club-classification-api-openapi.yml
  format: yaml
  label: GoodLeads Classification API
  slug: goodleads-club-classification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-classification-api-openapi.yml
- filename: goodleads-club-commerce-api-openapi.yml
  format: yaml
  label: GoodLeads Commerce API
  slug: goodleads-club-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-commerce-api-openapi.yml
- filename: goodleads-club-concepts-api-openapi.yml
  format: yaml
  label: GoodLeads Concepts API
  slug: goodleads-club-concepts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-concepts-api-openapi.yml
- filename: goodleads-club-config-api-openapi.yml
  format: yaml
  label: GoodLeads Config API
  slug: goodleads-club-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-config-api-openapi.yml
- filename: goodleads-club-crm-api-openapi.yml
  format: yaml
  label: GoodLeads CRM API
  slug: goodleads-club-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-crm-api-openapi.yml
- filename: goodleads-club-enrichment-api-openapi.yml
  format: yaml
  label: GoodLeads Enrichment API
  slug: goodleads-club-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-enrichment-api-openapi.yml
- filename: goodleads-club-events-api-openapi.yml
  format: yaml
  label: GoodLeads Events API
  slug: goodleads-club-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-events-api-openapi.yml
- filename: goodleads-club-gm-api-openapi.yml
  format: yaml
  label: GoodLeads Gm API
  slug: goodleads-club-gm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-gm-api-openapi.yml
- filename: goodleads-club-health-api-openapi.yml
  format: yaml
  label: GoodLeads Health API
  slug: goodleads-club-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-health-api-openapi.yml
- filename: goodleads-club-leads-api-openapi.yml
  format: yaml
  label: GoodLeads Leads API
  slug: goodleads-club-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-leads-api-openapi.yml
- filename: goodleads-club-lists-api-openapi.yml
  format: yaml
  label: GoodLeads Lists API
  slug: goodleads-club-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-lists-api-openapi.yml
- filename: goodleads-club-monitoring-api-openapi.yml
  format: yaml
  label: GoodLeads Monitoring API
  slug: goodleads-club-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-monitoring-api-openapi.yml
- filename: goodleads-club-pipeline-api-openapi.yml
  format: yaml
  label: GoodLeads Pipeline API
  slug: goodleads-club-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-pipeline-api-openapi.yml
- filename: goodleads-club-privacy-api-openapi.yml
  format: yaml
  label: GoodLeads Privacy API
  slug: goodleads-club-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-privacy-api-openapi.yml
- filename: goodleads-club-services-api-openapi.yml
  format: yaml
  label: GoodLeads Services API
  slug: goodleads-club-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-services-api-openapi.yml
- filename: goodleads-club-subscriptions-api-openapi.yml
  format: yaml
  label: GoodLeads Subscriptions API
  slug: goodleads-club-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-subscriptions-api-openapi.yml
- filename: goodleads-club-telemetry-api-openapi.yml
  format: yaml
  label: GoodLeads Telemetry API
  slug: goodleads-club-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodleads-club/openapi/goodleads-club-telemetry-api-openapi.yml
consequence_counts:
  physical: 14
  read: 105
  safety-critical: 8
  write: 75
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 8
kind: agentic-access
layout: agentic-access
method: generated
name: GoodLeads Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/admin/api-keys/{key_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/commerce/offers/{code}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/commerce/orders/{order_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/commerce/orders/{order_id}/unrevoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/pipeline/dispatcher/notes
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/pipeline/dispatcher/rules/{rule}/resume
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/pipeline/internal/ecs-task-stopped
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/subscriptions/{subscription_id}/dispatch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/account/deliveries/{subscription_id}/send-now
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/list-quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/orders/by-session/{session_id}/add-other-way
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/orders/{order_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/orders/{order_id}/email-link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/orders/{order_id}/reorder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/orders/{order_id}/resend-data
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/commerce/orders/{order_id}/settle-check
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/gm/experiment/variant/{variant_id}/ship
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/gm/experiment/verify-recent
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/gm/verify-deployments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/subscriptions/from-order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/subscriptions/{subscription_id}/checkout
operation_count: 202
overview: 'GoodLeads exposes 202 API operations that an AI agent could call, of which 97 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 105 read, 75 write, 14 physical, and 8 safety-critical.


  8 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GoodLeads
provider_slug: goodleads-club
slug: goodleads-club-agentic-access
source_filename: goodleads-club-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/goodleads-club-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 202\n  by_action_class:\n    connected: 105\n    acting: 97\n  by_consequence:\n    read: 105\n    write: 75\n    safety-critical: 8\n    physical: 14\n  human_in_the_loop_required: 8\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ready\n  method: get\n  operationId: ready_ready_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/pipeline/stages\n  method: get\n  operationId: list_stages_api_v1_pipeline_stages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pipeline/upload-bulk-file\n  method: post\n  operationId: upload_bulk_file_api_v1_pipeline_upload_bulk_file_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pipeline/trigger\n  method: post\n  operationId: trigger_pipeline_api_v1_pipeline_trigger_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/pipeline/trigger-multi/preview\n  method: post\n  operationId: preview_pipeline_multi_api_v1_pipeline_trigger_multi_preview_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pipeline/trigger-multi\n  method: post\n  operationId: trigger_pipeline_multi_api_v1_pipeline_trigger_multi_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pipeline/dispatcher/shadow\n  method: get\n  operationId: dispatcher_shadow_api_v1_pipeline_dispatcher_shadow_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pipeline/dispatcher/board\n  method: get\n  operationId: dispatcher_board_api_v1_pipeline_dispatcher_board_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pipeline/dispatcher/notes\n  method: post\n  operationId: dispatcher_note_api_v1_pipeline_dispatcher_notes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/pipeline/dispatcher/rules/{rule}/resume\n  method: post\n  operationId: dispatcher_resume_api_v1_pipeline_dispatcher_rules__rule__resume_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/pipeline/jobs\n  method: get\n  operationId: list_jobs_api_v1_pipeline_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pipeline/vendor-usage\n  method: get\n  operationId: vendor_usage_api_v1_pipeline_vendor_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pipeline/jobs/{job_id}\n  method: get\n  operationId: get_job_api_v1_pipeline_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pipeline/jobs/{job_id}/results\n  method: get\n  operationId: get_job_results_api_v1_pipeline_jobs__job_id__results_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pipeline/recompute-signals\n  method: post\n  operationId: recompute_signals_api_v1_pipeline_recompute_signals_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pipeline/jobs/{job_id}/cancel\n  method: post\n  operationId: cancel_job_api_v1_pipeline_jobs__job_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pipeline/internal/ecs-task-stopped\n  method: post\n  operationId: ecs_task_stopped_api_v1_pipeline_internal_ecs_task_stopped_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/leads\n  method: get\n  operationId: browse_leads_api_v1_leads_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leads/geo\n  method: get\n  operationId: geo_leads_api_v1_leads_geo_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leads/geo-shortcuts\n  method: get\n  operationId: geo_shortcuts_api_v1_leads_geo_shortcuts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leads/name-distribution\n  method: get\n  operationId: name_distribution_api_v1_leads_name_distribution_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leads/top-combinations\n  method: get\n  operationId: top_combinations_api_v1_leads_top_combinations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leads/states\n  method: get\n  operationId: list_states_api_v1_leads_states_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leads/summary\n  method: get\n  operationId: leads_summary_api_v1_leads_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leads/summary\n  method: post\n  operationId: inline_summary_api_v1_leads_summary_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/leads/coverage\n  method: get\n  operationId: leads_coverage_api_v1_leads_coverage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/leads/data_quality\n  method: get\n  operationId: leads_data_quality_api_v1_leads_data_quality_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leads/field_fill\n  method: get\n  operationId: leads_field_fill_api_v1_leads_field_fill_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leads/fill_rates\n  method: get\n  operationId: leads_fill_rates_api_v1_leads_fill_rates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leads/by-ref/{lead_ref}\n  method: get\n  operationId: lead_detail_by_ref_api_v1_leads_by_ref__lead_ref__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leads/{entity_id}\n  method: get\n  operationId: lead_detail_api_v1_leads__entity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leads/export\n  method: post\n  operationId: export_leads_api_v1_leads_export_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/schema/attributes\n  method: get\n  operationId: list_attributes_api_v1_schema_attributes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/schema/geo-words\n  method:\
  \ get\n  operationId: geo_words_api_v1_schema_geo_words_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/schema/concepts\n  method: get\n  operationId: explain_concept_api_v1_schema_concepts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/schema/recipes\n  method: get\n  operationId: list_outcome_recipes_api_v1_schema_recipes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sic-naics/coverage\n  method: get\n  operationId: sic_naics_coverage_api_v1_sic_naics_coverage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/taxonomy\n\
  \  method: get\n  operationId: get_taxonomy_api_v1_taxonomy_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sic-naics/labels\n  method: get\n  operationId: get_sic_naics_labels_api_v1_sic_naics_labels_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lists\n  method: post\n  operationId: create_list_api_v1_lists_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lists/starters\n  method: get\n  operationId: list_starters_api_v1_lists_starters_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lists/shelf\n  method: get\n  operationId: list_shelf_api_v1_lists_shelf_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lists/{list_id}\n  method: get\n  operationId: get_list_api_v1_lists__list_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lists/{list_id}\n  method: patch\n  operationId: patch_list_api_v1_lists__list_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lists/{list_id}/summary\n  method:\
  \ get\n  operationId: list_summary_endpoint_api_v1_lists__list_id__summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crosswalk\n  method: get\n  operationId: crosswalk_api_v1_crosswalk_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/counts\n  method: get\n  operationId: counts_by_url_api_v1_counts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lists/interpret\n  method: post\n  operationId: interpret_list_api_v1_lists_interpret_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/crm/publish\n  method: post\n  operationId: publish_leads_api_v1_crm_publish_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/crm/status/{job_id}\n  method: get\n  operationId: publish_status_api_v1_crm_status__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crm/field-map\n  method: get\n  operationId: field_map_api_v1_crm_field_map_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crm/connections\n  method: get\n\
  \  operationId: list_connections_api_v1_crm_connections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crm/connections\n  method: post\n  operationId: create_connection_api_v1_crm_connections_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/crm/connections/{connection_id}/repair-presentation\n  method: post\n  operationId: repair_presentation_route_api_v1_crm_connections__connection_id__repair_presentation_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/crm/connections/{connection_id}/seed-test\n  method: post\n  operationId: seed_test_connection_api_v1_crm_connections__connection_id__seed_test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/crm/connections/{connection_id}/field-set\n  method: post\n  operationId: set_zoho_field_set_api_v1_crm_connections__connection_id__field_set_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/crm/connections/{connection_id}/refresh-delivered\n\
  \  method: post\n  operationId: refresh_zoho_delivered_api_v1_crm_connections__connection_id__refresh_delivered_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/crm/connections/{connection_id}/remove-duplicate-leads\n  method: post\n  operationId: remove_zoho_duplicate_leads_api_v1_crm_connections__connection_id__remove_duplicate_leads_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/crm/connections/{connection_id}/delivered-records\n  method: get\n  operationId: inspect_delivered_records_route_api_v1_crm_connections__connection_id__delivered_records_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crm/connections/{connection_id}/delivery-summary\n  method: get\n  operationId: delivery_summary_route_api_v1_crm_connections__connection_id__delivery_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crm/connections/{connection_id}/remove-delivered\n  method: post\n  operationId: remove_delivered_route_api_v1_crm_connections__connection_id__remove_delivered_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/crm/connect/{provider}\n  method: post\n  operationId:\
  \ start_self_serve_connect_api_v1_crm_connect__provider__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/crm/connect/status/{connection_id}\n  method: get\n  operationId: self_serve_connect_status_api_v1_crm_connect_status__connection_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crm/connect/status/{connection_id}/owners\n  method: get\n  operationId: self_serve_owner_choices_api_v1_crm_connect_status__connection_id__owners_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crm/connect/status/{connection_id}/owner\n\
  \  method: post\n  operationId: self_serve_set_owner_api_v1_crm_connect_status__connection_id__owner_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/crm/oauth/callback\n  method: get\n  operationId: oauth_callback_api_v1_crm_oauth_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/subscriptions\n  method: get\n  operationId: list_subscriptions_api_v1_subscriptions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/subscriptions\n  method: post\n  operationId: create_subscription_api_v1_subscriptions_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/subscriptions/{subscription_id}\n  method: get\n  operationId: get_subscription_api_v1_subscriptions__subscription_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/subscriptions/{subscription_id}\n  method: patch\n  operationId: update_subscription_api_v1_subscriptions__subscription_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/subscriptions/{subscription_id}/dispatch\n\
  \  method: post\n  operationId: switch_dispatch_api_v1_subscriptions__subscription_id__dispatch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/subscriptions/{subscription_id}/resume\n  method: post\n  operationId: resume_paused_delivery_api_v1_subscriptions__subscription_id__resume_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/subscriptions/{subscription_id}/fire\n  method: post\n  operationId: fire_subscription_api_v1_subscriptions__subscription_id__fire_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/subscriptions/receipts/import\n  method: post\n  operationId: import_receipts_api_v1_subscriptions_receipts_import_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/subscriptions/{subscription_id}/checkout\n  method: post\n  operationId: create_subscription_checkout_api_v1_subscriptions__subscription_id__checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/subscriptions/from-order\n  method: post\n  operationId: subscription_from_order_api_v1_subscriptions_from_order_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/subscriptions/from-list\n  method: post\n  operationId: subscription_from_list_api_v1_subscriptions_from_list_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/subscriptions/manage/{token}\n  method: get\n  operationId: manage_get_api_v1_subscriptions_manage__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/subscriptions/manage/{token}\n  method: patch\n  operationId: manage_update_api_v1_subscriptions_manage__token__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/subscriptions/manage/{token}/renew\n  method: get\n  operationId: manage_renew_api_v1_subscriptions_manage__token__renew_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/v1/subscriptions/manage/{token}/cancel\n  method: post\n  operationId: manage_cancel_api_v1_subscriptions_manage__token__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/subscriptions/manage/{token}/receipt\n  method: get\n  operationId: manage_receipt_api_v1_subscriptions_manage__token__receipt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/subscriptions/manage/{token}/results\n  method: post\n  operationId: manage_upload_results_api_v1_subscriptions_manage__token__results_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/subscriptions/manage/{token}/results\n  method: get\n  operationId: manage_results_api_v1_subscriptions_manage__token__results_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/me\n  method: get\n  operationId: me_api_v1_account_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/deliveries\n  method: get\n  operationId: deliveries_api_v1_account_deliveries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/deliveries/{subscription_id}\n\
  \  method: patch\n  operationId: update_delivery_api_v1_account_deliveries__subscription_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/deliveries/{subscription_id}/send-now\n  method: post\n  operationId: send_now_api_v1_account_deliveries__subscription_id__send_now_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/enrichment/preview\n  method: post\n  operationId: enrichment_preview_api_v1_enrichment_preview_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/enrichment/build\n  method: post\n  operationId: build_enrichment_batch_removed_api_v1_enrichment_build_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/monitoring/alerts\n  method: get\n  operationId: monitoring_alerts_api_v1_monitoring_alerts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monitoring/alerts/config\n  method: get\n  operationId: list_alert_configs_api_v1_monitoring_alerts_config_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monitoring/alerts/config\n  method: post\n  operationId: upsert_alert_config_api_v1_monitoring_alerts_config_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/monitoring/schedules\n  method: get\n  operationId: get_schedule_board_api_v1_monitoring_schedules_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/stream\n  method: get\n  operationId: event_stream_api_v1_events_stream_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/status\n  method: get\n  operationId: event_status_api_v1_events_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents\n  method: get\n  operationId: list_agent_tiles_api_v1_agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agent_id}/narrative\n  method: get\n  operationId: get_tile_narrative_api_v1_agents__agent_id__narrative_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agent_id}/chat\n  method: post\n  operationId: agent_chat_api_v1_agents__agent_id__chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/{agent_id}/config\n  method: put\n  operationId: update_tile_config_api_v1_agents__agent_id__config_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (64 KB total) ---\n# Full source: https://artifacts.apis.io/goodleads-club/agentic-access/goodleads-club-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/goodleads-club/agentic-access/goodleads-club-agentic-access.yml
summary_line: 202 operations · 97 acting · 8 human-in-the-loop
tags:
- Company
- B2B
- Lead-Data
- Sales Enablement
---
