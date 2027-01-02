---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 39
api_specs:
- filename: stevesignals-com-copy-api-openapi.yml
  format: yaml
  label: Steve Signals Copy API
  slug: stevesignals-com-copy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stevesignals-com/openapi/stevesignals-com-copy-api-openapi.yml
- filename: stevesignals-com-events-api-openapi.yml
  format: yaml
  label: Steve Signals Events API
  slug: stevesignals-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stevesignals-com/openapi/stevesignals-com-events-api-openapi.yml
- filename: stevesignals-com-execute-api-openapi.yml
  format: yaml
  label: Steve Signals Execute API
  slug: stevesignals-com-execute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stevesignals-com/openapi/stevesignals-com-execute-api-openapi.yml
- filename: stevesignals-com-guard-api-openapi.yml
  format: yaml
  label: Steve Signals Guard API
  slug: stevesignals-com-guard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stevesignals-com/openapi/stevesignals-com-guard-api-openapi.yml
- filename: stevesignals-com-market-api-openapi.yml
  format: yaml
  label: Steve Signals Market API
  slug: stevesignals-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stevesignals-com/openapi/stevesignals-com-market-api-openapi.yml
- filename: stevesignals-com-robinhood-api-openapi.yml
  format: yaml
  label: Steve Signals Robinhood API
  slug: stevesignals-com-robinhood-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stevesignals-com/openapi/stevesignals-com-robinhood-api-openapi.yml
- filename: stevesignals-com-score-api-openapi.yml
  format: yaml
  label: Steve Signals Score API
  slug: stevesignals-com-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stevesignals-com/openapi/stevesignals-com-score-api-openapi.yml
- filename: stevesignals-com-signals-api-openapi.yml
  format: yaml
  label: Steve Signals Signals API
  slug: stevesignals-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stevesignals-com/openapi/stevesignals-com-signals-api-openapi.yml
- filename: stevesignals-com-solana-api-openapi.yml
  format: yaml
  label: Steve Signals Solana API
  slug: stevesignals-com-solana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stevesignals-com/openapi/stevesignals-com-solana-api-openapi.yml
- filename: stevesignals-com-statistics-api-openapi.yml
  format: yaml
  label: Steve Signals Statistics API
  slug: stevesignals-com-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stevesignals-com/openapi/stevesignals-com-statistics-api-openapi.yml
- filename: stevesignals-com-subscription-api-openapi.yml
  format: yaml
  label: Steve Signals Subscription API
  slug: stevesignals-com-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stevesignals-com/openapi/stevesignals-com-subscription-api-openapi.yml
- filename: stevesignals-com-verify-api-openapi.yml
  format: yaml
  label: Steve Signals Verify API
  slug: stevesignals-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stevesignals-com/openapi/stevesignals-com-verify-api-openapi.yml
consequence_counts:
  physical: 1
  read: 39
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Steve Signals Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/redeem
operation_count: 43
overview: 'Steve Signals exposes 43 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 39 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Steve Signals
provider_slug: stevesignals-com
slug: stevesignals-com-agentic-access
source_filename: stevesignals-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/stevesignals-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    connected: 39\n    acting: 4\n  by_consequence:\n    read: 39\n    physical: 1\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/stats\n  method: get\n  operationId: _usage_stats_v1_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/traps\n  method: get\n  operationId: _recent_traps_v1_traps_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /trust/{token}\n  method: get\n  operationId: getTokenTrust\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-trust/{token}\n  method: get\n  operationId: getAgentTokenReputation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals/active\n  method: get\n  operationId: getActiveSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signal/{coin}\n  method: get\n  operationId: getSignalForCoin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/summary\n  method: get\n  operationId: getMarketSummary\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals/stats\n  method: get\n  operationId: getTradingStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals/closed\n  method: get\n  operationId: getClosedTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment/info\n  method: get\n  operationId: getPaymentInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: guard_health_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/flow/{token}\n  method:\
  \ get\n  operationId: getFlowInflection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/impersonation/{token}\n  method: get\n  operationId: getImpersonationCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exit/{token}\n  method: get\n  operationId: getExitCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/timing/{token}\n  method: get\n  operationId: getTimingSignal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exhaustion/{token}\n  method: get\n  operationId: getExhaustion\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/absorption/{token}\n  method: get\n  operationId: getAbsorption\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/demand/{token}\n  method: get\n  operationId: getDemandAcceleration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coil/{token}\n  method: get\n  operationId: getCoil\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/whale/{token}\n  method: get\n  operationId: getWhaleIntel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/xray/{token}\n  method: get\n\
  \  operationId: getTokenXray\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verdict/{token}\n  method: get\n  operationId: getVerdict\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watchlist\n  method: get\n  operationId: getWatchlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/narrative\n  method: get\n  operationId: getNarrativeHeat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social/{token}\n  method: get\n  operationId: getSocialDivergence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conviction/{token}\n  method: get\n  operationId: getConviction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/regime\n  method: get\n  operationId: getRegime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check/{mint}\n  method: get\n  operationId: checkMintSafety\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robinhood/honeypot/{token}\n  method: get\n  operationId: checkRobinhoodHoneypot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/x402/robinhood/honeypot/{token}\n  method: get\n\
  \  operationId: x402RobinhoodHoneypot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/redeem\n  method: post\n  operationId: redeemPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feed\n  method: get\n  operationId: guard_feed_v1_feed_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: getEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/subscribe\n  method: post\n  operationId: subscribeEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/score/{mint}\n  method: get\n  operationId: scoreMint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify\n  method: post\n  operationId: verifyClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/swap\n  method: post\n  operationId: buildSwap\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/copy-signals\n  method: get\n  operationId: copySignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pricing\n  method: get\n  operationId: guard_pricing_v1_pricing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vetted\n  method: get\n  operationId: get_vetted_v1_vetted_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/track-record\n  method: get\n  operationId: guard_track_v1_track_record_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /score_rh\n  method: get\n  operationId: scoreRobinhood\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /score_sol\n  method: get\n  operationId: scoreSolana\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/stevesignals-com/agentic-access/stevesignals-com-agentic-access.yml
summary_line: 43 operations · 4 acting
tags:
- Finance
- Blockchain
- Cryptocurrency
- Trading
- Intelligence
---
