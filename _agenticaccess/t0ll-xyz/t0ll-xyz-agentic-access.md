---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 41
api_specs:
- filename: t0ll-xyz-account-api-openapi.yml
  format: yaml
  label: Toll Account API
  slug: t0ll-xyz-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-account-api-openapi.yml
- filename: t0ll-xyz-agent-api-openapi.yml
  format: yaml
  label: Toll Agent API
  slug: t0ll-xyz-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-agent-api-openapi.yml
- filename: t0ll-xyz-agent-privacy-api-openapi.yml
  format: yaml
  label: Toll Agent Privacy API
  slug: t0ll-xyz-agent-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-agent-privacy-api-openapi.yml
- filename: t0ll-xyz-approvals-api-openapi.yml
  format: yaml
  label: Toll Approvals API
  slug: t0ll-xyz-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-approvals-api-openapi.yml
- filename: t0ll-xyz-ask-api-openapi.yml
  format: yaml
  label: Toll Ask API
  slug: t0ll-xyz-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-ask-api-openapi.yml
- filename: t0ll-xyz-blocklist-api-openapi.yml
  format: yaml
  label: Toll Blocklist API
  slug: t0ll-xyz-blocklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-blocklist-api-openapi.yml
- filename: t0ll-xyz-check-api-openapi.yml
  format: yaml
  label: Toll Check API
  slug: t0ll-xyz-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-check-api-openapi.yml
- filename: t0ll-xyz-deployer-api-openapi.yml
  format: yaml
  label: Toll Deployer API
  slug: t0ll-xyz-deployer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-deployer-api-openapi.yml
- filename: t0ll-xyz-hook-api-openapi.yml
  format: yaml
  label: Toll Hook API
  slug: t0ll-xyz-hook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-hook-api-openapi.yml
- filename: t0ll-xyz-markets-api-openapi.yml
  format: yaml
  label: Toll Markets API
  slug: t0ll-xyz-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-markets-api-openapi.yml
- filename: t0ll-xyz-presign-api-openapi.yml
  format: yaml
  label: Toll Presign API
  slug: t0ll-xyz-presign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-presign-api-openapi.yml
- filename: t0ll-xyz-privacy-api-openapi.yml
  format: yaml
  label: Toll Privacy API
  slug: t0ll-xyz-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-privacy-api-openapi.yml
- filename: t0ll-xyz-product-api-openapi.yml
  format: yaml
  label: Toll Product API
  slug: t0ll-xyz-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-product-api-openapi.yml
- filename: t0ll-xyz-record-api-openapi.yml
  format: yaml
  label: Toll Record API
  slug: t0ll-xyz-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-record-api-openapi.yml
- filename: t0ll-xyz-revenue-api-openapi.yml
  format: yaml
  label: Toll Revenue API
  slug: t0ll-xyz-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-revenue-api-openapi.yml
- filename: t0ll-xyz-rules-api-openapi.yml
  format: yaml
  label: Toll Rules API
  slug: t0ll-xyz-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-rules-api-openapi.yml
- filename: t0ll-xyz-tx-api-openapi.yml
  format: yaml
  label: Toll Tx API
  slug: t0ll-xyz-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-tx-api-openapi.yml
- filename: t0ll-xyz-watch-api-openapi.yml
  format: yaml
  label: Toll Watch API
  slug: t0ll-xyz-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-watch-api-openapi.yml
- filename: t0ll-xyz-x402-api-openapi.yml
  format: yaml
  label: Toll X402 API
  slug: t0ll-xyz-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-x402-api-openapi.yml
consequence_counts:
  physical: 2
  read: 41
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Toll Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/tx/check
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/x402/tx
operation_count: 50
overview: 'Toll exposes 50 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 41 read, 7 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Toll
provider_slug: t0ll-xyz
slug: t0ll-xyz-agentic-access
source_filename: t0ll-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/t0ll-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 50\n  by_action_class:\n    connected: 41\n    acting: 9\n  by_consequence:\n    read: 41\n    write: 7\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/check\n  method: get\n  operationId: checkCoin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/blocklist\n  method: get\n  operationId: openBlocklist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/approvals/{wallet}\n\
  \  method: get\n  operationId: walletApprovals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/{addr}\n  method: get\n  operationId: accountPermissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/revenue/{addr}\n  method: get\n  operationId: revenueTokenCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ask\n  method: post\n  operationId: askToll\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/record/tx\n\
  \  method: get\n  operationId: presignRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rules\n  method: get\n  operationId: rulesBook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/deployer\n  method: get\n  operationId: deployerRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/product/ask\n  method: get\n  operationId: larpCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/{id}\n  method: get\n  operationId: agentCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/agent-privacy/{id}\n  method: get\n  operationId: agentPrivacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/verify-agent\n  method: get\n  operationId: verifyAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/verify-agent\n  method: post\n  operationId: readAgentNow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/hook/{address}\n  method: get\n  operationId: hookCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/hook/{hook}\n  method: get\n  operationId: hookCheckPaid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/presign\n  method: post\n  operationId: presignRiskReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tx/check\n  method: post\n  operationId: preSignCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/privacy\n  method: get\n  operationId: walletPrivacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/check/{token}\n  method: get\n  operationId: checkCoinPaid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/dev/{wallet}\n  method: get\n  operationId: deployerRecordPaid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/larp/{token}\n  method: get\n  operationId: larpCheckPaid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/tx\n  method: post\n  operationId: preSignCheckPaid\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/markets/stocks\n  method: get\n  operationId: stockTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/markets/stock/{id}\n  method: get\n  operationId: stockToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/stock/{id}\n  method: get\n  operationId: stockTokenPaid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/markets/fundamentals/{id}\n\
  \  method: get\n  operationId: stockFundamentals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/markets/insiders/{id}\n  method: get\n  operationId: stockInsiders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/markets/institutions/{id}\n  method: get\n  operationId: stockInstitutions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/markets/guidance/{id}\n  method: get\n  operationId: stockGuidance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/markets/macro\n  method: get\n  operationId: marketsMacro\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/markets/fundamentals/{id}\n  method: get\n  operationId: stockFundamentalsPaid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/markets/insiders/{id}\n  method: get\n  operationId: stockInsidersPaid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/markets/institutions/{id}\n  method: get\n  operationId: stockInstitutionsPaid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/markets/guidance/{id}\n  method: get\n  operationId: stockGuidancePaid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/markets/macro\n  method: get\n  operationId: marketsMacroPaid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/markets/stocks\n  method: get\n  operationId: stockTokensPaid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/markets/gaps\n  method: get\n  operationId: stockGapsPaid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/market\n  method: get\n  operationId: x402Market\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/seller/{payTo}\n  method: get\n  operationId:\
  \ x402SellerRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/switch\n  method: get\n  operationId: x402SwitchSellers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/pulse\n  method: get\n  operationId: chainPulsePaid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/watch\n  method: get\n  operationId: listWatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/watch\n  method: post\n  operationId: addWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/watch\n  method: delete\n  operationId: deleteWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/watch/wallet\n  method: get\n  operationId: listWalletWatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/watch/wallet\n  method: post\n  operationId: addWalletWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/watch/wallet\n  method: delete\n  operationId: deleteWalletWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/markets/feed\n  method: get\n  operationId: stockEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/fresh\n  method: get\n  operationId: freshLaunchesPaid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/t0ll-xyz/agentic-access/t0ll-xyz-agentic-access.yml
summary_line: 50 operations · 9 acting
tags:
- Finance
- Blockchain
- Artificial Intelligence
- Safety
- AI Agents
---
