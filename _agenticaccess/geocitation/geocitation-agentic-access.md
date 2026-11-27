---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 34
api_specs:
- filename: geocitation-audits-api-openapi.yml
  format: yaml
  label: GEOCitation Audits API
  slug: geocitation-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-audits-api-openapi.yml
- filename: geocitation-gdpr-api-openapi.yml
  format: yaml
  label: GEOCitation Gdpr API
  slug: geocitation-gdpr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-gdpr-api-openapi.yml
- filename: geocitation-health-api-openapi.yml
  format: yaml
  label: GEOCitation Health API
  slug: geocitation-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-health-api-openapi.yml
- filename: geocitation-meta-api-openapi.yml
  format: yaml
  label: GEOCitation Meta API
  slug: geocitation-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-meta-api-openapi.yml
- filename: geocitation-opt-out-api-openapi.yml
  format: yaml
  label: GEOCitation Opt Out API
  slug: geocitation-opt-out-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-opt-out-api-openapi.yml
- filename: geocitation-usage-api-openapi.yml
  format: yaml
  label: GEOCitation Usage API
  slug: geocitation-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-usage-api-openapi.yml
- filename: geocitation-agent-tasks-api-openapi.yml
  format: yaml
  label: GEOCitation Agent Tasks API
  slug: geocitation-agent-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-agent-tasks-api-openapi.yml
- filename: geocitation-agents-api-openapi.yml
  format: yaml
  label: GEOCitation Agents API
  slug: geocitation-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-agents-api-openapi.yml
- filename: geocitation-campaigns-api-openapi.yml
  format: yaml
  label: GEOCitation Campaigns API
  slug: geocitation-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-campaigns-api-openapi.yml
- filename: geocitation-crawler-traffic-api-openapi.yml
  format: yaml
  label: GEOCitation Crawler Traffic API
  slug: geocitation-crawler-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-crawler-traffic-api-openapi.yml
- filename: geocitation-google-auth-api-openapi.yml
  format: yaml
  label: GEOCitation Google Auth API
  slug: geocitation-google-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-google-auth-api-openapi.yml
- filename: geocitation-report-pptx-api-openapi.yml
  format: yaml
  label: GEOCitation Report Pptx API
  slug: geocitation-report-pptx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-report-pptx-api-openapi.yml
- filename: geocitation-user-agents-api-openapi.yml
  format: yaml
  label: GEOCitation User Agents API
  slug: geocitation-user-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-user-agents-api-openapi.yml
consequence_counts:
  read: 34
  safety-critical: 1
  write: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: GEOCitation Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/user-agents/{agent_type}
operation_count: 58
overview: 'GEOCitation exposes 58 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 read, 23 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GEOCitation
provider_slug: geocitation
slug: geocitation-agentic-access
source_filename: geocitation-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/geocitation-agent-tasks-api-openapi.yml, openapi/geocitation-agents-api-openapi.yml,\n  openapi/geocitation-audits-api-openapi.yml, openapi/geocitation-campaigns-api-openapi.yml,\n  openapi/geocitation-crawler-traffic-api-openapi.yml, openapi/geocitation-gdpr-api-openapi.yml,\n  openapi/geocitation-google-auth-api-openapi.yml, openapi/geocitation-health-api-openapi.yml,\n  openapi/geocitation-meta-api-openapi.yml, openapi/geocitation-opt-out-api-openapi.yml, openapi/geocitation-report-pptx-api-openapi.yml,\n  openapi/geocitation-usage-api-openapi.yml, openapi/geocitation-user-agents-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 58\n  by_action_class:\n    connected:\
  \ 34\n    acting: 24\n  by_consequence:\n    read: 34\n    write: 23\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/agent-tasks\n  method: get\n  operationId: list_agent_tasks_v1_agent_tasks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/output-aggregator/run\n  method: post\n  operationId: run_output_aggregator_v1_agents_output_aggregator_run_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/fan-query/run-group\n  method: post\n  operationId: run_fan_query_group_v1_agents_fan_query_run_group_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/fan-query/runs\n  method: get\n  operationId: list_fan_query_drafts_v1_agents_fan_query_runs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/fan-query/{audit_id}/queries\n  method: patch\n  operationId: patch_fan_query_queries_v1_agents_fan_query__audit_id__queries_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/fan-query/import\n  method: post\n  operationId: import_fan_query_v1_agents_fan_query_import_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{graph_name}/run\n  method: post\n  operationId: run_agent_graph_v1_agents__graph_name__run_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{graph_name}/run-batch\n  method: post\n  operationId: run_agent_graph_batch_v1_agents__graph_name__run_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{graph_name}/schedule\n  method: post\n  operationId: create_agent_schedule_v1_agents__graph_name__schedule_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{graph_name}/schedule\n  method: get\n  operationId: list_agent_schedules_v1_agents__graph_name__schedule_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{graph_name}/schedule/{job_id}\n  method: delete\n  operationId: delete_agent_schedule_v1_agents__graph_name__schedule__job_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audits\n  method: post\n  operationId: create_audit_v1_audits_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audits\n  method: get\n  operationId: list_audits_v1_audits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audits/{audit_id}/stream\n  method: get\n  operationId: stream_audit_v1_audits__audit_id__stream_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/audits/{audit_id}/status\n  method: get\n  operationId: get_audit_status_v1_audits__audit_id__status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audits/{audit_id}/events\n  method: get\n  operationId: list_audit_events_v1_audits__audit_id__events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audits/{audit_id}/outputs\n  method: get\n  operationId: get_audit_outputs_v1_audits__audit_id__outputs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audits/{audit_id}/retry-doc/{doc_slot}\n  method: post\n  operationId: retry_doc_node_v1_audits__audit_id__retry_doc__doc_slot__post\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audits/{audit_id}\n  method: get\n  operationId: get_audit_v1_audits__audit_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audits/{audit_id}/documents/{doc_type}\n  method: get\n  operationId: get_document_v1_audits__audit_id__documents__doc_type__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audits/{audit_id}/manifest\n  method: get\n  operationId: get_manifest_v1_audits__audit_id__manifest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/campaigns\n  method: post\n  operationId: create_campaign_v1_campaigns_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns\n  method: get\n  operationId: list_campaigns_v1_campaigns_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{campaign_id}\n  method: get\n  operationId: get_campaign_v1_campaigns__campaign_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{campaign_id}\n  method: patch\n  operationId: patch_campaign_v1_campaigns__campaign_id__patch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{campaign_id}\n  method: delete\n  operationId: delete_campaign_v1_campaigns__campaign_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{campaign_id}/run-tracking-tick\n  method: post\n  operationId: run_tracking_tick_v1_campaigns__campaign_id__run_tracking_tick_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{campaign_id}/queries\n  method: get\n  operationId: get_campaign_queries_v1_campaigns__campaign_id__queries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{campaign_id}/queries/{fan_query_id}/history\n  method: get\n  operationId: get_campaign_query_history_v1_campaigns__campaign_id__queries__fan_query_id__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{campaign_id}/results\n  method: get\n  operationId: get_campaign_results_v1_campaigns__campaign_id__results_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/campaigns/{campaign_id}/runs\n  method: get\n  operationId: get_campaign_runs_v1_campaigns__campaign_id__runs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{campaign_id}/share-of-voice\n  method: get\n  operationId: get_share_of_voice_v1_campaigns__campaign_id__share_of_voice_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crawler-traffic/connect\n  method: post\n  operationId: connect_v1_crawler_traffic_connect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/crawler-traffic/run\n  method:\
  \ post\n  operationId: run_v1_crawler_traffic_run_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/crawler-traffic/{audit_id}/status\n  method: get\n  operationId: read_status_v1_crawler_traffic__audit_id__status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/opt-out\n  method: post\n  operationId: create_opt_out_v1_opt_out_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/opt-out\n  method:\
  \ get\n  operationId: list_opt_outs_v1_opt_out_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/google-auth/connect\n  method: get\n  operationId: connect_v1_google_auth_connect_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/google-auth/status\n  method: get\n  operationId: read_status_v1_google_auth_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/google-auth/disconnect\n  method: post\n  operationId: disconnect_v1_google_auth_disconnect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/google-auth/callback\n  method: get\n  operationId: callback_v1_google_auth_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/detailed\n  method: get\n  operationId: health_detailed_health_detailed_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meta/kpi-catalog\n  method: get\n  operationId: get_kpi_catalog_v1_meta_kpi_catalog_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/meta/icp-priority/{icp_key}\n  method: get\n  operationId: get_icp_priority_v1_meta_icp_priority__icp_key__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meta/branding\n  method: get\n  operationId: get_branding_v1_meta_branding_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/opt-out\n  method: post\n  operationId: create_opt_out_v1_opt_out_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/opt-out\n  method: get\n  operationId: list_opt_outs_v1_opt_out_get\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/report-templates\n  method: get\n  operationId: list_templates_v1_report_templates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/report-templates\n  method: post\n  operationId: upload_template_v1_report_templates_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/report-templates/{template_id}\n  method: delete\n  operationId: delete_template_v1_report_templates__template_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{campaign_id}/reports\n  method: post\n  operationId: generate_report_v1_campaigns__campaign_id__reports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{campaign_id}/reports\n  method: get\n  operationId: list_reports_v1_campaigns__campaign_id__reports_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{campaign_id}/reports/{report_id}/download\n  method: get\n  operationId: download_report_v1_campaigns__campaign_id__reports__report_id__download_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: read_usage_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user-agents\n  method: get\n  operationId: list_user_agents_v1_user_agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user-agents/{agent_type}\n  method: put\n  operationId: enable_user_agent_v1_user_agents__agent_type__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/user-agents/{agent_type}\n  method: delete\n  operationId: disable_user_agent_v1_user_agents__agent_type__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/geocitation/agentic-access/geocitation-agentic-access.yml
summary_line: 58 operations · 24 acting · 1 human-in-the-loop
tags:
- SEO
- Geo
- Answer Engine Optimization
- AI Search Visibility
- Content Intelligence
- Competitive Intelligence
- Marketing
- MarTech
- White Label
- Agency Tooling
- Web Data & Analytics
---
