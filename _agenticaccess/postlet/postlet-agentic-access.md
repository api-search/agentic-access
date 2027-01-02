---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: postlet-ad-accounts-api-openapi.yml
  format: yaml
  label: Postlet Ad accounts API
  slug: postlet-ad-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-ad-accounts-api-openapi.yml
- filename: postlet-ad-sets-api-openapi.yml
  format: yaml
  label: Postlet Ad sets API
  slug: postlet-ad-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-ad-sets-api-openapi.yml
- filename: postlet-ads-api-openapi.yml
  format: yaml
  label: Postlet Ads API
  slug: postlet-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-ads-api-openapi.yml
- filename: postlet-agents-api-openapi.yml
  format: yaml
  label: Postlet Agents API
  slug: postlet-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-agents-api-openapi.yml
- filename: postlet-audiences-api-openapi.yml
  format: yaml
  label: Postlet Audiences API
  slug: postlet-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-audiences-api-openapi.yml
- filename: postlet-campaigns-api-openapi.yml
  format: yaml
  label: Postlet Campaigns API
  slug: postlet-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-campaigns-api-openapi.yml
- filename: postlet-metrics-api-openapi.yml
  format: yaml
  label: Postlet Metrics API
  slug: postlet-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-metrics-api-openapi.yml
- filename: postlet-recommendations-api-openapi.yml
  format: yaml
  label: Postlet Recommendations API
  slug: postlet-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-recommendations-api-openapi.yml
- filename: postlet-rules-api-openapi.yml
  format: yaml
  label: Postlet Rules API
  slug: postlet-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-rules-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Postlet Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Postlet exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Postlet
provider_slug: postlet
slug: postlet-agentic-access
source_filename: postlet-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/postlet-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/ad-accounts\n  method: get\n  operationId: listAdAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns\n  method: get\n  operationId: listCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ad-sets\n  method: get\n  operationId: listAdSets\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ads\n  method: get\n  operationId: listAds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ads/{id}\n  method: get\n  operationId: getAd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metrics/daily\n  method: get\n  operationId: listDailyMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metrics/summary\n  method: get\n  operationId: getMetricsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audiences\n\
  \  method: get\n  operationId: listAudiences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rules\n  method: get\n  operationId: listRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents\n  method: get\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent-notifications\n  method: get\n  operationId: listAgentNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recommendations\n  method: get\n  operationId: listRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/postlet/agentic-access/postlet-agentic-access.yml
summary_line: 12 operations
tags:
- Company
- Advertising
- Marketing
- AI Agents
- Paid Media
- Analytics
- Experimentation
---
