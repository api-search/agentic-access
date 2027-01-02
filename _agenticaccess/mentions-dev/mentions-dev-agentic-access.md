---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 34
api_specs:
- filename: mentions-dev-account-api-openapi.yml
  format: yaml
  label: Mentions.dev Account API
  slug: mentions-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-account-api-openapi.yml
- filename: mentions-dev-agent-sign-up-api-openapi.yml
  format: yaml
  label: Mentions.dev Agent sign-up API
  slug: mentions-dev-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-agent-sign-up-api-openapi.yml
- filename: mentions-dev-analytics-api-openapi.yml
  format: yaml
  label: Mentions.dev Analytics API
  slug: mentions-dev-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-analytics-api-openapi.yml
- filename: mentions-dev-answers-api-openapi.yml
  format: yaml
  label: Mentions.dev Answers API
  slug: mentions-dev-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-answers-api-openapi.yml
- filename: mentions-dev-brands-api-openapi.yml
  format: yaml
  label: Mentions.dev Brands API
  slug: mentions-dev-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-brands-api-openapi.yml
- filename: mentions-dev-events-api-openapi.yml
  format: yaml
  label: Mentions.dev Events API
  slug: mentions-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-events-api-openapi.yml
- filename: mentions-dev-mentions-api-openapi.yml
  format: yaml
  label: Mentions.dev Mentions API
  slug: mentions-dev-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-mentions-api-openapi.yml
- filename: mentions-dev-monitors-api-openapi.yml
  format: yaml
  label: Mentions.dev Monitors API
  slug: mentions-dev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-monitors-api-openapi.yml
- filename: mentions-dev-reviews-api-openapi.yml
  format: yaml
  label: Mentions.dev Reviews API
  slug: mentions-dev-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-reviews-api-openapi.yml
- filename: mentions-dev-rules-api-openapi.yml
  format: yaml
  label: Mentions.dev Rules API
  slug: mentions-dev-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-rules-api-openapi.yml
- filename: mentions-dev-search-api-openapi.yml
  format: yaml
  label: Mentions.dev Search API
  slug: mentions-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-search-api-openapi.yml
- filename: mentions-dev-social-api-openapi.yml
  format: yaml
  label: Mentions.dev Social API
  slug: mentions-dev-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-social-api-openapi.yml
- filename: mentions-dev-views-api-openapi.yml
  format: yaml
  label: Mentions.dev Views API
  slug: mentions-dev-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-views-api-openapi.yml
- filename: mentions-dev-webhooks-api-openapi.yml
  format: yaml
  label: Mentions.dev Webhooks API
  slug: mentions-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-webhooks-api-openapi.yml
consequence_counts:
  read: 34
  write: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mentions.dev Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 57
overview: 'Mentions.dev exposes 57 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 read and 23 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mentions.dev
provider_slug: mentions-dev
slug: mentions-dev-agentic-access
source_filename: mentions-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/mentions-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 57\n  by_action_class:\n    connected: 34\n    acting: 23\n  by_consequence:\n    read: 34\n    write: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /mentions/search\n  method: get\n  operationId: social_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reviews/list\n  method: get\n  operationId: reviews_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /answers/check\n  method: post\n\
  \  operationId: answers_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /answers/result\n  method: get\n  operationId: answers_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/reports\n  method: post\n  operationId: search_reports_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search/reports/{id}\n  method: get\n  operationId: search_reports_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands\n  method: get\n  operationId: brands_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands\n  method: post\n  operationId: brands_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{id}\n  method: get\n  operationId: brands_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{id}\n  method: patch\n  operationId: brands_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{id}/competitors\n  method: get\n  operationId: brands_competitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mentions\n  method: get\n  operationId: mentions_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mentions/{id}\n  method: get\n  operationId: mentions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mentions/{id}\n  method: patch\n  operationId: mentions_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mentions/batch\n  method: post\n  operationId: mentions_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{id}/observations\n  method: get\n  operationId: mentions_observations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/summary\n  method: get\n  operationId: analytics_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /analytics/series\n  method: get\n  operationId: analytics_series\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/breakdown\n  method: get\n  operationId: analytics_breakdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/visibility\n  method: get\n  operationId: analytics_visibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/citations\n  method: get\n  operationId: analytics_citations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/share-of-voice\n  method: get\n  operationId: analytics_share_of_voice\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /views\n  method: get\n  operationId: views_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /views\n  method: post\n  operationId: views_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /views/{id}\n  method: get\n  operationId: views_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /views/{id}\n  method: patch\n  operationId: views_update\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /views/{id}\n  method: delete\n  operationId: views_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rules\n  method: get\n  operationId: rules_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rules\n  method: post\n  operationId: rules_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rules/{id}\n  method: get\n  operationId: rules_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rules/{id}\n  method: patch\n  operationId: rules_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rules/{id}\n  method: delete\n  operationId: rules_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /rules/preview\n  method: get\n  operationId: rules_preview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors\n  method: post\n  operationId: monitors_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors\n  method: get\n  operationId: monitors_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{id}\n  method: get\n  operationId: monitors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /monitors/{id}\n  method: patch\n  operationId: monitors_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{id}\n  method: delete\n  operationId: monitors_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{id}/run\n  method: post\n  operationId: monitors_run\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /monitors/{id}/runs\n  method: get\n  operationId: monitors_runs_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{id}/runs/{run_id}\n  method: get\n  operationId: monitors_runs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/sources\n  method: get\n  operationId: monitors_sources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/limits\n  method: get\n  operationId: monitors_limits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/usage\n  method: get\n  operationId:\
  \ monitors_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: events_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: webhooks_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  operationId: webhooks_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}/deliveries\n  method: get\n  operationId: webhooks_deliveries\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}\n  method: delete\n  operationId: webhooks_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: patch\n  operationId: webhooks_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/test\n  method: post\n  operationId: webhooks_test\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/deliveries/{delivery_id}/replay\n  method: post\n  operationId: webhooks_replay\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/rotate-secret\n  method: post\n  operationId: webhooks_rotate-secret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account\n  method: get\n  operationId: account_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/charges\n  method: get\n  operationId: account_charges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/agent-sign-up\n  method: post\n  operationId: agent_sign_up_start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/agent-sign-up/keys\n  method: post\n  operationId: agent_sign_up_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mentions-dev/agentic-access/mentions-dev-agentic-access.yml
summary_line: 57 operations · 23 acting
tags:
- Company
- Brand Monitoring
- AI Visibility
- Answer Engine Optimization
- Social Listening
- Reviews
- Search
- MCP
- AI Agents
---
