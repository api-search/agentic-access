---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 14
api_specs:
- filename: rawquotes-io-insights-api-openapi.yml
  format: yaml
  label: RawQuotes Insights API
  slug: rawquotes-io-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-insights-api-openapi.yml
- filename: rawquotes-io-plan-api-openapi.yml
  format: yaml
  label: RawQuotes Plan API
  slug: rawquotes-io-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-plan-api-openapi.yml
- filename: rawquotes-io-projects-api-openapi.yml
  format: yaml
  label: RawQuotes Projects API
  slug: rawquotes-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-projects-api-openapi.yml
- filename: rawquotes-io-responses-api-openapi.yml
  format: yaml
  label: RawQuotes Responses API
  slug: rawquotes-io-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-responses-api-openapi.yml
- filename: rawquotes-io-sources-api-openapi.yml
  format: yaml
  label: RawQuotes Sources API
  slug: rawquotes-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-sources-api-openapi.yml
- filename: rawquotes-io-surveys-api-openapi.yml
  format: yaml
  label: RawQuotes Surveys API
  slug: rawquotes-io-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-surveys-api-openapi.yml
- filename: rawquotes-io-tracked-insights-api-openapi.yml
  format: yaml
  label: RawQuotes Tracked Insights API
  slug: rawquotes-io-tracked-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-tracked-insights-api-openapi.yml
consequence_counts:
  read: 14
  safety-critical: 2
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: RawQuotes Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/insights/share-links/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/tracked-insights/{id}
operation_count: 33
overview: 'RawQuotes exposes 33 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 17 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RawQuotes
provider_slug: rawquotes-io
slug: rawquotes-io-agentic-access
source_filename: rawquotes-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: generated\nsource: openapi/rawquotes-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 14\n    acting: 19\n  by_consequence:\n    read: 14\n    write: 17\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/insights\n  method: get\n  operationId: get_panel_insight_snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insights/export.xlsx\n  method: get\n  operationId: get_panel_insight_export_xlsx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /api/v1/insights/progress\n  method: get\n  operationId: get_panel_insight_progress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insights/share-links\n  method: get\n  operationId: get_panel_insight_share_link_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insights/share-links\n  method: post\n  operationId: post_panel_insight_share_link_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/insights/share-links/{id}\n  method: delete\n  operationId: delete_panel_insight_share_link_revoke\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/insights/trend\n  method: get\n  operationId: get_panel_insight_trend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insights/windows/{label}/recompute\n  method: post\n  operationId: post_panel_insight_recompute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/plan/usage\n  method: get\n  operationId: get_panel_plan_usage\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects\n  method: get\n  operationId: get_panel_project_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects\n  method: post\n  operationId: post_panel_project_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectId}\n  method: delete\n  operationId: delete_panel_project_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectId}\n  method: get\n  operationId: get_panel_project_show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{projectId}\n  method: put\n  operationId: put_panel_project_rename\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/responses\n  method: get\n  operationId: get_panel_response_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/responses\n  method: post\n  operationId:\
  \ post_panel_response_submit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/responses/export.xlsx\n  method: get\n  operationId: get_panel_response_export_xlsx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sources\n  method: get\n  operationId: get_panel_source_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sources\n  method: post\n  operationId: post_panel_source_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sources/{id}\n  method: delete\n  operationId: delete_panel_source_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sources/{id}\n  method: put\n  operationId: put_panel_source_save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sources/{sourceId}/imports\n  method: post\n  operationId: post_panel_source_imports_add\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sources/{sourceId}/items\n  method: post\n  operationId: post_panel_source_items_add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/surveys\n  method: get\n  operationId: get_panel_survey_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/surveys\n  method: post\n  operationId: post_panel_survey_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/surveys/{id}\n  method: delete\n  operationId: delete_panel_survey_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/surveys/{id}\n  method: get\n  operationId: get_panel_survey_show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/surveys/{id}\n  method: put\n  operationId: put_panel_survey_save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/surveys/{surveyId}/fills\n  method: post\n  operationId: post_api_v1_survey_fill_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tracked-insights\n  method: get\n  operationId: get_panel_tracked_insight_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tracked-insights\n  method: post\n  operationId: post_panel_tracked_insight_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tracked-insights/{id}\n  method: delete\n  operationId: delete_panel_tracked_insight_stop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/tracked-insights/{id}\n  method: put\n  operationId: put_panel_tracked_insight_change\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rawquotes-io/agentic-access/rawquotes-io-agentic-access.yml
summary_line: 33 operations · 19 acting · 2 human-in-the-loop
tags:
- Company
- Feedback
- SaaS
- Analytics
- CustomerInsights
---
