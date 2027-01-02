---
acting_count: 0
action_class_counts:
  connected: 21
api_specs:
- filename: mypropguard-io-datasets-api-openapi.yml
  format: yaml
  label: MyPropEdge Datasets API
  slug: mypropguard-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mypropguard-io/openapi/mypropguard-io-datasets-api-openapi.yml
consequence_counts:
  read: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MyPropEdge Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'MyPropEdge exposes 21 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MyPropEdge
provider_slug: mypropguard-io
slug: mypropguard-io-agentic-access
source_filename: mypropguard-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/mypropguard-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 21\n  by_consequence:\n    read: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /research/prop-firm-rules-statistics.json\n  method: get\n  operationId: getPropFirmRulesStatisticsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /research/prop-firm-rules-statistics.csv\n  method: get\n  operationId: getPropFirmRulesStatisticsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /research/prop-firm-rules-profiles.csv\n  method: get\n  operationId: getPropFirmRulesProfilesCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prop-firm-pass-rates.json\n  method: get\n  operationId: getPropFirmPassRatesJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prop-firm-pass-rates.csv\n  method: get\n  operationId: getPropFirmPassRatesCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prop-firms-that-refund-challenge-fees.json\n  method: get\n  operationId: getPropFirmsThatRefundChallengeFeesJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /prop-firms-that-refund-challenge-fees.csv\n  method: get\n  operationId: getPropFirmsThatRefundChallengeFeesCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instant-funding-prop-firms.json\n  method: get\n  operationId: getInstantFundingPropFirmsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instant-funding-prop-firms.csv\n  method: get\n  operationId: getInstantFundingPropFirmsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /high-profit-split-prop-firms.json\n  method: get\n  operationId: getHighProfitSplitPropFirmsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /high-profit-split-prop-firms.csv\n  method: get\n  operationId: getHighProfitSplitPropFirmsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fast-payout-prop-firms.json\n  method: get\n  operationId: getFastPayoutPropFirmsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fast-payout-prop-firms.csv\n  method: get\n  operationId: getFastPayoutPropFirmsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trailing-drawdown-prop-firms.json\n  method: get\n  operationId: getTrailingDrawdownPropFirmsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /trailing-drawdown-prop-firms.csv\n  method: get\n  operationId: getTrailingDrawdownPropFirmsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prop-firm-consistency-rules.json\n  method: get\n  operationId: getPropFirmConsistencyRulesJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prop-firm-consistency-rules.csv\n  method: get\n  operationId: getPropFirmConsistencyRulesCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prop-firms-no-minimum-trading-days.json\n  method: get\n  operationId: getPropFirmsNoMinimumTradingDaysJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /prop-firms-no-minimum-trading-days.csv\n  method: get\n  operationId: getPropFirmsNoMinimumTradingDaysCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prop-firm-daily-loss-reset-times.json\n  method: get\n  operationId: getPropFirmDailyLossResetTimesJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prop-firm-daily-loss-reset-times.csv\n  method: get\n  operationId: getPropFirmDailyLossResetTimesCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mypropguard-io/agentic-access/mypropguard-io-agentic-access.yml
summary_line: 21 operations
tags:
- Company
- Finance
- Prop Firm
- Research
- Artificial Intelligence
- Trading
---
