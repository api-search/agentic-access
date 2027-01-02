---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 25
api_specs:
- filename: andque-com-ask-api-openapi.yml
  format: yaml
  label: andq Ask API
  slug: andque-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-ask-api-openapi.yml
- filename: andque-com-gate-api-openapi.yml
  format: yaml
  label: andq Gate API
  slug: andque-com-gate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-gate-api-openapi.yml
- filename: andque-com-ingredients-api-openapi.yml
  format: yaml
  label: andq Ingredients API
  slug: andque-com-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-ingredients-api-openapi.yml
- filename: andque-com-mcp-api-openapi.yml
  format: yaml
  label: andq MCP API
  slug: andque-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-mcp-api-openapi.yml
- filename: andque-com-weather-api-openapi.yml
  format: yaml
  label: andq Weather API
  slug: andque-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-weather-api-openapi.yml
- filename: andque-com-well-known-api-openapi.yml
  format: yaml
  label: andq .well Known API
  slug: andque-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-well-known-api-openapi.yml
- filename: andque-com-x402-paid-b2a-streams-api-openapi.yml
  format: yaml
  label: andq x402 Paid B2A Streams API
  slug: andque-com-x402-paid-b2a-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-x402-paid-b2a-streams-api-openapi.yml
consequence_counts:
  physical: 2
  read: 25
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: andq Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /gate/x402/jp-company-kyb-registry-delta
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /gate/x402/jp-entity-reputation
operation_count: 44
overview: 'andq exposes 44 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 17 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: andq
provider_slug: andque-com
slug: andque-com-agentic-access
source_filename: andque-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/andque-com-body-openapi.yml, openapi/andque-com-strata-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    connected: 25\n    acting: 19\n  by_consequence:\n    read: 25\n    write: 17\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /ask\n  method: get\n  operationId: askHealthXrayGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: post\n  operationId: askHealthXrayPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/weather\n  method: get\n  operationId: getIngredientWeatherMap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: get\n  operationId: discoverMcpServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: callMcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: getMcpServerCard\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ai-catalog.json\n  method: get\n  operationId: getAiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: getA2aAgentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402\n  method: get\n  operationId: discoverX402\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/xray\n  method: get\n  operationId: x402ProtectedXrayGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/xray\n  method: post\n  operationId: x402ProtectedXrayPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ingredients/{slug}\n  method: get\n  operationId: getIngredientSsrPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/domain-lookup\n  method: get\n  operationId: get_domainLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/domain-lookup\n  method: post\n  operationId: post_domainLookup\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gate/x402/ats-jobs\n  method: get\n  operationId: get_atsJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/ats-jobs\n  method: post\n  operationId: post_atsJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gate/x402/google-trends\n  method: get\n  operationId: get_googleTrends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /gate/x402/google-trends\n  method: post\n  operationId: post_googleTrends\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gate/x402/jp-court-real-estate-auctions\n  method: get\n  operationId: get_jpCourtRealEstateAuctions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/jp-court-real-estate-auctions\n  method: post\n  operationId: post_jpCourtRealEstateAuctions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /gate/x402/jp-company-kyb-registry-delta\n  method: get\n  operationId: get_jpCompanyKybRegistryDelta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/jp-company-kyb-registry-delta\n  method: post\n  operationId: post_jpCompanyKybRegistryDelta\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gate/x402/jp-giteki-tenders-intel\n  method: get\n  operationId: get_jpGitekiTendersIntel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/jp-giteki-tenders-intel\n\
  \  method: post\n  operationId: post_jpGitekiTendersIntel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gate/x402/cisa-kev-threat-ai-status\n  method: get\n  operationId: get_cisaKevThreatAiStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/cisa-kev-threat-ai-status\n  method: post\n  operationId: post_cisaKevThreatAiStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gate/x402/jp-healthcare-hospitals-directory\n\
  \  method: get\n  operationId: get_jpHealthcareHospitalsDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/jp-healthcare-hospitals-directory\n  method: post\n  operationId: post_jpHealthcareHospitalsDirectory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gate/x402/jp-edinet-financial-macro-feed\n  method: get\n  operationId: get_jpEdinetFinancialMacroFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/jp-edinet-financial-macro-feed\n  method: post\n  operationId: post_jpEdinetFinancialMacroFeed\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gate/x402/jp-patent-saas-b2a-delta\n  method: get\n  operationId: get_jpPatentSaasB2aDelta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/jp-patent-saas-b2a-delta\n  method: post\n  operationId: post_jpPatentSaasB2aDelta\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gate/x402/jp-real-economy-geospatial-feed\n  method: get\n  operationId: get_jpRealEconomyGeospatialFeed\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/jp-real-economy-geospatial-feed\n  method: post\n  operationId: post_jpRealEconomyGeospatialFeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gate/x402/ansr-golf-ev-engine\n  method: get\n  operationId: get_ansrGolfEvEngine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/ansr-golf-ev-engine\n  method: post\n  operationId: post_ansrGolfEvEngine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gate/x402/jp-places-poi-geospatial-intel\n  method: get\n  operationId: get_jpPlacesPoiGeospatialIntel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/jp-places-poi-geospatial-intel\n  method: post\n  operationId: post_jpPlacesPoiGeospatialIntel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gate/x402/olipai-jp-tcg-collectibles-market\n  method: get\n  operationId: get_olipaiJpTcgCollectiblesMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/olipai-jp-tcg-collectibles-market\n  method: post\n  operationId: post_olipaiJpTcgCollectiblesMarket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gate/x402/jp-academic-rnd-patent-citation-feed\n  method: get\n  operationId: get_jpAcademicRndPatentCitationFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/jp-academic-rnd-patent-citation-feed\n  method: post\n  operationId: post_jpAcademicRndPatentCitationFeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gate/x402/jp-entity-reputation\n  method: get\n  operationId: get_jpEntityReputation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/x402/jp-entity-reputation\n  method: post\n  operationId: post_jpEntityReputation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/andque-com/agentic-access/andque-com-agentic-access.yml
summary_line: 44 operations · 19 acting
tags:
- Company
- Japan
- Corporate Registry
- KYB
- Regulatory Data
- MCP
- x402
- Agentic Commerce
- Health
- Supplements
- Open Data
- AI Agents
---
