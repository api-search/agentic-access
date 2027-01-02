---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 18
api_specs:
- filename: alchemy-asyncapi.yml
  format: yaml
  label: Alchemy Node API (JSON-RPC)
  slug: node-rpc
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/alchemy/asyncapi/alchemy-asyncapi.yml
- filename: alchemy-transfers-api-openapi.yml
  format: yaml
  label: Alchemy Transfers API
  slug: transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alchemy/openapi/alchemy-transfers-api-openapi.yml
- filename: alchemy-paymaster-api-openapi.yml
  format: yaml
  label: Alchemy Paymaster API
  slug: alchemy-paymaster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alchemy/openapi/alchemy-paymaster-api-openapi.yml
- filename: alchemy-policies-api-openapi.yml
  format: yaml
  label: Alchemy Policies API
  slug: alchemy-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alchemy/openapi/alchemy-policies-api-openapi.yml
- filename: alchemy-token-balances-api-openapi.yml
  format: yaml
  label: Alchemy Token Balances API
  slug: alchemy-token-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alchemy/openapi/alchemy-token-balances-api-openapi.yml
- filename: alchemy-token-metadata-api-openapi.yml
  format: yaml
  label: Alchemy Token Metadata API
  slug: alchemy-token-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alchemy/openapi/alchemy-token-metadata-api-openapi.yml
- filename: alchemy-content-api-openapi.yml
  format: yaml
  label: Alchemy Content API
  slug: alchemy-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alchemy/openapi/alchemy-content-api-openapi.yml
- filename: alchemy-faucets-api-openapi.yml
  format: yaml
  label: Alchemy Faucets API
  slug: alchemy-faucets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alchemy/openapi/alchemy-faucets-api-openapi.yml
- filename: alchemy-site-api-openapi.yml
  format: yaml
  label: Alchemy Site API
  slug: alchemy-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alchemy/openapi/alchemy-site-api-openapi.yml
consequence_counts:
  physical: 1
  read: 18
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Alchemy Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/faucets/{faucetId}/send
operation_count: 23
overview: 'Alchemy exposes 23 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Alchemy
provider_slug: alchemy
slug: alchemy-agentic-access
source_filename: alchemy-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/alchemy-content-api-openapi.yml, openapi/alchemy-faucets-api-openapi.yml, openapi/alchemy-paymaster-api-openapi.yml,\n  openapi/alchemy-policies-api-openapi.yml, openapi/alchemy-site-api-openapi.yml, openapi/alchemy-token-balances-api-openapi.yml,\n  openapi/alchemy-token-metadata-api-openapi.yml, openapi/alchemy-transfers-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 18\n    acting: 5\n  by_consequence:\n    read: 18\n    physical: 1\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /index.md\n  method: get\n  operationId: getHomepageMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blog/{slug}.md\n  method: get\n  operationId: getBlogMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /overviews/{slug}.md\n  method: get\n  operationId: getOverviewsMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case-studies/{slug}.md\n  method: get\n  operationId: getCaseStudiesMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /support/{slug}.md\n  method: get\n  operationId: getSupportMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terms-conditions/{slug}.md\n\
  \  method: get\n  operationId: getTermsConditionsMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rpc/{slug}.md\n  method: get\n  operationId: getRpcMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: getLlmsFullTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId: getSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/faucets/{faucetId}/send\n  method: post\n  operationId: sendFaucetFunds\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/faucets/{faucetId}/status\n  method: get\n  operationId: getFaucetTransactionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sponsorUserOperation\n  method: post\n  operationId: sponsorUserOperation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gasManager/policy\n  method: get\n  operationId: listPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gasManager/policy\n  method: post\n  operationId: createPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gasManager/policy/{policyId}\n  method: get\n  operationId: getPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search/{locale}\n  method: get\n  operationId: getSiteSearchIndex\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ip\n  method: get\n  operationId: getClientIp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{unmatchedPath}\n  method: get\n  operationId: getUnmatchedApiPath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getTokenBalances\n  method: post\n  operationId: getTokenBalances\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /getTokenMetadata\n  method: post\n  operationId: getTokenMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: post\n  operationId: getAssetTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/alchemy/agentic-access/alchemy-agentic-access.yml
summary_line: 23 operations · 5 acting
tags:
- Web3
- Blockchain
- RPC
- NFT
- Indexing
- Account Abstraction
- Real-Time
- Ethereum
---
