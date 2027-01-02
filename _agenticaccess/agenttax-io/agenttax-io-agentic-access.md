---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 20
api_specs:
- filename: agenttax-io-api-keys-api-openapi.yml
  format: yaml
  label: AgentTax API Keys API
  slug: agenttax-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-api-keys-api-openapi.yml
- filename: agenttax-io-auth-api-openapi.yml
  format: yaml
  label: AgentTax Auth API
  slug: agenttax-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-auth-api-openapi.yml
- filename: agenttax-io-capital-gains-api-openapi.yml
  format: yaml
  label: AgentTax Capital Gains API
  slug: agenttax-io-capital-gains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-capital-gains-api-openapi.yml
- filename: agenttax-io-discovery-api-openapi.yml
  format: yaml
  label: AgentTax Discovery API
  slug: agenttax-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-discovery-api-openapi.yml
- filename: agenttax-io-export-api-openapi.yml
  format: yaml
  label: AgentTax Export API
  slug: agenttax-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-export-api-openapi.yml
- filename: agenttax-io-network-api-openapi.yml
  format: yaml
  label: AgentTax Network API
  slug: agenttax-io-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-network-api-openapi.yml
- filename: agenttax-io-nexus-api-openapi.yml
  format: yaml
  label: AgentTax Nexus API
  slug: agenttax-io-nexus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-nexus-api-openapi.yml
- filename: agenttax-io-onboarding-api-openapi.yml
  format: yaml
  label: AgentTax Onboarding API
  slug: agenttax-io-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-onboarding-api-openapi.yml
- filename: agenttax-io-partners-api-openapi.yml
  format: yaml
  label: AgentTax Partners API
  slug: agenttax-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-partners-api-openapi.yml
- filename: agenttax-io-pricing-api-openapi.yml
  format: yaml
  label: AgentTax Pricing API
  slug: agenttax-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-pricing-api-openapi.yml
- filename: agenttax-io-rates-api-openapi.yml
  format: yaml
  label: AgentTax Rates API
  slug: agenttax-io-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-rates-api-openapi.yml
- filename: agenttax-io-tax-calculation-api-openapi.yml
  format: yaml
  label: AgentTax Tax Calculation API
  slug: agenttax-io-tax-calculation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-tax-calculation-api-openapi.yml
- filename: agenttax-io-transactions-api-openapi.yml
  format: yaml
  label: AgentTax Transactions API
  slug: agenttax-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-transactions-api-openapi.yml
- filename: agenttax-io-usage-api-openapi.yml
  format: yaml
  label: AgentTax Usage API
  slug: agenttax-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-usage-api-openapi.yml
- filename: agenttax-io-verification-api-openapi.yml
  format: yaml
  label: AgentTax Verification API
  slug: agenttax-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-verification-api-openapi.yml
- filename: agenttax-io-wallets-api-openapi.yml
  format: yaml
  label: AgentTax Wallets API
  slug: agenttax-io-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-wallets-api-openapi.yml
consequence_counts:
  physical: 3
  read: 20
  safety-critical: 1
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: AgentTax Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/keys
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/partner/provision
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/trades
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/transactions/ingest
operation_count: 35
overview: 'AgentTax exposes 35 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 11 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AgentTax
provider_slug: agenttax-io
slug: agenttax-io-agentic-access
source_filename: agenttax-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/agenttax-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 20\n    acting: 15\n  by_consequence:\n    read: 20\n    physical: 3\n    write: 11\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/calculate\n  method: post\n  operationId: calculateTax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/trades\n  method: post\n  operationId: logTrade\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/trades\n  method: get\n  operationId: listTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nexus\n  method: post\n  operationId: configureNexus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/signup\n  method: post\n  operationId: signup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/login\n  method: post\n  operationId: login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/logout\n  method: post\n  operationId: logout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/me\n  method: get\n  operationId: me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/agents\n\
  \  method: post\n  operationId: createAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transactions/ingest\n  method: post\n  operationId: ingestTransactions\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transactions\n  method: get\n  operationId: listTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/network\n  method:\
  \ post\n  operationId: createOrUpdateNetworkProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/network\n  method: get\n  operationId: getNetworkProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/network-directory\n  method: get\n  operationId: browseNetworkDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/wallets\n  method: post\n  operationId: linkWallet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/wallets\n  method: get\n  operationId: listWallets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/wallets\n  method: delete\n  operationId: unlinkWallet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/onboarding\n  method: get\n  operationId: getOnboardingGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify\n  method: post\n  operationId: verifyRates\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rates\n  method: get\n  operationId: listStateRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rates/local\n  method: get\n  operationId: lookupLocalRate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rates/capital-gains\n  method: get\n  operationId: listCapitalGainsRates\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/blog\n  method: get\n  operationId: listOrGetBlogArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents\n  method: get\n  operationId: getAgentsGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/1099-da\n  method: get\n  operationId: exportForm1099Da\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/partner/provision\n  method: post\n  operationId:\
  \ partnerProvision\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/partner/usage\n  method: get\n  operationId: partnerUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/partner/revshare\n  method: get\n  operationId: partnerRevshare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/partner/webhook\n  method: post\n  operationId: partnerInboundWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/openapi.json\n  method: get\n  operationId: openapiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/agenttax-io/agentic-access/agenttax-io-agentic-access.yml
summary_line: 35 operations · 15 acting · 1 human-in-the-loop
tags:
- Company
- Tax
- Sales Tax
- Capital Gains
- AI Agents
- Agentic Commerce
- x402
- MCP
- Payments
- Compliance
---
