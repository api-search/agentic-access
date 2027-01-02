---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 33
api_specs:
- filename: nandai-org-billing-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) Billing API
  slug: nandai-org-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-billing-api-openapi.yml
- filename: nandai-org-discovery-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) Discovery API
  slug: nandai-org-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-discovery-api-openapi.yml
- filename: nandai-org-health-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) Health API
  slug: nandai-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-health-api-openapi.yml
- filename: nandai-org-markets-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) Markets API
  slug: nandai-org-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-markets-api-openapi.yml
- filename: nandai-org-mcp-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) MCP API
  slug: nandai-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-mcp-api-openapi.yml
- filename: nandai-org-seo-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) SEO API
  slug: nandai-org-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-seo-api-openapi.yml
- filename: nandai-org-studio-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) Studio API
  slug: nandai-org-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-studio-api-openapi.yml
consequence_counts:
  physical: 1
  read: 33
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nandai AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
operation_count: 42
overview: 'Nandai AI exposes 42 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 33 read, 8 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nandai AI
provider_slug: nandai-org
slug: nandai-org-agentic-access
source_filename: nandai-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/nandai-org-billing-api-openapi.yml, openapi/nandai-org-discovery-api-openapi.yml,\n  openapi/nandai-org-health-api-openapi.yml, openapi/nandai-org-markets-api-openapi.yml, openapi/nandai-org-mcp-api-openapi.yml,\n  openapi/nandai-org-seo-api-openapi.yml, openapi/nandai-org-studio-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    connected: 33\n    acting: 9\n  by_consequence:\n    read: 33\n    physical: 1\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/billing/config\n  method: get\n  operationId: getPublicBillingConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pricing-tco.json\n  method: get\n  operationId: getPricingAndTco\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/config\n  method: get\n  operationId: getV1BillingConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/agent-topup-spec\n  method: get\n  operationId: getAgentTopupSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/checkout\n  method: post\n  operationId: createBillingCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n    \
  \  purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/studio/website-quote\n  method: post\n  operationId: generateStudioWebsiteQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/benchmarks.json\n  method: get\n  operationId: getVerifiedBenchmarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/capabilities.json\n  method: get\n  operationId: getPlatformCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/architecture.json\n\
  \  method: get\n  operationId: getArchitectureSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/faq.json\n  method: get\n  operationId: getPublicFaq\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pricing-tco.json\n  method: get\n  operationId: getPricingAndTco\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entity-graph.json\n  method: get\n  operationId: getEntityGraph\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appcast.json\n  method: get\n  operationId: getSignedMacAppcast\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  operationId: getMcpManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed.json\n  method: get\n  operationId: getJsonFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: get\n  operationId: getStreamableHttpMcpMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/engines/integrity/check\n  method: post\n  operationId: verifyCitationsAndOriginality\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/agent-topup-spec\n  method: get\n  operationId: getAgentTopupSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent.json\n  method: get\n  operationId: getA2aAgentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-map.json\n  method: get\n  operationId: getAgentNavigationMap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /for-agents\n  method: get\n  operationId: getForAgentsHubPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/health\n  method: get\n  operationId: getControlHubHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/health\n  method: get\n  operationId: getMarketsHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/health\n  method: get\n  operationId: getNewsAndSeoHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages/health\n  method: get\n  operationId: getMessagingHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/engines/health\n  method: get\n  operationId: getFrontierEnginesHealth\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/health\n  method: get\n  operationId: getMarketsHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/symbols\n  method: get\n  operationId: listAttributedMarketSymbols\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/quotes\n  method: get\n  operationId: getAttributedMarketQuotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/candles\n  method: get\n  operationId: getAttributedMarketCandles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  operationId: getMcpManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: get\n  operationId: getStreamableHttpMcpMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: invokeStreamableHttpMcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/news/health\n  method: get\n  operationId: getNewsAndSeoHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/seo/deep-audit\n  method: get\n  operationId: runPublicSeoDeepAuditGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/seo/deep-audit\n  method: post\n  operationId: runPublicSeoDeepAuditPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/engines/seo/audit\n  method: post\n  operationId: runTechnicalSeoAudit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /v1/studio/site-speed-test\n  method: post\n  operationId: runStudioSiteSpeedTest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /site-speed-test\n  method: get\n  operationId: getSiteSpeedTestPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /request-quote\n  method: get\n  operationId: getRequestQuotePage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/studio/site-speed-test\n  method: post\n  operationId: runStudioSiteSpeedTest\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/studio/website-quote\n  method: post\n  operationId: generateStudioWebsiteQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nandai-org/agentic-access/nandai-org-agentic-access.yml
summary_line: 42 operations · 9 acting
tags:
- AI Studios
- PDF Tools
- CAD
- SEO
- Financial-Tools
- Post-Quantum Security
- Market Data
- Citation Verification
- MCP
---
