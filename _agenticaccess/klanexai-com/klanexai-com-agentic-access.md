---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 13
api_specs:
- filename: klanexai-com-api-key-api-openapi.yml
  format: yaml
  label: Klanex Api Key API
  slug: klanexai-com-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-api-key-api-openapi.yml
- filename: klanexai-com-auth-api-openapi.yml
  format: yaml
  label: Klanex Auth API
  slug: klanexai-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-auth-api-openapi.yml
- filename: klanexai-com-connections-api-openapi.yml
  format: yaml
  label: Klanex Connections API
  slug: klanexai-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-connections-api-openapi.yml
- filename: klanexai-com-dashboard-api-openapi.yml
  format: yaml
  label: Klanex Dashboard API
  slug: klanexai-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-dashboard-api-openapi.yml
- filename: klanexai-com-executions-api-openapi.yml
  format: yaml
  label: Klanex Executions API
  slug: klanexai-com-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-executions-api-openapi.yml
- filename: klanexai-com-healthz-api-openapi.yml
  format: yaml
  label: Klanex Healthz API
  slug: klanexai-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-healthz-api-openapi.yml
- filename: klanexai-com-integrations-api-openapi.yml
  format: yaml
  label: Klanex Integrations API
  slug: klanexai-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-integrations-api-openapi.yml
- filename: klanexai-com-openapi-yaml-api-openapi.yml
  format: yaml
  label: Klanex Openapi.yaml API
  slug: klanexai-com-openapi-yaml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-openapi-yaml-api-openapi.yml
- filename: klanexai-com-replays-api-openapi.yml
  format: yaml
  label: Klanex Replays API
  slug: klanexai-com-replays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-replays-api-openapi.yml
- filename: klanexai-com-webhook-secret-api-openapi.yml
  format: yaml
  label: Klanex Webhook Secret API
  slug: klanexai-com-webhook-secret-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-webhook-secret-api-openapi.yml
consequence_counts:
  physical: 1
  read: 13
  safety-critical: 1
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Klanex Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/logout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/executions/{id}/redeliver
operation_count: 30
overview: 'Klanex exposes 30 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 15 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Klanex
provider_slug: klanexai-com
slug: klanexai-com-agentic-access
source_filename: klanexai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/klanexai-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    acting: 17\n    connected: 13\n  by_consequence:\n    write: 15\n    read: 13\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/executions\n  method: post\n  operationId: createExecution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/executions\n  method: get\n  operationId: listExecutions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/executions/{id}\n  method: get\n  operationId: getExecution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/executions/{id}/replay\n  method: post\n  operationId: replayExecution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/executions/{id}/deliveries\n  method: get\n  operationId: listDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/executions/{id}/redeliver\n  method: post\n  operationId:\
  \ redeliverExecution\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/replays\n  method: post\n  operationId: bulkReplay\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/executions/{id}/approve\n  method: post\n  operationId: approveExecution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/executions/{id}/reject\n  method: post\n  operationId: rejectExecution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations\n  method: get\n  operationId: getIntegrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-key/rotate\n  method: post\n  operationId: rotateAPIKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-secret/rotate\n\
  \  method: post\n  operationId: rotateWebhookSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/slack\n  method: put\n  operationId: putSlackIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/slack\n  method: delete\n  operationId: deleteSlackIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/jira\n  method: put\n  operationId: putJiraIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/jira\n  method: delete\n  operationId: deleteJiraIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/slack/actions\n  method: post\n  operationId: slackAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections\n  method: post\n  operationId: createConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections\n  method: get\n  operationId: listConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{id}\n  method: get\n  operationId: getConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{id}\n  method: delete\n  operationId: deleteConnection\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{id}/authorize\n  method: get\n  operationId: authorizeConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/callback\n  method: get\n  operationId: oauthCallback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/config\n  method: get\n  operationId: getAuthConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/session\n  method: post\n  operationId:\
  \ createDashboardSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/me\n  method: get\n  operationId: getAuthMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/logout\n  method: post\n  operationId: logoutDashboardSession\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dashboard/\n  method: get\n  operationId: dashboard\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.yaml\n  method: get\n  operationId: openapiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/klanexai-com/agentic-access/klanexai-com-agentic-access.yml
summary_line: 30 operations · 17 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Execution
- Agents
- Integration
- Platform
---
