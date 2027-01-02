---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 18
api_specs:
- filename: pagerender-io-cache-api-openapi.yml
  format: yaml
  label: Pagerender Cache API
  slug: pagerender-io-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-cache-api-openapi.yml
- filename: pagerender-io-integrations-api-openapi.yml
  format: yaml
  label: Pagerender Integrations API
  slug: pagerender-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-integrations-api-openapi.yml
- filename: pagerender-io-public-api-openapi.yml
  format: yaml
  label: Pagerender Public API
  slug: pagerender-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-public-api-openapi.yml
- filename: pagerender-io-render-api-openapi.yml
  format: yaml
  label: Pagerender Render API
  slug: pagerender-io-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-render-api-openapi.yml
- filename: pagerender-io-reporting-api-openapi.yml
  format: yaml
  label: Pagerender Reporting API
  slug: pagerender-io-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-reporting-api-openapi.yml
- filename: pagerender-io-service-api-openapi.yml
  format: yaml
  label: Pagerender Service API
  slug: pagerender-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-service-api-openapi.yml
- filename: pagerender-io-tools-api-openapi.yml
  format: yaml
  label: Pagerender Tools API
  slug: pagerender-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-tools-api-openapi.yml
consequence_counts:
  read: 18
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pagerender Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 30
overview: 'Pagerender exposes 30 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pagerender
provider_slug: pagerender-io
slug: pagerender-io-agentic-access
source_filename: pagerender-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/pagerender-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 18\n    acting: 12\n  by_consequence:\n    read: 18\n    write: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /openapi.json\n  method: get\n  operationId: getOpenapiJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/render\n  method: post\n  operationId: postV1Render\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/render\n  method: get\n  operationId: getV1Render\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/edge-config\n  method: get\n  operationId: getV1EdgeConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cache/purge\n  method: post\n  operationId: postV1CachePurge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cache/warmup\n  method: post\n  operationId: postV1CacheWarmup\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cache/rules\n  method: get\n  operationId: getV1CacheRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cache/rules\n  method: post\n  operationId: postV1CacheRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cache/rules/{id}\n  method: put\n  operationId: putV1CacheRulesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cache/rules/{id}\n  method: delete\n  operationId: deleteV1CacheRulesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/stats\n  method: get\n  operationId: getV1Stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: getV1Health\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/queue\n  method: get\n  operationId: getV1Queue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify-integration\n  method: post\n  operationId: postV1VerifyIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analyze\n  method: post\n  operationId: postV1Analyze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/analyze/site\n  method: post\n  operationId: postV1AnalyzeSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sitemaps/{domainId}.xml\n  method: get\n  operationId: getV1SitemapsByDomainIdXml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sitemaps/{domainId}.json\n  method: get\n  operationId: getV1SitemapsByDomainIdJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/llms/{domainId}.txt\n  method: get\n  operationId: getV1LlmsByDomainIdTxt\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{domainId}.txt\n  method: get\n  operationId: getV1RobotsByDomainIdTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/indexnow/{domainId}/key.txt\n  method: get\n  operationId: getV1IndexnowByDomainIdKeyTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/indexing/request\n  method: post\n  operationId: postV1IndexingRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/indexing/url-timeline\n  method: get\n  operationId:\
  \ getV1IndexingUrlTimeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pages/search/question-gaps\n  method: get\n  operationId: getV1PagesSearchQuestionGaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pages/search/question-gaps\n  method: patch\n  operationId: patchV1PagesSearchQuestionGaps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pages/search/question-gaps/draft\n  method: post\n  operationId: postV1PagesSearchQuestionGapsDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/public/plans\n  method: get\n  operationId: getV1PublicPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/config\n  method: get\n  operationId: getV1PublicConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/activity\n  method: get\n  operationId: getV1PublicActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pagerender-io/agentic-access/pagerender-io-agentic-access.yml
summary_line: 30 operations · 12 acting
tags:
- Company
- Prerendering
- SEO
- AI Crawlers
- Web Rendering
- Indexing
- Caching
- MCP
---
