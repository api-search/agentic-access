---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 6
api_specs:
- filename: ogfetch-dev-account-api-openapi.yml
  format: yaml
  label: ogfetch Account API
  slug: ogfetch-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-account-api-openapi.yml
- filename: ogfetch-dev-checkout-api-openapi.yml
  format: yaml
  label: ogfetch Checkout API
  slug: ogfetch-dev-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-checkout-api-openapi.yml
- filename: ogfetch-dev-fetch-api-openapi.yml
  format: yaml
  label: ogfetch Fetch API
  slug: ogfetch-dev-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-fetch-api-openapi.yml
- filename: ogfetch-dev-pricing-api-openapi.yml
  format: yaml
  label: ogfetch Pricing API
  slug: ogfetch-dev-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-pricing-api-openapi.yml
- filename: ogfetch-dev-signup-api-openapi.yml
  format: yaml
  label: ogfetch Signup API
  slug: ogfetch-dev-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-signup-api-openapi.yml
- filename: ogfetch-dev-top-up-api-openapi.yml
  format: yaml
  label: ogfetch Top Up API
  slug: ogfetch-dev-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-top-up-api-openapi.yml
consequence_counts:
  physical: 1
  read: 6
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ogfetch Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checkout
operation_count: 9
overview: 'ogfetch exposes 9 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ogfetch
provider_slug: ogfetch-dev
slug: ogfetch-dev-agentic-access
source_filename: ogfetch-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/ogfetch-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 6\n    acting: 3\n  by_consequence:\n    read: 6\n    write: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/fetch\n  method: get\n  operationId: fetchUrlMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signup\n  method: post\n  operationId: createAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkout\n  method: post\n  operationId: buyCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/topup/solana\n  method: post\n  operationId: quoteUsdcSolana\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/topup/solana/{reference}\n  method: get\n  operationId: getUsdcPaymentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/topup/solana/{reference}/tx\n  method: get\n  operationId: solanaPayLabel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/topup/solana/{reference}/tx\n  method: post\n  operationId: solanaPayTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ogfetch-dev/agentic-access/ogfetch-dev-agentic-access.yml
summary_line: 9 operations · 3 acting
tags:
- Company
- URL Metadata
- Open Graph
- Link Previews
- Web Scraping
- SEO
- AI Agents
- MCP
---
