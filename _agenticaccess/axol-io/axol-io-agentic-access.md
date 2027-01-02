---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 15
api_specs:
- filename: axol-io-capabilities-api-openapi.yml
  format: yaml
  label: Axol Capabilities API
  slug: axol-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-capabilities-api-openapi.yml
- filename: axol-io-intents-api-openapi.yml
  format: yaml
  label: Axol Intents API
  slug: axol-io-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-intents-api-openapi.yml
- filename: axol-io-keys-api-openapi.yml
  format: yaml
  label: Axol Keys API
  slug: axol-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-keys-api-openapi.yml
- filename: axol-io-prices-api-openapi.yml
  format: yaml
  label: Axol Prices API
  slug: axol-io-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-prices-api-openapi.yml
- filename: axol-io-referrals-api-openapi.yml
  format: yaml
  label: Axol Referrals API
  slug: axol-io-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-referrals-api-openapi.yml
- filename: axol-io-settlements-api-openapi.yml
  format: yaml
  label: Axol Settlements API
  slug: axol-io-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-settlements-api-openapi.yml
- filename: axol-io-shielded-api-openapi.yml
  format: yaml
  label: Axol Shielded API
  slug: axol-io-shielded-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-shielded-api-openapi.yml
- filename: axol-io-solver-api-openapi.yml
  format: yaml
  label: Axol Solver API
  slug: axol-io-solver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-solver-api-openapi.yml
- filename: axol-io-stealth-api-openapi.yml
  format: yaml
  label: Axol Stealth API
  slug: axol-io-stealth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-stealth-api-openapi.yml
consequence_counts:
  read: 15
  safety-critical: 2
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Axol Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/shielded/recipients/{bindingId}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/user/high-fee-acknowledgement
operation_count: 24
overview: 'Axol exposes 24 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 7 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Axol
provider_slug: axol-io
slug: axol-io-agentic-access
source_filename: axol-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/axol-io-xochi-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    acting: 9\n    connected: 15\n  by_consequence:\n    safety-critical: 2\n    write: 7\n    read: 15\n  human_in_the_loop_required: 2\noperations:\n- path: /api/user/high-fee-acknowledgement\n  method: delete\n  operationId: resetHighFeeAcknowledgement\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/intent/quote\n\
  \  method: post\n  operationId: quoteIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/intent/execute\n  method: post\n  operationId: executeIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/intent/history\n  method: get\n  operationId: getIntentHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/intent/{id}\n  method: get\n  operationId: getIntent\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/intent/{id}/status\n  method: get\n  operationId: getIntentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stealth/meta-address\n  method: get\n  operationId: getStealthMetaAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stealth/claim/prepare\n  method: post\n  operationId: claimStealthPrepare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/stealth/claim/submit\n  method: post\n  operationId:\
  \ claimStealthSubmit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/settlement\n  method: get\n  operationId: getSettlements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/prices\n  method: get\n  operationId: getPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/prices/history\n  method: get\n  operationId: getPriceHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/capabilities\n  method: get\n  operationId:\
  \ getCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/chains\n  method: get\n  operationId: getChainsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/solver/stats\n  method: get\n  operationId: getSolverStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/publishable-key\n  method: get\n  operationId: getPublishableKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/shielded/recipients/challenge\n  method: post\n  operationId: createShieldedRecipientChallenge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/shielded/recipients\n  method: post\n  operationId: enrollShieldedRecipient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/shielded/recipients/passkey-address\n  method: post\n  operationId: lookupShieldedPasskeyAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/shielded/recipients/{bindingId}\n  method: get\n  operationId: getShieldedRecipient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/shielded/recipients/{bindingId}/revoke\n  method: post\n  operationId: revokeShieldedRecipient\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/shielded/recipients/{bindingId}/fee-sponsorship\n  method: post\n  operationId: requestShieldedFeeSponsorship\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/referrals/earnings\n  method: get\n  operationId: getReferralEarnings\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/referrals/binding\n  method: get\n  operationId: getReferralBinding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/axol-io/agentic-access/axol-io-agentic-access.yml
summary_line: 24 operations · 9 acting · 2 human-in-the-loop
tags:
- Company
- Agentic Commerce
- Payments
- Blockchain
- MCP
- Elixir
- Open Source
- Zero Knowledge
---
