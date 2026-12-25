---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 12
api_specs:
- filename: nu-link-io-advertisers-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Advertisers API
  slug: nu-link-io-advertisers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-advertisers-api-openapi.yml
- filename: nu-link-io-brands-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Brands API
  slug: nu-link-io-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-brands-api-openapi.yml
- filename: nu-link-io-catalog-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Catalog API
  slug: nu-link-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-catalog-api-openapi.yml
- filename: nu-link-io-channels-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Channels API
  slug: nu-link-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-channels-api-openapi.yml
- filename: nu-link-io-direct-brands-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Direct Brands API
  slug: nu-link-io-direct-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-direct-brands-api-openapi.yml
- filename: nu-link-io-links-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Links API
  slug: nu-link-io-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-links-api-openapi.yml
- filename: nu-link-io-oauth-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network OAuth API
  slug: nu-link-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-oauth-api-openapi.yml
- filename: nu-link-io-registrations-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Registrations API
  slug: nu-link-io-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-registrations-api-openapi.yml
- filename: nu-link-io-transactions-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Transactions API
  slug: nu-link-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-transactions-api-openapi.yml
- filename: nu-link-io-well-known-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network .well Known API
  slug: nu-link-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-well-known-api-openapi.yml
consequence_counts:
  read: 12
  safety-critical: 1
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Nulink Affiliate Network Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/revoke
operation_count: 21
overview: 'Nulink Affiliate Network exposes 21 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 8 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nulink Affiliate Network
provider_slug: nu-link-io
slug: nu-link-io-agentic-access
source_filename: nu-link-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/nu-link-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 12\n    acting: 9\n  by_consequence:\n    read: 12\n    write: 8\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/catalog/check\n  method: get\n  operationId: checkCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/registrations\n  method: post\n  operationId: createRegistration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/registrations/{id}\n  method: get\n  operationId: getRegistrationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/advertisers\n  method: get\n  operationId: listAdvertisers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transactions\n  method: get\n  operationId: listTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/channels\n  method: get\n  operationId: listChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/links\n  method: post\n  operationId: createLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: getOAuthProtectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: getOAuthAuthorizationServerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/register\n  method: post\n  operationId: registerOAuthClient\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/token\n  method: post\n  operationId: exchangeOAuthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/revoke\n  method: post\n  operationId: revokeOAuthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/direct-brands\n\
  \  method: get\n  operationId: listDirectBrands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/direct-brands/{programId}/apply\n  method: post\n  operationId: applyToDirectBrand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/direct-brands/partnerships\n  method: get\n  operationId: listDirectBrandPartnerships\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brands/overview\n  method: get\n  operationId: getBrandOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /v1/brands/partnerships\n  method: get\n  operationId: listBrandPartnershipsPublic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brands/partnerships/{id}/review\n  method: post\n  operationId: reviewBrandPartnershipPublic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brands/conversions\n  method: get\n  operationId: listBrandConversionsPublic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brands/conversions/{id}\n  method: patch\n  operationId: modifyBrandConversionPublic\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brands/promo-codes\n  method: post\n  operationId: createBrandPromoCodePublic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nu-link-io/agentic-access/nu-link-io-agentic-access.yml
summary_line: 21 operations · 9 acting · 1 human-in-the-loop
tags:
- Company
- Affiliate Marketing
- Advertising
- Publishers
- Link Tracking
- Commissions
- MCP
- Model Context Protocol
- AI Agents
- eCommerce
---
