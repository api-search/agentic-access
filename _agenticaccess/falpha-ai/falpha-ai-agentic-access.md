---
acting_count: 0
action_class_counts:
  connected: 16
api_specs:
- filename: falpha-ai-account-api-openapi.yml
  format: yaml
  label: fAlpha Account API
  slug: falpha-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falpha-ai/openapi/falpha-ai-account-api-openapi.yml
- filename: falpha-ai-discovery-api-openapi.yml
  format: yaml
  label: fAlpha Discovery API
  slug: falpha-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falpha-ai/openapi/falpha-ai-discovery-api-openapi.yml
- filename: falpha-ai-events-api-openapi.yml
  format: yaml
  label: fAlpha Events API
  slug: falpha-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falpha-ai/openapi/falpha-ai-events-api-openapi.yml
- filename: falpha-ai-health-api-openapi.yml
  format: yaml
  label: fAlpha Health API
  slug: falpha-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falpha-ai/openapi/falpha-ai-health-api-openapi.yml
- filename: falpha-ai-news-api-openapi.yml
  format: yaml
  label: fAlpha News API
  slug: falpha-ai-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falpha-ai/openapi/falpha-ai-news-api-openapi.yml
- filename: falpha-ai-signals-api-openapi.yml
  format: yaml
  label: fAlpha Signals API
  slug: falpha-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falpha-ai/openapi/falpha-ai-signals-api-openapi.yml
consequence_counts:
  read: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: fAlpha Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'fAlpha exposes 16 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: fAlpha
provider_slug: falpha-ai
slug: falpha-ai-agentic-access
source_filename: falpha-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/falpha-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 16\n  by_consequence:\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals/{ticker}\n  method: get\n  operationId: get_signals_signals__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals-history/{ticker}\n  method: get\n\
  \  operationId: get_signal_history_signals_history__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals-history-batched\n  method: get\n  operationId: get_signal_history_batched_signals_history_batched_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals-history-all\n  method: get\n  operationId: get_signal_history_all_signals_history_all_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals-batched\n  method: get\n  operationId: get_signals_batched_signals_batched_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener\n  method:\
  \ get\n  operationId: get_screener_screener_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals-card\n  method: get\n  operationId: get_signals_card_signals_card_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/{ticker}\n  method: get\n  operationId: get_articles_articles__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: get_account_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/usage\n  method: get\n  operationId: get_account_usage_account_usage_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers/available\n  method: get\n  operationId: get_tickers_available_tickers_available_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sectors\n  method: get\n  operationId: get_sectors_sectors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: get_events_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sentiment\n  method: get\n  operationId: get_sentiment_sentiment_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /metrics\n  method: get\n  operationId: get_metrics_metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/falpha-ai/agentic-access/falpha-ai-agentic-access.yml
summary_line: 16 operations
tags:
- Finance
- Artificial Intelligence
- Trading
- Validation
- Analytics
---
