---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 18
api_specs:
- filename: cpz-lab-com-accounts-api-openapi.yml
  format: yaml
  label: CPZ Lab Accounts API
  slug: cpz-lab-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpz-lab-com/openapi/cpz-lab-com-accounts-api-openapi.yml
- filename: cpz-lab-com-actions-api-openapi.yml
  format: yaml
  label: CPZ Lab Actions API
  slug: cpz-lab-com-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpz-lab-com/openapi/cpz-lab-com-actions-api-openapi.yml
- filename: cpz-lab-com-backtests-api-openapi.yml
  format: yaml
  label: CPZ Lab Backtests API
  slug: cpz-lab-com-backtests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpz-lab-com/openapi/cpz-lab-com-backtests-api-openapi.yml
- filename: cpz-lab-com-cash-api-openapi.yml
  format: yaml
  label: CPZ Lab Cash API
  slug: cpz-lab-com-cash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpz-lab-com/openapi/cpz-lab-com-cash-api-openapi.yml
- filename: cpz-lab-com-data-files-api-openapi.yml
  format: yaml
  label: CPZ Lab Data Files API
  slug: cpz-lab-com-data-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpz-lab-com/openapi/cpz-lab-com-data-files-api-openapi.yml
- filename: cpz-lab-com-me-api-openapi.yml
  format: yaml
  label: CPZ Lab Me API
  slug: cpz-lab-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpz-lab-com/openapi/cpz-lab-com-me-api-openapi.yml
- filename: cpz-lab-com-order-approvals-api-openapi.yml
  format: yaml
  label: CPZ Lab Order Approvals API
  slug: cpz-lab-com-order-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpz-lab-com/openapi/cpz-lab-com-order-approvals-api-openapi.yml
- filename: cpz-lab-com-orders-api-openapi.yml
  format: yaml
  label: CPZ Lab Orders API
  slug: cpz-lab-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpz-lab-com/openapi/cpz-lab-com-orders-api-openapi.yml
- filename: cpz-lab-com-positions-api-openapi.yml
  format: yaml
  label: CPZ Lab Positions API
  slug: cpz-lab-com-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpz-lab-com/openapi/cpz-lab-com-positions-api-openapi.yml
- filename: cpz-lab-com-risk-snapshots-api-openapi.yml
  format: yaml
  label: CPZ Lab Risk Snapshots API
  slug: cpz-lab-com-risk-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpz-lab-com/openapi/cpz-lab-com-risk-snapshots-api-openapi.yml
- filename: cpz-lab-com-strategies-api-openapi.yml
  format: yaml
  label: CPZ Lab Strategies API
  slug: cpz-lab-com-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpz-lab-com/openapi/cpz-lab-com-strategies-api-openapi.yml
- filename: cpz-lab-com-transactions-api-openapi.yml
  format: yaml
  label: CPZ Lab Transactions API
  slug: cpz-lab-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpz-lab-com/openapi/cpz-lab-com-transactions-api-openapi.yml
- filename: cpz-lab-com-watchlist-api-openapi.yml
  format: yaml
  label: CPZ Lab Watchlist API
  slug: cpz-lab-com-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpz-lab-com/openapi/cpz-lab-com-watchlist-api-openapi.yml
- filename: cpz-lab-com-webhooks-api-openapi.yml
  format: yaml
  label: CPZ Lab Webhooks API
  slug: cpz-lab-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpz-lab-com/openapi/cpz-lab-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 18
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CPZ Lab Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
operation_count: 31
overview: 'CPZ Lab exposes 31 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 12 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CPZ Lab
provider_slug: cpz-lab-com
slug: cpz-lab-com-agentic-access
source_filename: cpz-lab-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/cpz-lab-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 18\n    acting: 13\n  by_consequence:\n    read: 18\n    write: 12\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /strategies\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /strategies\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /strategies/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /strategies/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /strategies/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data-files\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-files\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data-files/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-files/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data-files/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /backtests\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /backtests/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /positions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /risk-snapshots\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /order-approvals\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /order-approvals/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /watchlist\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlist\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlist/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /cash\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio-sync\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /market-data\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /risk-compute\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /execute\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/cpz-lab-com/agentic-access/cpz-lab-com-agentic-access.yml
summary_line: 31 operations · 13 acting
tags:
- Company
- Trading
- Algorithmic Trading
- Quantitative Finance
- Backtesting
- Risk Management
- Artificial Intelligence
- MCP
- Python SDK
---
