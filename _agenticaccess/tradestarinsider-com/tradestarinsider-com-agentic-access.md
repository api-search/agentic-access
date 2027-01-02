---
acting_count: 0
action_class_counts:
  connected: 17
api_specs:
- filename: tradestarinsider-com-activist-api-openapi.yml
  format: yaml
  label: TradeStar Insider Activist API
  slug: tradestarinsider-com-activist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-activist-api-openapi.yml
- filename: tradestarinsider-com-amendments-api-openapi.yml
  format: yaml
  label: TradeStar Insider Amendments API
  slug: tradestarinsider-com-amendments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-amendments-api-openapi.yml
- filename: tradestarinsider-com-fund-api-openapi.yml
  format: yaml
  label: TradeStar Insider Fund API
  slug: tradestarinsider-com-fund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-fund-api-openapi.yml
- filename: tradestarinsider-com-health-api-openapi.yml
  format: yaml
  label: TradeStar Insider Health API
  slug: tradestarinsider-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-health-api-openapi.yml
- filename: tradestarinsider-com-public-api-openapi.yml
  format: yaml
  label: TradeStar Insider Public API
  slug: tradestarinsider-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-public-api-openapi.yml
- filename: tradestarinsider-com-signals-api-openapi.yml
  format: yaml
  label: TradeStar Insider Signals API
  slug: tradestarinsider-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-signals-api-openapi.yml
- filename: tradestarinsider-com-usaspending-api-openapi.yml
  format: yaml
  label: TradeStar Insider Usaspending API
  slug: tradestarinsider-com-usaspending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-usaspending-api-openapi.yml
- filename: tradestarinsider-com-verify-api-openapi.yml
  format: yaml
  label: TradeStar Insider Verify API
  slug: tradestarinsider-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-verify-api-openapi.yml
consequence_counts:
  read: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TradeStar Insider Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'TradeStar Insider exposes 17 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TradeStar Insider
provider_slug: tradestarinsider-com
slug: tradestarinsider-com-agentic-access
source_filename: tradestarinsider-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/tradestarinsider-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 17\n  by_consequence:\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/today\n  method: get\n  operationId: signalsToday\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/ticker/{ticker}\n  method: get\n  operationId:\
  \ signalsByTicker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/range\n  method: get\n  operationId: signalsByRange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/clusters\n  method: get\n  operationId: clusterBuys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/filing/{accession}\n  method: get\n  operationId: filingLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usaspending/recent\n  method: get\n  operationId: usaspendingRecent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/activist/recent\n  method: get\n  operationId: activistRecent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fund/changes\n  method: get\n  operationId: fundPositionChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/amendments/recent\n  method: get\n  operationId: insiderAmendmentsRecent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify\n  method: get\n  operationId: verifyInsiderPurchase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/signals/today\n  method:\
  \ get\n  operationId: publicSignalsToday\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/signals/clusters\n  method: get\n  operationId: publicClusterBuys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/verify\n  method: get\n  operationId: publicVerifyInsiderPurchase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/verify/13d\n  method: get\n  operationId: publicVerify13d\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/verify/8k\n  method: get\n  operationId: publicVerify8k\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/verify/13f\n  method: get\n  operationId: publicVerify13f\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tradestarinsider-com/agentic-access/tradestarinsider-com-agentic-access.yml
summary_line: 17 operations
tags:
- Finance
- Data
- SEC
- Insider Trading
---
