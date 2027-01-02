---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 25
api_specs:
- filename: theblueprint-xyz-autopilot-api-openapi.yml
  format: yaml
  label: Blueprint Autopilot API
  slug: theblueprint-xyz-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-autopilot-api-openapi.yml
- filename: theblueprint-xyz-intelligence-api-openapi.yml
  format: yaml
  label: Blueprint Intelligence API
  slug: theblueprint-xyz-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-intelligence-api-openapi.yml
- filename: theblueprint-xyz-platform-api-openapi.yml
  format: yaml
  label: Blueprint Platform API
  slug: theblueprint-xyz-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-platform-api-openapi.yml
- filename: theblueprint-xyz-staking-api-openapi.yml
  format: yaml
  label: Blueprint Staking API
  slug: theblueprint-xyz-staking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-staking-api-openapi.yml
- filename: theblueprint-xyz-support-api-openapi.yml
  format: yaml
  label: Blueprint Support API
  slug: theblueprint-xyz-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-support-api-openapi.yml
- filename: theblueprint-xyz-utility-api-openapi.yml
  format: yaml
  label: Blueprint Utility API
  slug: theblueprint-xyz-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-utility-api-openapi.yml
- filename: theblueprint-xyz-validator-api-openapi.yml
  format: yaml
  label: Blueprint Validator API
  slug: theblueprint-xyz-validator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-validator-api-openapi.yml
- filename: theblueprint-xyz-verification-api-openapi.yml
  format: yaml
  label: Blueprint Verification API
  slug: theblueprint-xyz-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-verification-api-openapi.yml
- filename: theblueprint-xyz-wallet-api-openapi.yml
  format: yaml
  label: Blueprint Wallet API
  slug: theblueprint-xyz-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-wallet-api-openapi.yml
- filename: theblueprint-xyz-webhooks-api-openapi.yml
  format: yaml
  label: Blueprint Webhooks API
  slug: theblueprint-xyz-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 25
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Blueprint Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/withdraw/transaction
operation_count: 39
overview: 'Blueprint exposes 39 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 12 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Blueprint
provider_slug: theblueprint-xyz
slug: theblueprint-xyz-agentic-access
source_filename: theblueprint-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/theblueprint-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    connected: 25\n    acting: 14\n  by_consequence:\n    read: 25\n    write: 12\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/wallet/generate\n  method: post\n  operationId: generateWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/wallet/balance/{walletAddress}\n  method: get\n  operationId: getWalletBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/validator\n  method: get\n  operationId: getValidator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/validator/apy\n  method: get\n  operationId: getValidatorApy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/validator/history\n  method: get\n  operationId: getValidatorHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/validator/live\n  method: get\n  operationId: getValidatorLive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/network/apy-comparison\n  method: get\n  operationId: getNetworkApyComparison\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/network/peer-density\n  method: get\n  operationId: getNetworkPeerDensity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/validator/performance\n  method: get\n  operationId: getValidatorPerformance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/validator/infrastructure\n  method: get\n  operationId: getValidatorInfrastructure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stake\n  method: post\n  operationId: stakeOneShot\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/unstake\n  method: post\n  operationId: unstakeOneShot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/withdraw\n  method: post\n  operationId: withdrawOneShot\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stake/transaction\n\
  \  method: post\n  operationId: createStakeTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/unstake/transaction\n  method: post\n  operationId: createUnstakeTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/withdraw/transaction\n  method: post\n  operationId: createWithdrawTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transaction/submit\n  method: post\n  operationId: submitTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/donate\n  method: post\n  operationId: createDonateTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stake/accounts/{walletAddress}\n  method: get\n  operationId: getStakeAccounts\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stake/accounts/{walletAddress}/withdraw-ready\n  method: get\n  operationId: checkWithdrawReady\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stake/simulate\n  method: post\n  operationId: simulateStake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stake/summary/{walletAddress}\n  method: get\n  operationId: getStakingSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify/links\n  method: get\n  operationId:\
  \ getVerificationLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify/code\n  method: get\n  operationId: verifyCodeIntegrity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify/transaction/{signature}\n  method: get\n  operationId: verifyTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify/source/{filename}\n  method: get\n  operationId: verifySource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics-json\n  method: get\n  operationId: getAnalyticsSummary\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/epoch\n  method: get\n  operationId: getEpochTiming\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/address/{address}/type\n  method: get\n  operationId: checkAddressType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stake/history/{walletAddress}\n  method: get\n  operationId: getStakeHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: registerWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{walletAddress}\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/autopilot/policy\n  method: post\n  operationId: setAutopilotPolicy\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/autopilot/policy/{walletAddress}\n  method: get\n  operationId: getAutopilotPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/autopilot/policy/{walletAddress}\n  method: delete\n  operationId: deleteAutopilotPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stats\n  method: get\n  operationId: getPlatformStats\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify/stake-transaction\n  method: post\n  operationId: verifyStakeTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/theblueprint-xyz/agentic-access/theblueprint-xyz-agentic-access.yml
summary_line: 39 operations · 14 acting
tags:
- Company
- Finance
- Digital Assets
- Portfolio Management
- Staking
---
