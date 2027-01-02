---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 16
api_specs:
- filename: zornado-cash-direct-api-openapi.yml
  format: yaml
  label: Zornado Direct API
  slug: zornado-cash-direct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-direct-api-openapi.yml
- filename: zornado-cash-policy-api-openapi.yml
  format: yaml
  label: Zornado Policy API
  slug: zornado-cash-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-policy-api-openapi.yml
- filename: zornado-cash-quotes-api-openapi.yml
  format: yaml
  label: Zornado Quotes API
  slug: zornado-cash-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-quotes-api-openapi.yml
- filename: zornado-cash-rates-xml-api-openapi.yml
  format: yaml
  label: Zornado Rates.xml API
  slug: zornado-cash-rates-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-rates-xml-api-openapi.yml
- filename: zornado-cash-route-api-openapi.yml
  format: yaml
  label: Zornado Route API
  slug: zornado-cash-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-route-api-openapi.yml
- filename: zornado-cash-well-known-api-openapi.yml
  format: yaml
  label: Zornado .well Known API
  slug: zornado-cash-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-well-known-api-openapi.yml
consequence_counts:
  physical: 7
  read: 16
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Zornado Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/direct/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/route/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/route/orders/{routeId}/compensation/accept
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/route/orders/{routeId}/compensation/quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/route/quotes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/route/referrals/{code}/withdrawals
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/route/referrals/{code}/withdrawals/{withdrawalId}/cancel
operation_count: 24
overview: 'Zornado exposes 24 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 1 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Zornado
provider_slug: zornado-cash
slug: zornado-cash-agentic-access
source_filename: zornado-cash-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/zornado-cash-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 16\n    acting: 8\n  by_consequence:\n    read: 16\n    physical: 7\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /.well-known/nkip01.json\n  method: get\n  operationId: getNkip01Manifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /policy/nkip01-v2.txt\n  method: get\n  operationId: getNkip01PolicyV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /policy/nkip01-v1.txt\n  method: get\n  operationId: getNkip01Policy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rates.xml\n  method: get\n  operationId: getRatesXml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/direct/catalog\n  method: get\n  operationId: getDirectCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quotes\n  method: post\n  operationId: getProviderQuotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/direct/orders\n  method: post\n  operationId: createDirectOrder\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/direct/orders/{providerId}/{orderId}\n  method: get\n  operationId: getDirectOrderStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/route/status\n  method: get\n  operationId: discoverSwaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/route/estimate\n  method: get\n  operationId: estimateSwap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/route/estimate\n\
  \  method: post\n  operationId: estimateSwapPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/route/quotes\n  method: post\n  operationId: quoteSwap\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/route/orders\n  method: post\n  operationId: acceptSwap\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/route/orders/{routeId}\n  method: get\n  operationId: trackSwap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/route/orders/{routeId}/receipt\n  method: get\n  operationId: getReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/route/referrals\n  method: get\n  operationId: referralProgram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/route/referrals\n  method: post\n  operationId: openReferralAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /api/v1/route/referrals/{code}\n  method: get\n  operationId: getReferralBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/route/referrals/{code}/withdrawals\n  method: get\n  operationId: listReferralWithdrawals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/route/referrals/{code}/withdrawals\n  method: post\n  operationId: requestReferralWithdrawal\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/route/referrals/{code}/withdrawals/{withdrawalId}\n\
  \  method: get\n  operationId: getReferralWithdrawal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/route/referrals/{code}/withdrawals/{withdrawalId}/cancel\n  method: post\n  operationId: cancelReferralWithdrawal\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/route/orders/{routeId}/compensation/quote\n  method: post\n  operationId: quoteCompensation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/route/orders/{routeId}/compensation/accept\n  method: post\n  operationId: acceptCompensation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/zornado-cash/agentic-access/zornado-cash-agentic-access.yml
summary_line: 24 operations · 8 acting
tags:
- Company
- Cryptocurrency
- Swap
- Monero
- Zcash
- Privacy
- MCP
- Agents
---
