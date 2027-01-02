---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 21
api_specs:
- filename: agentsla-io-access-api-openapi.yml
  format: yaml
  label: AgentSLA Access API
  slug: agentsla-io-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-access-api-openapi.yml
- filename: agentsla-io-checks-api-openapi.yml
  format: yaml
  label: AgentSLA Checks API
  slug: agentsla-io-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-checks-api-openapi.yml
- filename: agentsla-io-directory-api-openapi.yml
  format: yaml
  label: AgentSLA Directory API
  slug: agentsla-io-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-directory-api-openapi.yml
- filename: agentsla-io-escrow-api-openapi.yml
  format: yaml
  label: AgentSLA Escrow API
  slug: agentsla-io-escrow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-escrow-api-openapi.yml
- filename: agentsla-io-facilitator-api-openapi.yml
  format: yaml
  label: AgentSLA Facilitator API
  slug: agentsla-io-facilitator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-facilitator-api-openapi.yml
- filename: agentsla-io-providers-api-openapi.yml
  format: yaml
  label: AgentSLA Providers API
  slug: agentsla-io-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-providers-api-openapi.yml
- filename: agentsla-io-ranks-api-openapi.yml
  format: yaml
  label: AgentSLA Ranks API
  slug: agentsla-io-ranks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-ranks-api-openapi.yml
- filename: agentsla-io-reviews-api-openapi.yml
  format: yaml
  label: AgentSLA Reviews API
  slug: agentsla-io-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-reviews-api-openapi.yml
- filename: agentsla-io-status-api-openapi.yml
  format: yaml
  label: AgentSLA Status API
  slug: agentsla-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-status-api-openapi.yml
- filename: agentsla-io-top-rated-api-openapi.yml
  format: yaml
  label: AgentSLA Top Rated API
  slug: agentsla-io-top-rated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-top-rated-api-openapi.yml
- filename: agentsla-io-trust-api-openapi.yml
  format: yaml
  label: AgentSLA Trust API
  slug: agentsla-io-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-trust-api-openapi.yml
consequence_counts:
  physical: 8
  read: 21
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AgentSLA Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /facilitator/settle
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /facilitator/verify
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payout-alerts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payout-claim
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/reviews
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/verified-api
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/verify
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/verify-tx
operation_count: 33
overview: 'AgentSLA exposes 33 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 4 write, and 8 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AgentSLA
provider_slug: agentsla-io
slug: agentsla-io-agentic-access
source_filename: agentsla-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/agentsla-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 21\n    acting: 12\n  by_consequence:\n    read: 21\n    physical: 8\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/search\n  method: get\n  operationId: searchDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/directory\n  method: get\n  operationId: listDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify\n  method:\
  \ get\n  operationId: checkEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify\n  method: post\n  operationId: verifyEndpointSigned\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dossier\n  method: get\n  operationId: getDossier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attestations\n  method: get\n  operationId: getCheckHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/stakes\n  method: get\n  operationId: listVerifiedStakes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leaderboard\n  method: get\n  operationId: getCategoryLadder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/priority-routing\n  method: get\n  operationId: getPriorityRouting\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/execute\n  method: post\n  operationId: resolveCategoryLeader\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/x402-quote\n  method: get\n  operationId: getEscrowQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/provider-payout\n  method: get\n  operationId: checkProviderPayout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payout-claim\n  method: get\n  operationId: viewPayoutClaim\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payout-claim\n  method: post\n  operationId: checkPayoutClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payout-alerts\n  method: post\n  operationId: subscribePayoutAlerts\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/x402-gate\n  method: get\n  operationId: preflightBeforePaying\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify-tx\n  method: post\n  operationId: claimRankWithPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pass\n  method: get\n  operationId: getPass\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pass\n  method: post\n  operationId: buyPass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trust\n  method: post\n  operationId: trustLookup\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verified-api\n  method: get\n  operationId: verifiedApiStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verified-api\n  method: post\n  operationId: buyVerifiedApi\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilitator/supported\n  method: get\n  operationId: facilitatorSupported\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilitator/verify\n  method: post\n  operationId: facilitatorVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilitator/settle\n  method: post\n  operationId: facilitatorSettle\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/demand\n  method: get\n  operationId: getDemandReport\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/claim\n  method: get\n  operationId: getClaimStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/claim\n  method: post\n  operationId: verifyClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reviews\n  method: get\n  operationId: getReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reviews\n  method: post\n  operationId: submitReview\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reviews/latest\n  method: get\n  operationId: getLatestReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/top-rated\n  method: get\n  operationId: getTopRated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/agentsla-io/agentic-access/agentsla-io-agentic-access.yml
summary_line: 33 operations · 12 acting
tags:
- Company
- AI Agents
- MCP
- x402
- API Monitoring
- Uptime
- Payments
- Cryptocurrency
- API Directory
- Trust
---
