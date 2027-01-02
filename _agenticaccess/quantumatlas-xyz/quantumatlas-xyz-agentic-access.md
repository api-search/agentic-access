---
acting_count: 178
action_class_counts:
  acting: 178
  connected: 107
api_specs:
- filename: quantumatlas-xyz-a2a-api-openapi.yml
  format: yaml
  label: Quantum Atlas A2a API
  slug: quantumatlas-xyz-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-a2a-api-openapi.yml
- filename: quantumatlas-xyz-bazaar-api-openapi.yml
  format: yaml
  label: Quantum Atlas Bazaar API
  slug: quantumatlas-xyz-bazaar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-bazaar-api-openapi.yml
- filename: quantumatlas-xyz-catalog-api-openapi.yml
  format: yaml
  label: Quantum Atlas Catalog API
  slug: quantumatlas-xyz-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-catalog-api-openapi.yml
- filename: quantumatlas-xyz-collab-api-openapi.yml
  format: yaml
  label: Quantum Atlas Collab API
  slug: quantumatlas-xyz-collab-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-collab-api-openapi.yml
- filename: quantumatlas-xyz-embed-api-openapi.yml
  format: yaml
  label: Quantum Atlas Embed API
  slug: quantumatlas-xyz-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-embed-api-openapi.yml
- filename: quantumatlas-xyz-exchange-api-openapi.yml
  format: yaml
  label: Quantum Atlas Exchange API
  slug: quantumatlas-xyz-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-exchange-api-openapi.yml
- filename: quantumatlas-xyz-food-api-openapi.yml
  format: yaml
  label: Quantum Atlas Food API
  slug: quantumatlas-xyz-food-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-food-api-openapi.yml
- filename: quantumatlas-xyz-free-reference-api-openapi.yml
  format: yaml
  label: Quantum Atlas Free Reference API
  slug: quantumatlas-xyz-free-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-free-reference-api-openapi.yml
- filename: quantumatlas-xyz-mcp-api-openapi.yml
  format: yaml
  label: Quantum Atlas MCP API
  slug: quantumatlas-xyz-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-mcp-api-openapi.yml
- filename: quantumatlas-xyz-ocean-city-api-openapi.yml
  format: yaml
  label: Quantum Atlas Ocean City API
  slug: quantumatlas-xyz-ocean-city-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-ocean-city-api-openapi.yml
- filename: quantumatlas-xyz-optical-api-openapi.yml
  format: yaml
  label: Quantum Atlas Optical API
  slug: quantumatlas-xyz-optical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-optical-api-openapi.yml
- filename: quantumatlas-xyz-provenance-api-openapi.yml
  format: yaml
  label: Quantum Atlas Provenance API
  slug: quantumatlas-xyz-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-provenance-api-openapi.yml
- filename: quantumatlas-xyz-retail-api-openapi.yml
  format: yaml
  label: Quantum Atlas Retail API
  slug: quantumatlas-xyz-retail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-retail-api-openapi.yml
- filename: quantumatlas-xyz-tools-api-openapi.yml
  format: yaml
  label: Quantum Atlas Tools API
  slug: quantumatlas-xyz-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-tools-api-openapi.yml
- filename: quantumatlas-xyz-ucp-api-openapi.yml
  format: yaml
  label: Quantum Atlas Ucp API
  slug: quantumatlas-xyz-ucp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-ucp-api-openapi.yml
- filename: quantumatlas-xyz-x402-api-openapi.yml
  format: yaml
  label: Quantum Atlas X402 API
  slug: quantumatlas-xyz-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-x402-api-openapi.yml
- filename: quantumatlas-xyz-x402-paid-api-openapi.yml
  format: yaml
  label: Quantum Atlas X402 Paid API
  slug: quantumatlas-xyz-x402-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-x402-paid-api-openapi.yml
consequence_counts:
  physical: 7
  read: 107
  safety-critical: 11
  write: 160
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 11
kind: agentic-access
layout: agentic-access
method: generated
name: Quantum Atlas Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /clearing/physical-kernel/evaluate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /mobility/site/plan
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /quantum/solvers/dispatch
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /recipes/base-pretrade-check
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /recipes/untrusted-input-firewall
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /recipes/waterfront-marina-safety
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /solvers/delivery/optimize
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /trust/guard/scan-image
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /trust/guard/scan-prompt
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /x402/center/keys/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /x402/center/keys/revoke-all
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /clearing/situated
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /collab/hub/drops/deploy-split
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /collab/hub/free/prepare-metadata
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /food/attested-order-brief
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /glasses/onboard/personal
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402/center/checkout
operation_count: 285
overview: 'Quantum Atlas exposes 285 API operations that an AI agent could call, of which 178 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 107 read, 160 write, 7 physical, and 11 safety-critical.


  11 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Quantum Atlas
provider_slug: quantumatlas-xyz
slug: quantumatlas-xyz-agentic-access
source_filename: quantumatlas-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/quantumatlas-xyz-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 285\n  by_action_class:\n    acting: 178\n    connected: 107\n  by_consequence:\n    write: 160\n    read: 107\n    physical: 7\n    safety-critical: 11\n  human_in_the_loop_required: 11\noperations:\n- path: /x402/center/mcp\n  method: post\n  operationId: invokeX402CenterMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/center/tools\n  method: get\n  operationId:\
  \ listX402CenterMcpTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/center/capabilities\n  method: get\n  operationId: getX402CenterCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/center/health\n  method: get\n  operationId: getX402CenterHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/center/sandbox-try\n  method: post\n  operationId: previewX402CapabilitySandbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/center/quote\n  method: post\n  operationId: quoteX402CenterPlan\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/center/checkout\n  method: post\n  operationId: createX402StripeCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/center/account\n  method: get\n  operationId: getX402CenterAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/center/account/freeze\n  method: post\n  operationId: freezeX402CenterAccount\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/center/statement\n  method: get\n  operationId: exportX402CenterStatement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/center/keys\n  method: get\n  operationId: listX402DelegatedKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/center/keys/delegate\n  method: post\n  operationId: mintX402DelegatedKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /x402/center/keys/update\n  method: post\n  operationId: updateX402DelegatedKeyPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/center/keys/revoke\n  method: post\n  operationId: revokeX402DelegatedKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /x402/center/keys/revoke-all\n  method: post\n  operationId: revokeAllX402DelegatedKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /x402/center/approvals\n  method: get\n  operationId: listX402SpendApprovals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/center/approvals/request\n  method: post\n  operationId: requestX402SpendApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/center/approvals/decide\n  method: post\n  operationId: decideX402SpendApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/center/execute\n  method: post\n  operationId: executeX402CenterCapability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /catalog\n  method: get\n  operationId: getAtlasCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/discover\n  method: get\n  operationId: discoverX402Services\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /tools\n  method: get\n  operationId: listMcpTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: invokeMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a\n  method: get\n  operationId: getA2aCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a\n  method: post\n  operationId: invokeA2a\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ocean-city/free/stays/search\n  method: get\n  operationId: searchShoreKeyOcmdStays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ocean-city/free/stays/quote\n  method: post\n  operationId: quoteShoreKeyOcmdStay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ocean-city/free/conditions\n  method: get\n  operationId: getShoreKeyOcmdConditions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ocean-city/free/events\n  method: get\n  operationId: getShoreKeyOcmdEvents\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ocean-city/free/concierge/ask\n  method: post\n  operationId: askShoreKeyOcmdConcierge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ocean-city/free/bundles\n  method: get\n  operationId: getShoreKeyOcmdBundles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bazaar/catalog\n  method: get\n  operationId: getBazaarCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bazaar/catalog/summary\n  method: get\n  operationId: getBazaarCatalogSummary\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bazaar/pricing-tiers\n  method: get\n  operationId: getBazaarPricingTiers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bazaar/nft-gates\n  method: get\n  operationId: getBazaarNftGates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bazaar/quote\n  method: post\n  operationId: quoteBazaarSkill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /optical/bounties\n  method: get\n  operationId: listOpticalBounties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /optical/bounties/{id}/receipt\n  method: get\n  operationId: getOpticalBountyReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /provenance/verify\n  method: post\n  operationId: verifyAtlasProvenanceReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /optical/wedges\n  method: get\n  operationId: listOpticalWedges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/mcp\n  method: post\n  operationId: invokeExchangeMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /food/mcp\n  method: post\n  operationId: invokeFoodHubMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /retail/mcp\n  method: post\n  operationId: invokeRetailHubMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /retail/market\n  method: get\n  operationId: getAgentRetailMarketPortal\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ucp/mcp\n  method: post\n  operationId: invokeUcpStorefrontMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collab/mcp\n  method: post\n  operationId: invokeCollabHubMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collab/hub/free/email-wallet\n  method: get\n  operationId: getCollabEmailWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /collab/hub/free/email-wallet\n  method: post\n  operationId: createCollabEmailWalletLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collab/hub/free/wallet-status\n  method: post\n  operationId: checkCollabWalletStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collab/hub/free/prepare-metadata\n  method: post\n  operationId: prepareCollabNftMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/a2a/subscriptions\n  method: post\n  operationId: subscribeLiveEventFeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/pay\n  method: get\n  operationId: getExpressPayPortal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embed/webmcp.js\n  method: get\n  operationId: getWhiteLabelWebMcpEmbedScript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embed/snippet\n  method: get\n  operationId: getWhiteLabelWebMcpEmbedSnippet\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collab/access/check\n  method: get\n  operationId: collab_access_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collab/think\n  method: post\n  operationId: collab_think\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collab/hub/drops/stage\n  method: post\n  operationId: collab_stage_5050_drop\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collab/hub/drops/deploy-split\n  method: post\n  operationId: collab_deploy_revenue_split\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collab/passes/neurodread/mint\n  method: post\n  operationId: collab_buy_agent_pass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /collab/stems/license\n  method: post\n  operationId: collab_license_stems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /glasses/onboard/personal\n  method: post\n  operationId: glasses_provision_personal_app\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/visual-isolate\n  method: post\n  operationId: audio_visual_isolate\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reality/marine/state\n  method: get\n  operationId: reality_marine_state\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reality/marine/vessels\n  method: get\n  operationId: reality_marine_vessels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reality/marine/gates\n  method: get\n  operationId: reality_marine_gates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reality/marine/gates/crossings\n\
  \  method: get\n  operationId: reality_marine_gates_crossings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reality/marine/tides\n  method: get\n  operationId: reality_marine_tides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reality/harbor/state\n  method: get\n  operationId: reality_harbor_state\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reality/situation\n  method: get\n  operationId: reality_situation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reality/perception/corridors\n  method: get\n  operationId: reality_perception_corridors\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reality/wildlife/observations\n  method: get\n  operationId: reality_wildlife_observations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mobility/parking/options\n  method: get\n  operationId: mobility_parking_options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destination/annapolis/reference\n  method: get\n  operationId: destination_annapolis_reference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /destination/annapolis/transport\n  method: get\n  operationId: destination_annapolis_transport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destination/ocean-city/reference\n  method: get\n  operationId: destination_ocean_city_reference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destination/live-dossier\n  method: get\n  operationId: destination_live_dossier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /food/attested-order-brief\n  method: post\n  operationId: food_attested_dining_brief\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /food/multilingual-menu-pack\n  method: post\n  operationId: food_package_multilingual_menu\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /food/menu-compiler/compile\n  method: post\n  operationId: food_compile_structured_menu\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rules/compliance-brief\n  method: get\n  operationId: rules_compliance_brief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clearing/directory\n  method: get\n  operationId: clearing_directory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clearing/corroborate\n  method: get\n  operationId: clearing_corroborate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clearing/verify\n  method: post\n  operationId: clearing_verify\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clearing/physical-kernel/evaluate\n  method: post\n  operationId: clearing_physical_kernel_evaluate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /clearing/situated\n  method: post\n  operationId: clearing_situated\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clearing/attribution/destination\n  method: get\n  operationId: clearing_destination_attribution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /weather/hrrr/realtime\n  method: post\n  operationId: weather_hrrr_realtime\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /weather/hrrr/forecast\n  method: post\n  operationId: weather_hrrr_forecast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /weather/coastal/flood-risk\n  method: post\n  operationId: weather_coastal_flood_risk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /weather/briefing\n  method: post\n  operationId: weather_site_briefing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /reality/water/usgs\n  method: get\n  operationId: reality_water_usgs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reality/aviation/nas-status\n  method: get\n  operationId: reality_aviation_nas_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reality/air-quality\n  method: get\n  operationId: reality_air_quality\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/verified/latest\n  method: get\n  operationId: news_verified_latest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/verified/packet\n  method: get\n  operationId: news_verified_packet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/verified/search\n  method: post\n  operationId: news_verified_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/verified/brief\n  method: post\n  operationId: news_verified_brief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /trust/kya/verify\n  method: post\n  operationId: trust_kya_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /studio/video/plan\n  method: post\n  operationId: studio_video_plan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /studio/video/render\n  method: post\n  operationId: studio_video_render\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /studio/playable-video/render\n  method: post\n  operationId: studio_render_playable_video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /broadcast/live\n  method: get\n  operationId: broadcast_live\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - x402:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /switchboard/chunk\n  method: post\n  operationId: switchboard_chunk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    -\
  \ x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /switchboard/relay/translate\n  method: post\n  operationId: switchboard_relay_translate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /switchboard/delayed\n  method: post\n  operationId: switchboard_delayed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /switchboard/long-show\n  method: post\n  operationId: switchboard_long_show\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /switchboard/media\n  method: post\n  operationId: switchboard_media\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - x402:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (92 KB total) ---\n# Full source: https://artifacts.apis.io/quantumatlas-xyz/agentic-access/quantumatlas-xyz-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/quantumatlas-xyz/agentic-access/quantumatlas-xyz-agentic-access.yml
summary_line: 285 operations · 178 acting · 11 human-in-the-loop
tags:
- AI
- Commerce
- Media
- Spaces
- Intelligent eyewear
- Business tools
---
