---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 20
api_specs:
- filename: fundspecdata-io-account-api-openapi.yml
  format: yaml
  label: FundSpec Data Account API
  slug: fundspecdata-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-account-api-openapi.yml
- filename: fundspecdata-io-billing-api-openapi.yml
  format: yaml
  label: FundSpec Data Billing API
  slug: fundspecdata-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-billing-api-openapi.yml
- filename: fundspecdata-io-bulk-api-openapi.yml
  format: yaml
  label: FundSpec Data Bulk API
  slug: fundspecdata-io-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-bulk-api-openapi.yml
- filename: fundspecdata-io-contact-api-openapi.yml
  format: yaml
  label: FundSpec Data Contact API
  slug: fundspecdata-io-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-contact-api-openapi.yml
- filename: fundspecdata-io-explore-api-openapi.yml
  format: yaml
  label: FundSpec Data Explore API
  slug: fundspecdata-io-explore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-explore-api-openapi.yml
- filename: fundspecdata-io-fair-value-api-openapi.yml
  format: yaml
  label: FundSpec Data Fair Value API
  slug: fundspecdata-io-fair-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-fair-value-api-openapi.yml
- filename: fundspecdata-io-fundamentals-api-openapi.yml
  format: yaml
  label: FundSpec Data Fundamentals API
  slug: fundspecdata-io-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-fundamentals-api-openapi.yml
- filename: fundspecdata-io-keys-api-openapi.yml
  format: yaml
  label: FundSpec Data Keys API
  slug: fundspecdata-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-keys-api-openapi.yml
- filename: fundspecdata-io-metrics-api-openapi.yml
  format: yaml
  label: FundSpec Data Metrics API
  slug: fundspecdata-io-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-metrics-api-openapi.yml
- filename: fundspecdata-io-momentum-api-openapi.yml
  format: yaml
  label: FundSpec Data Momentum API
  slug: fundspecdata-io-momentum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-momentum-api-openapi.yml
- filename: fundspecdata-io-relative-value-api-openapi.yml
  format: yaml
  label: FundSpec Data Relative Value API
  slug: fundspecdata-io-relative-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-relative-value-api-openapi.yml
- filename: fundspecdata-io-status-api-openapi.yml
  format: yaml
  label: FundSpec Data Status API
  slug: fundspecdata-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-status-api-openapi.yml
- filename: fundspecdata-io-technicals-api-openapi.yml
  format: yaml
  label: FundSpec Data Technicals API
  slug: fundspecdata-io-technicals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-technicals-api-openapi.yml
- filename: fundspecdata-io-tickers-api-openapi.yml
  format: yaml
  label: FundSpec Data Tickers API
  slug: fundspecdata-io-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-tickers-api-openapi.yml
consequence_counts:
  physical: 2
  read: 20
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FundSpec Data Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/auth/link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/contact
operation_count: 28
overview: 'FundSpec Data exposes 28 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 6 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FundSpec Data
provider_slug: fundspecdata-io
slug: fundspecdata-io-agentic-access
source_filename: fundspecdata-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/fundspecdata-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 20\n    acting: 8\n  by_consequence:\n    read: 20\n    write: 6\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v3/fundamentals\n  method: get\n  operationId: fundamentals_listing_v3_fundamentals_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/fundamentals/{ticker}\n  method: get\n  operationId: fundamentals_v3_fundamentals__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/fundamentals/{ticker}/periods\n  method: get\n  operationId: periods_v3_fundamentals__ticker__periods_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/metrics/{ticker}\n  method: get\n  operationId: metrics_v3_metrics__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/metrics/{ticker}/history\n  method: get\n  operationId: metrics_history_v3_metrics__ticker__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/technicals/{ticker}\n  method: get\n  operationId: technicals_v3_technicals__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/technicals/{ticker}/history\n  method: get\n  operationId: technicals_history_v3_technicals__ticker__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/relative-value/{ticker}\n  method: get\n  operationId: relative_value_v3_relative_value__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/relative-value/{ticker}/history\n  method: get\n  operationId: relative_value_history_v3_relative_value__ticker__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/fair-value/{ticker}\n  method: get\n  operationId: fair_value_v3_fair_value__ticker__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/fair-value/{ticker}/history\n  method: get\n  operationId: fair_value_history_v3_fair_value__ticker__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/momentum/{ticker}\n  method: get\n  operationId: momentum_v3_momentum__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/momentum/{ticker}/history\n  method: get\n  operationId: momentum_history_v3_momentum__ticker__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/tickers\n  method: get\n  operationId: tickers_v3_tickers_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/bulk/{dataset}\n  method: get\n  operationId: bulk_v3_bulk__dataset__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/billing/checkout\n  method: get\n  operationId: checkout_v3_billing_checkout_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/billing/portal\n  method: post\n  operationId: portal_v3_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/auth/link\n  method: post\n\
  \  operationId: send_link_v3_auth_link_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/me\n  method: get\n  operationId: me_v3_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/me/keys/{key_id}/rotate\n  method: post\n  operationId: rotate_v3_me_keys__key_id__rotate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/me/keys/sandbox\n  method:\
  \ post\n  operationId: sandbox_for_session_v3_me_keys_sandbox_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/me/portal\n  method: post\n  operationId: portal_for_session_v3_me_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/me/change-plan\n  method: post\n  operationId: change_plan_v3_me_change_plan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/status\n  method: get\n  operationId: status_v3_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/explore/{ticker}\n  method: get\n  operationId: explore_v3_explore__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/contact\n  method: post\n  operationId: contact_v3_contact_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/keys/sandbox\n  method: post\n  operationId:\
  \ sandbox_key_v3_keys_sandbox_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/account\n  method: get\n  operationId: account_v3_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fundspecdata-io/agentic-access/fundspecdata-io-agentic-access.yml
summary_line: 28 operations · 8 acting
tags:
- Company
- Financial Data
- Market Data
- Stocks
- Fundamentals
- Valuation
- SEC Filings
- MCP
- Fintech
---
