---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 31
api_specs:
- filename: rankparse-com-account-api-openapi.yml
  format: yaml
  label: RankParse Account API
  slug: rankparse-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-account-api-openapi.yml
- filename: rankparse-com-cross-domain-api-openapi.yml
  format: yaml
  label: RankParse Cross Domain API
  slug: rankparse-com-cross-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-cross-domain-api-openapi.yml
- filename: rankparse-com-domain-metrics-api-openapi.yml
  format: yaml
  label: RankParse Domain Metrics API
  slug: rankparse-com-domain-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-domain-metrics-api-openapi.yml
- filename: rankparse-com-link-graph-api-openapi.yml
  format: yaml
  label: RankParse Link Graph API
  slug: rankparse-com-link-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-link-graph-api-openapi.yml
- filename: rankparse-com-page-analysis-api-openapi.yml
  format: yaml
  label: RankParse Page Analysis API
  slug: rankparse-com-page-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-page-analysis-api-openapi.yml
- filename: rankparse-com-power-endpoints-api-openapi.yml
  format: yaml
  label: RankParse Power Endpoints API
  slug: rankparse-com-power-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-power-endpoints-api-openapi.yml
- filename: rankparse-com-rank-tracking-api-openapi.yml
  format: yaml
  label: RankParse Rank Tracking API
  slug: rankparse-com-rank-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-rank-tracking-api-openapi.yml
- filename: rankparse-com-stubs-api-openapi.yml
  format: yaml
  label: RankParse Stubs API
  slug: rankparse-com-stubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-stubs-api-openapi.yml
- filename: rankparse-com-system-api-openapi.yml
  format: yaml
  label: RankParse System API
  slug: rankparse-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-system-api-openapi.yml
consequence_counts:
  read: 31
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RankParse Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 32
overview: 'RankParse exposes 32 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RankParse
provider_slug: rankparse-com
slug: rankparse-com-agentic-access
source_filename: rankparse-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/rankparse-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 31\n    acting: 1\n  by_consequence:\n    read: 31\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /ping\n  method: get\n  operationId: getPing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credits\n  method: get\n  operationId: getCredits\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/backlinks\n  method: get\n  operationId: getBacklinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/referring-domains\n  method: get\n  operationId: getReferringDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/outbound-links\n  method: get\n  operationId: getOutboundLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/anchor-text\n  method: get\n  operationId: getAnchorText\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/top-pages\n  method: get\n  operationId: getTopPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domain-authority\n  method: get\n  operationId: getDomainAuthority\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domain-rank\n  method: get\n  operationId: getDomainRank\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crawl-history\n  method: get\n  operationId: getCrawlHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tech-stack\n  method: get\n  operationId: getTechStack\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schema-markup\n  method: get\n  operationId: getSchemaMarkup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/page-seo\n  method: get\n  operationId: getPageSeo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/site-health\n  method: get\n  operationId: getSiteHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sitemap\n  method: get\n  operationId: getSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/page-performance\n  method:\
  \ get\n  operationId: getPagePerformance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domain-overlap\n  method: get\n  operationId: getDomainOverlap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/link-intersect\n  method: get\n  operationId: getLinkIntersect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/competitor-gap\n  method: get\n  operationId: getCompetitorGap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/similar-domains\n  method: get\n  operationId: getSimilarDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/link-audit\n  method: get\n  operationId: getLinkAudit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/site-explorer\n  method: get\n  operationId: getSiteExplorer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batch\n  method: post\n  operationId: postBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rank-tracking/sites\n  method: get\n  operationId: listRankTrackingSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rank-tracking/keywords\n  method: get\n  operationId: listTrackedKeywords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rank-tracking/rankings\n  method: get\n  operationId: getKeywordRankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rank-tracking/history\n  method: get\n  operationId: getKeywordRankHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/link-velocity\n  method: get\n  operationId: getLinkVelocity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/new-links\n  method: get\n  operationId: getNewLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/internal-links\n  method: get\n  operationId: getInternalLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lost-links\n  method: get\n  operationId: getLostLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rankparse-com/agentic-access/rankparse-com-agentic-access.yml
summary_line: 32 operations · 1 acting
tags:
- SEO
- Artificial Intelligence
- Marketing
- Tools
- Analytics
---
