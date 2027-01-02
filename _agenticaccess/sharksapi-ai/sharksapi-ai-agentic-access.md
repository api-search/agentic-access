---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 29
api_specs:
- filename: sharksapi-ai-authentication-api-openapi.yml
  format: yaml
  label: SharksAPI.AI Authentication API
  slug: sharksapi-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharksapi-ai/openapi/sharksapi-ai-authentication-api-openapi.yml
- filename: sharksapi-ai-marketing-advertising-api-openapi.yml
  format: yaml
  label: SharksAPI.AI Marketing - Advertising API
  slug: sharksapi-ai-marketing-advertising-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharksapi-ai/openapi/sharksapi-ai-marketing-advertising-api-openapi.yml
- filename: sharksapi-ai-marketing-brand-monitoring-api-openapi.yml
  format: yaml
  label: SharksAPI.AI Marketing - Brand Monitoring API
  slug: sharksapi-ai-marketing-brand-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharksapi-ai/openapi/sharksapi-ai-marketing-brand-monitoring-api-openapi.yml
- filename: sharksapi-ai-marketing-email-api-openapi.yml
  format: yaml
  label: SharksAPI.AI Marketing - Email API
  slug: sharksapi-ai-marketing-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharksapi-ai/openapi/sharksapi-ai-marketing-email-api-openapi.yml
- filename: sharksapi-ai-marketing-google-analytics-api-openapi.yml
  format: yaml
  label: SharksAPI.AI Marketing - Google Analytics API
  slug: sharksapi-ai-marketing-google-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharksapi-ai/openapi/sharksapi-ai-marketing-google-analytics-api-openapi.yml
- filename: sharksapi-ai-marketing-local-seo-api-openapi.yml
  format: yaml
  label: SharksAPI.AI Marketing - Local SEO API
  slug: sharksapi-ai-marketing-local-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharksapi-ai/openapi/sharksapi-ai-marketing-local-seo-api-openapi.yml
- filename: sharksapi-ai-marketing-overview-api-openapi.yml
  format: yaml
  label: SharksAPI.AI Marketing - Overview API
  slug: sharksapi-ai-marketing-overview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharksapi-ai/openapi/sharksapi-ai-marketing-overview-api-openapi.yml
- filename: sharksapi-ai-marketing-search-console-api-openapi.yml
  format: yaml
  label: SharksAPI.AI Marketing - Search Console API
  slug: sharksapi-ai-marketing-search-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharksapi-ai/openapi/sharksapi-ai-marketing-search-console-api-openapi.yml
- filename: sharksapi-ai-marketing-social-media-api-openapi.yml
  format: yaml
  label: SharksAPI.AI Marketing - Social Media API
  slug: sharksapi-ai-marketing-social-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharksapi-ai/openapi/sharksapi-ai-marketing-social-media-api-openapi.yml
- filename: sharksapi-ai-marketing-web-scraper-api-openapi.yml
  format: yaml
  label: SharksAPI.AI Marketing - Web Scraper API
  slug: sharksapi-ai-marketing-web-scraper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharksapi-ai/openapi/sharksapi-ai-marketing-web-scraper-api-openapi.yml
- filename: sharksapi-ai-marketing-wordpress-api-openapi.yml
  format: yaml
  label: SharksAPI.AI Marketing - WordPress API
  slug: sharksapi-ai-marketing-wordpress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharksapi-ai/openapi/sharksapi-ai-marketing-wordpress-api-openapi.yml
consequence_counts:
  physical: 1
  read: 29
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SharksAPI.AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /ai/api/v1/marketing/emails/send
operation_count: 32
overview: 'SharksAPI.AI exposes 32 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SharksAPI.AI
provider_slug: sharksapi-ai
slug: sharksapi-ai-agentic-access
source_filename: sharksapi-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/sharksapi-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 29\n    acting: 3\n  by_consequence:\n    read: 29\n    write: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /ai/api/user\n  method: get\n  operationId: getCurrentUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/summary\n  method: get\n  operationId: getAnalyticsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /ai/api/v1/analytics/ga4\n  method: get\n  operationId: getGA4Metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/ga4/channels\n  method: get\n  operationId: getGA4Channels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/gsc\n  method: get\n  operationId: getGSCData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/gsc/top-pages\n  method: get\n  operationId: getGSCTopPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/gsc/top-queries\n  method: get\n  operationId: getGSCTopQueries\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/bing-webmaster\n  method: get\n  operationId: getBingWebmasterData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/bing-webmaster/top-pages\n  method: get\n  operationId: getBingWebmasterTopPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/bing-webmaster/top-queries\n  method: get\n  operationId: getBingWebmasterTopQueries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/facebook\n  method: get\n  operationId: getFacebookInsights\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/linkedin\n  method: get\n  operationId: getLinkedInData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/linkedin/analytics\n  method: get\n  operationId: getLinkedInAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/linkedin/notifications\n  method: get\n  operationId: getLinkedInNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/linkedin/companies\n  method: get\n  operationId: getLinkedInCompanies\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/linkedin/posts\n  method: get\n  operationId: getLinkedInPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/twitter\n  method: get\n  operationId: getTwitterData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/instagram\n  method: get\n  operationId: getInstagramData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/tiktok\n  method: get\n  operationId: getTikTokData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/youtube\n  method: get\n  operationId: getYouTubeData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/google-ads\n  method: get\n  operationId: getGoogleAdsData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/meta-ads\n  method: get\n  operationId: getMetaAdsData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/google-business\n  method: get\n  operationId: getGoogleBusinessData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /ai/api/v1/analytics/google-business/reviews\n  method: get\n  operationId: getGoogleBusinessReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/google-business/metrics\n  method: get\n  operationId: getGoogleBusinessMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/analytics/google-alerts\n  method: get\n  operationId: getGoogleAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/wordpress/posts\n  method: get\n  operationId: listWordPressPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/wordpress/posts\n\
  \  method: post\n  operationId: createWordPressPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ai/api/v1/marketing/crawl/search\n  method: post\n  operationId: searchWebMentions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/marketing/scrape\n  method: post\n  operationId: scrapeWebsite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ai/api/v1/marketing/emails\n  method: get\n  operationId: getMarketingEmails\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/api/v1/marketing/emails/send\n  method: post\n  operationId: sendMarketingEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sharksapi-ai/agentic-access/sharksapi-ai-agentic-access.yml
summary_line: 32 operations · 3 acting
tags:
- Company
- Artificial Intelligence
- Marketing
- Automation
- Software-as-a-Service
- Estonia
---
