---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 15
api_specs:
- filename: coinlist-kyc-api-openapi.yml
  format: yaml
  label: CoinList KYC API
  slug: coinlist-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-kyc-api-openapi.yml
- filename: coinlist-offers-api-openapi.yml
  format: yaml
  label: CoinList Offers API
  slug: coinlist-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-offers-api-openapi.yml
- filename: coinlist-participations-api-openapi.yml
  format: yaml
  label: CoinList Participations API
  slug: coinlist-participations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-participations-api-openapi.yml
- filename: coinlist-pii-api-openapi.yml
  format: yaml
  label: CoinList Pii API
  slug: coinlist-pii-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-pii-api-openapi.yml
- filename: coinlist-requirements-api-openapi.yml
  format: yaml
  label: CoinList Requirements API
  slug: coinlist-requirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-requirements-api-openapi.yml
- filename: coinlist-swap-api-openapi.yml
  format: yaml
  label: CoinList Swap API
  slug: coinlist-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-swap-api-openapi.yml
- filename: coinlist-token-api-openapi.yml
  format: yaml
  label: CoinList Token API
  slug: coinlist-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-token-api-openapi.yml
- filename: coinlist-wallet-api-openapi.yml
  format: yaml
  label: CoinList Wallet API
  slug: coinlist-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-wallet-api-openapi.yml
- filename: coinlist-wallet-ownership-api-openapi.yml
  format: yaml
  label: CoinList Wallet Ownership API
  slug: coinlist-wallet-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-wallet-ownership-api-openapi.yml
- filename: coinlist-oauth-api-openapi.yml
  format: yaml
  label: CoinList O Auth API
  slug: coinlist-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-oauth-api-openapi.yml
- filename: coinlist-ondo-api-openapi.yml
  format: yaml
  label: CoinList Ondo API
  slug: coinlist-ondo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-ondo-api-openapi.yml
- filename: coinlist-document-submissions-api-openapi.yml
  format: yaml
  label: CoinList document submissions API
  slug: coinlist-document-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinlist/openapi/coinlist-document-submissions-api-openapi.yml
consequence_counts:
  read: 15
  safety-critical: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: CoinList Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/revoke
operation_count: 25
overview: 'CoinList exposes 25 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 9 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CoinList
provider_slug: coinlist
slug: coinlist-agentic-access
source_filename: coinlist-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/coinlist-document-submissions-api-openapi.yml, openapi/coinlist-kyc-api-openapi.yml,\n  openapi/coinlist-oauth-api-openapi.yml, openapi/coinlist-offers-api-openapi.yml, openapi/coinlist-ondo-api-openapi.yml,\n  openapi/coinlist-participations-api-openapi.yml, openapi/coinlist-pii-api-openapi.yml, openapi/coinlist-requirements-api-openapi.yml,\n  openapi/coinlist-swap-api-openapi.yml, openapi/coinlist-token-api-openapi.yml, openapi/coinlist-wallet-api-openapi.yml,\n  openapi/coinlist-wallet-ownership-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    acting: 10\n    connected: 15\n  by_consequence:\n    write: 9\n    safety-critical: 1\n    read:\
  \ 15\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/documents/{document_type}/submission\n  method: post\n  operationId: createDocumentSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/kyc-token\n  method: post\n  operationId: createKycToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/introspect\n  method: post\n  operationId: FrontlineAPIWeb.Oauth.IntrospectController.OpenApiSpec.introspect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/revoke\n  method: post\n  operationId: FrontlineAPIWeb.Oauth.RevokeController.OpenApiSpec.revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /oauth/token\n  method: post\n  operationId: FrontlineAPIWeb.Oauth.TokenController.OpenApiSpec.token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /v1/offers\n  method: get\n  operationId: listPartnerOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/offers/{id}\n  method: get\n  operationId: getPartnerOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/offers/{offer_id}/allow-wallet\n  method: post\n  operationId: allowWallet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/offers/{offer_id}/submit-addresses\n  method: post\n  operationId: createOfferOptionAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ondo/swap/quote\n  method: get\n  operationId: getOndoSwapQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ondo/swap/trading-status\n  method: get\n  operationId: getOndoSwapTradingStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ondo/swap/transaction\n  method: post\n  operationId: createOndoSwapTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/participations\n  method: get\n  operationId: listPartnerParticipations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/participations\n  method: post\n  operationId: createPartnerParticipation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/participations/{id}\n  method: get\n  operationId: getPartnerParticipation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pii\n  method: get\n  operationId: getPii\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/offers/{offer_id}/requirements\n  method: get\n  operationId: listOfferRequirements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/offers/{offer_id}/requirements/statuses\n  method: get\n  operationId: listOfferRequirementStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/swap/output-token\n  method: get\n  operationId: getSwapOutputToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/swap/preview\n  method: get\n  operationId: getSwapPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/swap/status\n\
  \  method: get\n  operationId: getSwapStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/token/allowance\n  method: get\n  operationId: getTokenAllowance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/token/balance\n  method: get\n  operationId: getTokenBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallet/authorized\n  method: get\n  operationId: getWalletAuthorized\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallet-ownership\n  method: post\n  operationId: createWalletOwnershipChallenge\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/coinlist/agentic-access/coinlist-agentic-access.yml
summary_line: 25 operations · 10 acting · 1 human-in-the-loop
tags:
- Company
- Fintech
- Cryptocurrency
- Token Sales
- Tokenized Equities
- KYC
- OAuth
- Blockchain
- Digital Assets
- Embedded Finance
- Authentication
---
