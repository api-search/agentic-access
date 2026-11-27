---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 9
api_specs:
- filename: lassare-com-admin-api-openapi.yml
  format: yaml
  label: Lassare Admin API
  slug: lassare-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lassare-com/openapi/lassare-com-admin-api-openapi.yml
- filename: lassare-com-decision-api-openapi.yml
  format: yaml
  label: Lassare Decision API
  slug: lassare-com-decision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lassare-com/openapi/lassare-com-decision-api-openapi.yml
- filename: lassare-com-health-api-openapi.yml
  format: yaml
  label: Lassare Health API
  slug: lassare-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lassare-com/openapi/lassare-com-health-api-openapi.yml
- filename: lassare-com-logs-api-openapi.yml
  format: yaml
  label: Lassare Logs API
  slug: lassare-com-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lassare-com/openapi/lassare-com-logs-api-openapi.yml
- filename: lassare-com-settings-api-openapi.yml
  format: yaml
  label: Lassare Settings API
  slug: lassare-com-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lassare-com/openapi/lassare-com-settings-api-openapi.yml
- filename: lassare-com-slack-api-openapi.yml
  format: yaml
  label: Lassare Slack API
  slug: lassare-com-slack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lassare-com/openapi/lassare-com-slack-api-openapi.yml
- filename: lassare-com-teams-api-openapi.yml
  format: yaml
  label: Lassare Teams API
  slug: lassare-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lassare-com/openapi/lassare-com-teams-api-openapi.yml
- filename: lassare-com-webhook-decisions-api-openapi.yml
  format: yaml
  label: Lassare Webhook Decisions API
  slug: lassare-com-webhook-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lassare-com/openapi/lassare-com-webhook-decisions-api-openapi.yml
consequence_counts:
  read: 9
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Lassare Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Lassare exposes 18 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lassare
provider_slug: lassare-com
slug: lassare-com-agentic-access
source_filename: lassare-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/lassare-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 9\n    acting: 9\n  by_consequence:\n    read: 9\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/ready\n  method: get\n  operationId: readiness_check_health_ready_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decision\n\
  \  method: post\n  operationId: submit_decision_v1_decision_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/v1/logs\n  method: get\n  operationId: get_logs_v1_v1_logs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settings/company\n  method: post\n  operationId: create_company_settings_v1_settings_company_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/company/{company_id}\n  method:\
  \ put\n  operationId: update_company_settings_v1_settings_company__company_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/project\n  method: post\n  operationId: create_project_settings_v1_settings_project_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/project/{project_id}\n  method: get\n  operationId: get_project_settings_v1_settings_project__project_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/settings/project/{project_id}\n  method: put\n  operationId: update_project_settings_v1_settings_project__project_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/stats\n  method: get\n  operationId: get_gateway_stats_v1_admin_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/requests/{request_id}/retry\n  method: post\n  operationId: retry_request_v1_admin_requests__request_id__retry_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/requests/{request_id}/cancel\n  method: post\n  operationId: cancel_request_v1_admin_requests__request_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/slack/validate\n  method: post\n  operationId: validate_slack_id_v1_slack_validate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/slack/workspace/{workspace_id}\n  method: get\n  operationId: check_workspace_status_v1_slack_workspace__workspace_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/slack/oauth/callback\n  method: get\n  operationId: slack_oauth_callback_v1_slack_oauth_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/test/teams\n  method: post\n  operationId: test_teams_notification_v1_test_teams_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/test/teams/validate\n  method: post\n  operationId: validate_teams_id_v1_test_teams_validate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/decisions/{webhook_id}\n  method: post\n  operationId: receive_webhook_decision_v1_webhooks_decisions__webhook_id__post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/lassare-com/agentic-access/lassare-com-agentic-access.yml
summary_line: 18 operations · 9 acting
tags:
- Human-in-the-Loop
- MCP Protocol
- Remote agent control
- Developer Tools
---
