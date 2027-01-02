---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: redbark-com-accounts-api-openapi.yml
  format: yaml
  label: Redbark Accounts API
  slug: redbark-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redbark-com/openapi/redbark-com-accounts-api-openapi.yml
- filename: redbark-com-balances-api-openapi.yml
  format: yaml
  label: Redbark Balances API
  slug: redbark-com-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redbark-com/openapi/redbark-com-balances-api-openapi.yml
- filename: redbark-com-categories-api-openapi.yml
  format: yaml
  label: Redbark Categories API
  slug: redbark-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redbark-com/openapi/redbark-com-categories-api-openapi.yml
- filename: redbark-com-connections-api-openapi.yml
  format: yaml
  label: Redbark Connections API
  slug: redbark-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redbark-com/openapi/redbark-com-connections-api-openapi.yml
- filename: redbark-com-health-api-openapi.yml
  format: yaml
  label: Redbark Health API
  slug: redbark-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redbark-com/openapi/redbark-com-health-api-openapi.yml
- filename: redbark-com-holdings-api-openapi.yml
  format: yaml
  label: Redbark Holdings API
  slug: redbark-com-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redbark-com/openapi/redbark-com-holdings-api-openapi.yml
- filename: redbark-com-trades-api-openapi.yml
  format: yaml
  label: Redbark Trades API
  slug: redbark-com-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redbark-com/openapi/redbark-com-trades-api-openapi.yml
- filename: redbark-com-transactions-api-openapi.yml
  format: yaml
  label: Redbark Transactions API
  slug: redbark-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redbark-com/openapi/redbark-com-transactions-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Redbark Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Redbark exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Redbark
provider_slug: redbark-com
slug: redbark-com-agentic-access
source_filename: redbark-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/redbark-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account-details\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/balances\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/categories\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/holdings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trades\n  method:\
  \ get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/redbark-com/agentic-access/redbark-com-agentic-access.yml
summary_line: 9 operations
tags:
- Finance
- Banking
- Data Sync
- Automation
---
