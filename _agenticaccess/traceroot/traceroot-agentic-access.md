---
acting_count: 33
action_class_counts:
  acting: 33
  connected: 38
api_specs:
- filename: traceroot-account-api-openapi.yml
  format: yaml
  label: TraceRoot Account API
  slug: traceroot-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-account-api-openapi.yml
- filename: traceroot-alerts-api-openapi.yml
  format: yaml
  label: TraceRoot Alerts API
  slug: traceroot-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-alerts-api-openapi.yml
- filename: traceroot-dashboards-api-openapi.yml
  format: yaml
  label: TraceRoot Dashboards API
  slug: traceroot-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-dashboards-api-openapi.yml
- filename: traceroot-detectors-api-openapi.yml
  format: yaml
  label: TraceRoot Detectors API
  slug: traceroot-detectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-detectors-api-openapi.yml
- filename: traceroot-labels-api-openapi.yml
  format: yaml
  label: TraceRoot Labels API
  slug: traceroot-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-labels-api-openapi.yml
- filename: traceroot-loops-api-openapi.yml
  format: yaml
  label: TraceRoot Loops API
  slug: traceroot-loops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-loops-api-openapi.yml
- filename: traceroot-offline-eval-api-openapi.yml
  format: yaml
  label: TraceRoot Offline Eval API
  slug: traceroot-offline-eval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-offline-eval-api-openapi.yml
- filename: traceroot-sessions-api-openapi.yml
  format: yaml
  label: TraceRoot Sessions API
  slug: traceroot-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-sessions-api-openapi.yml
- filename: traceroot-signals-api-openapi.yml
  format: yaml
  label: TraceRoot Signals API
  slug: traceroot-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-signals-api-openapi.yml
- filename: traceroot-sql-api-openapi.yml
  format: yaml
  label: TraceRoot SQL API
  slug: traceroot-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-sql-api-openapi.yml
- filename: traceroot-traces-api-openapi.yml
  format: yaml
  label: TraceRoot Traces API
  slug: traceroot-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-traces-api-openapi.yml
- filename: traceroot-whoami-api-openapi.yml
  format: yaml
  label: TraceRoot Whoami API
  slug: traceroot-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-whoami-api-openapi.yml
- filename: traceroot-widgets-api-openapi.yml
  format: yaml
  label: TraceRoot Widgets API
  slug: traceroot-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-widgets-api-openapi.yml
consequence_counts:
  read: 38
  write: 33
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TraceRoot Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 71
overview: 'TraceRoot exposes 71 API operations that an AI agent could call, of which 33 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read and 33 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TraceRoot
provider_slug: traceroot
slug: traceroot-agentic-access
source_filename: traceroot-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/traceroot-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 71\n  by_action_class:\n    connected: 38\n    acting: 33\n  by_consequence:\n    read: 38\n    write: 33\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/public/alerts\n  method: get\n  operationId: list_alerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/alerts\n  method: post\n  operationId: create_alert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/alerts/{alert_id}\n  method: delete\n  operationId: delete_alert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/alerts/{alert_id}\n  method: get\n  operationId: get_alert\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/alerts/{alert_id}\n  method: patch\n  operationId: update_alert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/alerts/{alert_id}/status\n  method: patch\n  operationId: set_alert_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/dashboards\n  method: get\n  operationId: list_dashboards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/dashboards\n  method: post\n  operationId: create_dashboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /api/v1/public/dashboards/{dashboard_id}\n  method: delete\n  operationId: delete_dashboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/dashboards/{dashboard_id}\n  method: get\n  operationId: get_dashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/dashboards/{dashboard_id}\n  method: patch\n  operationId: update_dashboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/public/dashboards/{dashboard_id}/data\n  method: get\n  operationId: get_dashboard_data\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/dataset-versions/{version_id}\n  method: get\n  operationId: get_dataset_version\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/datasets\n  method: get\n  operationId: list_datasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/datasets/{dataset_id}\n  method: get\n  operationId: get_dataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/datasets/{dataset_id}/versions\n\
  \  method: get\n  operationId: list_dataset_versions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/detectors\n  method: get\n  operationId: list_detectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/detectors\n  method: post\n  operationId: create_detector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/detectors/findings\n  method: get\n  operationId: list_findings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/public/detectors/findings/{finding_id}\n  method: get\n  operationId: get_finding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/detectors/traces/{trace_id}/finding\n  method: get\n  operationId: get_finding_by_trace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/detectors/{detector_id}\n  method: delete\n  operationId: delete_detector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/detectors/{detector_id}\n  method: get\n  operationId: get_detector\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/detectors/{detector_id}\n  method: patch\n  operationId: update_detector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/evaluation-runs\n  method: get\n  operationId: list_evaluation_runs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/evaluation-runs\n  method: post\n  operationId: register_run\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/evaluation-runs/{run_id}\n  method: get\n  operationId: read_run\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/evaluation-runs/{run_id}/complete\n  method: post\n  operationId: complete_run\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/evaluation-runs/{run_id}/results\n  method: post\n  operationId: upsert_result\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/evaluations\n  method: get\n  operationId: list_evaluations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/labels\n  method: get\n  operationId: list_labels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/labels\n  method: post\n  operationId: write_label\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/loop-memory\n  method: get\n  operationId: list_loop_memory\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/loops\n  method: get\n  operationId: list_loops\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/loops\n  method: post\n  operationId: create_loop\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/loops/{loop_id}\n  method: delete\n  operationId: delete_loop\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/public/loops/{loop_id}\n  method: get\n  operationId: get_loop\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/loops/{loop_id}\n  method: patch\n  operationId: update_loop\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/loops/{loop_id}/runs\n  method: get\n  operationId: list_loop_runs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/loops/{loop_id}/runs\n  method: post\n  operationId: run_loop\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/loops/{loop_id}/runs/{run_id}\n  method: get\n  operationId: get_loop_run\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/loops/{loop_id}/status\n  method: patch\n  operationId: set_loop_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/projects\n  method: get\n  operationId: list_projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/projects\n  method: post\n  operationId: create_project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/projects/{project_id}\n  method: delete\n  operationId: delete_project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/projects/{project_id}\n  method: patch\n  operationId: update_project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/sessions\n  method: get\n  operationId: list_sessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/sessions/{session_id}\n  method: get\n  operationId: get_session\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/signals\n  method: get\n  operationId: list_signals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/signals/{signal_id}\n  method: get\n  operationId: get_signal\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/signals/{signal_id}/status\n  method: patch\n  operationId: set_signal_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/sql\n  method: post\n  operationId: run_sql\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/sql/schema\n  method: get\n  operationId: get_sql_schema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /api/v1/public/trace-deletions\n  method: post\n  operationId: request_trace_deletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/trace-deletions/{deletion_id}\n  method: get\n  operationId: get_trace_deletion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/traces\n  method: get\n  operationId: list_traces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/traces\n  method: post\n  operationId: ingest_traces\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/traces/filter-values/{field}\n  method: get\n  operationId: list_trace_filter_values\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/traces/{trace_id}\n  method: get\n  operationId: get_trace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/traces/{trace_id}/export\n  method: get\n  operationId: export_trace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/whoami\n  method: get\n\
  \  operationId: whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/widgets\n  method: post\n  operationId: create_widget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/widgets/query\n  method: post\n  operationId: run_widget_query\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/widgets/{widget_id}\n  method: delete\n  operationId: delete_widget\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/widgets/{widget_id}\n  method: get\n  operationId: get_widget\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/widgets/{widget_id}\n  method: patch\n  operationId: update_widget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/widgets/{widget_id}/data\n  method: get\n  operationId: get_widget_data\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/workspaces\n  method: get\n  operationId: list_workspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/workspaces\n  method: post\n  operationId: create_workspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/workspaces/{workspace_id}\n  method: delete\n  operationId: delete_workspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/workspaces/{workspace_id}\n  method: patch\n  operationId: update_workspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/traceroot/agentic-access/traceroot-agentic-access.yml
summary_line: 71 operations · 33 acting
tags:
- Company
- AI Agents
- Observability
- Tracing
- LLM Evaluation
- Root Cause Analysis
- Open Source
- Developer Tools
---
