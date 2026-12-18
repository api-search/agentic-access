---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 18
api_specs:
- filename: getcore-me-activity-api-openapi.yml
  format: yaml
  label: CORE Activity API
  slug: getcore-me-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-activity-api-openapi.yml
- filename: getcore-me-add-api-openapi.yml
  format: yaml
  label: CORE Add API
  slug: getcore-me-add-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-add-api-openapi.yml
- filename: getcore-me-conversations-api-openapi.yml
  format: yaml
  label: CORE Conversations API
  slug: getcore-me-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-conversations-api-openapi.yml
- filename: getcore-me-episodes-api-openapi.yml
  format: yaml
  label: CORE Episodes API
  slug: getcore-me-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-episodes-api-openapi.yml
- filename: getcore-me-ingestion-queue-api-openapi.yml
  format: yaml
  label: CORE Ingestion Queue API
  slug: getcore-me-ingestion-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-ingestion-queue-api-openapi.yml
- filename: getcore-me-ingestion-rules-api-openapi.yml
  format: yaml
  label: CORE Ingestion Rules API
  slug: getcore-me-ingestion-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-ingestion-rules-api-openapi.yml
- filename: getcore-me-integration-account-api-openapi.yml
  format: yaml
  label: CORE Integration Account API
  slug: getcore-me-integration-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-integration-account-api-openapi.yml
- filename: getcore-me-integrations-api-openapi.yml
  format: yaml
  label: CORE Integrations API
  slug: getcore-me-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-integrations-api-openapi.yml
- filename: getcore-me-labels-api-openapi.yml
  format: yaml
  label: CORE Labels API
  slug: getcore-me-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-labels-api-openapi.yml
- filename: getcore-me-logs-api-openapi.yml
  format: yaml
  label: CORE Logs API
  slug: getcore-me-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-logs-api-openapi.yml
- filename: getcore-me-oauth-api-openapi.yml
  format: yaml
  label: CORE OAuth API
  slug: getcore-me-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-oauth-api-openapi.yml
- filename: getcore-me-profile-api-openapi.yml
  format: yaml
  label: CORE Profile API
  slug: getcore-me-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-profile-api-openapi.yml
- filename: getcore-me-search-api-openapi.yml
  format: yaml
  label: CORE Search API
  slug: getcore-me-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-search-api-openapi.yml
- filename: getcore-me-webhooks-api-openapi.yml
  format: yaml
  label: CORE Webhooks API
  slug: getcore-me-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-webhooks-api-openapi.yml
consequence_counts:
  read: 18
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CORE Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 35
overview: 'CORE exposes 35 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CORE
provider_slug: getcore-me
slug: getcore-me-agentic-access
source_filename: getcore-me-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/getcore-me-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 18\n    acting: 17\n  by_consequence:\n    read: 18\n    write: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /oauth/authorize\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /oauth/token\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/userinfo\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/tokeninfo\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/profile\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: post\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/add\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/activity\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/labels\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations\n  method:\
  \ get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - integration\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integration_account\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integration_account\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integration_account/disconnect\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integration_account/disconnect_mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/oauth/clients\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/oauth/clients\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/oauth/clients/{clientId}\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/oauth/clients/{clientId}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/oauth/clients/{clientId}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/episodes/{episodeId}/facts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/logs\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/logs/{logId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/logs/{logId}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ingestion-queue/status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{id}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /api/v1/ingestion-rules\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ingestion-rules\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ingestion-rules\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ingestion-rules/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ingestion-rules/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/getcore-me/agentic-access/getcore-me-agentic-access.yml
summary_line: 35 operations · 17 acting
tags:
- Company
- Artificial Intelligence
- AI Agents
- Memory
- Knowledge Graph
- Open Source
- Self-Hosted
- Personal Productivity
---
