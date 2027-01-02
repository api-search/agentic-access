---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 24
api_specs:
- filename: ayrank-com-ai-crawler-access-api-openapi.yml
  format: yaml
  label: AY Rank AI crawler access API
  slug: ayrank-com-ai-crawler-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-ai-crawler-access-api-openapi.yml
- filename: ayrank-com-ai-crawler-ip-ranges-api-openapi.yml
  format: yaml
  label: AY Rank AI crawler IP ranges API
  slug: ayrank-com-ai-crawler-ip-ranges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-ai-crawler-ip-ranges-api-openapi.yml
- filename: ayrank-com-ai-overview-eligibility-api-openapi.yml
  format: yaml
  label: AY Rank AI Overview eligibility API
  slug: ayrank-com-ai-overview-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-ai-overview-eligibility-api-openapi.yml
- filename: ayrank-com-ai-preferences-api-openapi.yml
  format: yaml
  label: AY Rank AI preferences API
  slug: ayrank-com-ai-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-ai-preferences-api-openapi.yml
- filename: ayrank-com-broken-links-api-openapi.yml
  format: yaml
  label: AY Rank Broken links API
  slug: ayrank-com-broken-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-broken-links-api-openapi.yml
- filename: ayrank-com-e-e-a-t-signals-api-openapi.yml
  format: yaml
  label: AY Rank E-E-A-T signals API
  slug: ayrank-com-e-e-a-t-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-e-e-a-t-signals-api-openapi.yml
- filename: ayrank-com-heading-outline-api-openapi.yml
  format: yaml
  label: AY Rank Heading outline API
  slug: ayrank-com-heading-outline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-heading-outline-api-openapi.yml
- filename: ayrank-com-hreflang-api-openapi.yml
  format: yaml
  label: AY Rank Hreflang API
  slug: ayrank-com-hreflang-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-hreflang-api-openapi.yml
- filename: ayrank-com-http-headers-api-openapi.yml
  format: yaml
  label: AY Rank HTTP headers API
  slug: ayrank-com-http-headers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-http-headers-api-openapi.yml
- filename: ayrank-com-image-alt-text-api-openapi.yml
  format: yaml
  label: AY Rank Image alt text API
  slug: ayrank-com-image-alt-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-image-alt-text-api-openapi.yml
- filename: ayrank-com-indexnow-api-openapi.yml
  format: yaml
  label: AY Rank Index Now API
  slug: ayrank-com-indexnow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-indexnow-api-openapi.yml
- filename: ayrank-com-internal-links-api-openapi.yml
  format: yaml
  label: AY Rank Internal links API
  slug: ayrank-com-internal-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-internal-links-api-openapi.yml
- filename: ayrank-com-llms-txt-api-openapi.yml
  format: yaml
  label: AY Rank Llms.txt API
  slug: ayrank-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-llms-txt-api-openapi.yml
- filename: ayrank-com-page-size-api-openapi.yml
  format: yaml
  label: AY Rank Page size API
  slug: ayrank-com-page-size-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-page-size-api-openapi.yml
- filename: ayrank-com-robots-txt-api-openapi.yml
  format: yaml
  label: AY Rank Robots.txt API
  slug: ayrank-com-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-robots-txt-api-openapi.yml
- filename: ayrank-com-robots-txt-testing-api-openapi.yml
  format: yaml
  label: AY Rank robots.txt testing API
  slug: ayrank-com-robots-txt-testing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-robots-txt-testing-api-openapi.yml
- filename: ayrank-com-sitemaps-api-openapi.yml
  format: yaml
  label: AY Rank Sitemaps API
  slug: ayrank-com-sitemaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-sitemaps-api-openapi.yml
- filename: ayrank-com-titles-api-openapi.yml
  format: yaml
  label: AY Rank Titles API
  slug: ayrank-com-titles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayrank-com/openapi/ayrank-com-titles-api-openapi.yml
consequence_counts:
  read: 24
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AY Rank Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 36
overview: 'AY Rank exposes 36 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AY Rank
provider_slug: ayrank-com
slug: ayrank-com-agentic-access
source_filename: ayrank-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/ayrank-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 24\n    acting: 12\n  by_consequence:\n    read: 24\n    write: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/llms-txt-generator\n  method: get\n  operationId: llmsTxtGeneratorGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/llms-txt-generator\n  method: post\n  operationId: llmsTxtGeneratorPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/title-scorer\n  method: get\n  operationId: titleScorerGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/title-scorer\n  method: post\n  operationId: titleScorerPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/robots-txt-generator\n  method: get\n  operationId: robotsTxtGeneratorGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/robots-txt-generator\n  method: post\n\
  \  operationId: robotsTxtGeneratorPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sitemap-validator\n  method: get\n  operationId: sitemapValidatorGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sitemap-validator\n  method: post\n  operationId: sitemapValidatorPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hreflang-checker\n  method: get\n  operationId: hreflangCheckerGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /api/v1/hreflang-checker\n  method: post\n  operationId: hreflangCheckerPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/broken-link-checker\n  method: get\n  operationId: brokenLinkCheckerGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/broken-link-checker\n  method: post\n  operationId: brokenLinkCheckerPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/heading-outline-checker\n\
  \  method: get\n  operationId: headingOutlineCheckerGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/heading-outline-checker\n  method: post\n  operationId: headingOutlineCheckerPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alt-text-checker\n  method: get\n  operationId: altTextCheckerGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alt-text-checker\n  method: post\n  operationId: altTextCheckerPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/http-header-checker\n  method: get\n  operationId: httpHeaderCheckerGet\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/http-header-checker\n  method: post\n  operationId: httpHeaderCheckerPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai-overview-eligibility-checker\n  method: get\n  operationId: aiOverviewEligibilityCheckerGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai-overview-eligibility-checker\n  method: post\n  operationId: aiOverviewEligibilityCheckerPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/internal-link-checker\n  method: get\n  operationId: internalLinkCheckerGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/internal-link-checker\n  method: post\n  operationId: internalLinkCheckerPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/page-size-checker\n  method: get\n  operationId: pageSizeCheckerGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/page-size-checker\n  method: post\n  operationId: pageSizeCheckerPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/indexnow-checker\n  method: get\n  operationId: indexNowKeyCheckGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/indexnow-checker\n  method: post\n  operationId: indexNowKeyCheckPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/indexnow-checker/submit\n  method: post\n  operationId: indexNowSubmitPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/eeat-checker\n  method: get\n  operationId: eeatCheckerGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eeat-checker\n  method: post\n  operationId: eeatCheckerPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai-training-grounding-checker\n  method: get\n  operationId: aiTrainingGroundingCheckerGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai-training-grounding-checker\n  method: post\n  operationId: aiTrainingGroundingCheckerPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/robots-txt-tester\n  method: get\n  operationId: robotsTxtTesterGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/robots-txt-tester\n  method: post\n  operationId: robotsTxtTesterPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ai-crawler-access-checker\n  method: get\n  operationId: aiCrawlerAccessCheckerGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai-crawler-access-checker\n\
  \  method: post\n  operationId: aiCrawlerAccessCheckerPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ai-crawler-ip-ranges\n  method: get\n  operationId: aiCrawlerIpRangesGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ayrank-com/agentic-access/ayrank-com-agentic-access.yml
summary_line: 36 operations · 12 acting
tags:
- Company
- SEO
- Artificial Intelligence
- Geo
- Search
---
