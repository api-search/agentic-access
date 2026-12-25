---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 8
api_specs:
- filename: rainplover-account-api-openapi.yml
  format: yaml
  label: Rainplover Account API
  slug: rainplover-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-account-api-openapi.yml
- filename: rainplover-accounts-api-openapi.yml
  format: yaml
  label: Rainplover Accounts API
  slug: rainplover-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-accounts-api-openapi.yml
- filename: rainplover-alerts-api-openapi.yml
  format: yaml
  label: Rainplover Alerts API
  slug: rainplover-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-alerts-api-openapi.yml
- filename: rainplover-earthquakes-api-openapi.yml
  format: yaml
  label: Rainplover Earthquakes API
  slug: rainplover-earthquakes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-earthquakes-api-openapi.yml
- filename: rainplover-forecast-api-openapi.yml
  format: yaml
  label: Rainplover Forecast API
  slug: rainplover-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-forecast-api-openapi.yml
- filename: rainplover-places-api-openapi.yml
  format: yaml
  label: Rainplover Places API
  slug: rainplover-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-places-api-openapi.yml
- filename: rainplover-pricing-api-openapi.yml
  format: yaml
  label: Rainplover Pricing API
  slug: rainplover-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-pricing-api-openapi.yml
- filename: rainplover-subscriptions-api-openapi.yml
  format: yaml
  label: Rainplover Subscriptions API
  slug: rainplover-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-subscriptions-api-openapi.yml
- filename: rainplover-usage-api-openapi.yml
  format: yaml
  label: Rainplover Usage API
  slug: rainplover-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-usage-api-openapi.yml
consequence_counts:
  read: 8
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Rainplover Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Rainplover exposes 11 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rainplover
provider_slug: rainplover
slug: rainplover-agentic-access
source_filename: rainplover-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/rainplover-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 8\n    acting: 3\n  by_consequence:\n    read: 8\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/forecast\n  method: get\n  operationId: get_forecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/alerts\n  method: get\n  operationId: get_alerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/earthquakes\n  method: get\n  operationId:\
  \ get_earthquakes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/places\n  method: get\n  operationId: find_place\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions\n  method: post\n  operationId: subscribe_alerts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscriptions\n  method: get\n  operationId: list_subscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions/{id}\n  method: delete\n\
  \  operationId: delete_subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts\n  method: post\n  operationId: create_account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: get_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pricing\n  method: get\n  operationId: get_pricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rainplover/agentic-access/rainplover-agentic-access.yml
summary_line: 11 operations · 3 acting
tags:
- Weather API
- Alerts
- Earthquakes
- AI Agents
- Developers
- Subscription
- Data
---
