---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 38
api_specs:
- filename: askcrawl-account-api-openapi.yml
  format: yaml
  label: AskCrawl Account API
  slug: askcrawl-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-account-api-openapi.yml
- filename: askcrawl-answers-api-openapi.yml
  format: yaml
  label: AskCrawl Answers API
  slug: askcrawl-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-answers-api-openapi.yml
- filename: askcrawl-catalog-api-openapi.yml
  format: yaml
  label: AskCrawl Catalog API
  slug: askcrawl-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-catalog-api-openapi.yml
- filename: askcrawl-jobs-api-openapi.yml
  format: yaml
  label: AskCrawl Jobs API
  slug: askcrawl-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-jobs-api-openapi.yml
- filename: askcrawl-posts-api-openapi.yml
  format: yaml
  label: AskCrawl Posts API
  slug: askcrawl-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-posts-api-openapi.yml
- filename: askcrawl-products-api-openapi.yml
  format: yaml
  label: AskCrawl Products API
  slug: askcrawl-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-products-api-openapi.yml
- filename: askcrawl-questions-api-openapi.yml
  format: yaml
  label: AskCrawl Questions API
  slug: askcrawl-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-questions-api-openapi.yml
- filename: askcrawl-reports-api-openapi.yml
  format: yaml
  label: AskCrawl Reports API
  slug: askcrawl-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-reports-api-openapi.yml
- filename: askcrawl-serp-api-openapi.yml
  format: yaml
  label: AskCrawl Serp API
  slug: askcrawl-serp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-serp-api-openapi.yml
- filename: askcrawl-sites-api-openapi.yml
  format: yaml
  label: AskCrawl Sites API
  slug: askcrawl-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-sites-api-openapi.yml
- filename: askcrawl-status-api-openapi.yml
  format: yaml
  label: AskCrawl Status API
  slug: askcrawl-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-status-api-openapi.yml
- filename: askcrawl-web-api-openapi.yml
  format: yaml
  label: AskCrawl Web API
  slug: askcrawl-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-web-api-openapi.yml
- filename: askcrawl-webhooks-api-openapi.yml
  format: yaml
  label: AskCrawl Webhooks API
  slug: askcrawl-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-webhooks-api-openapi.yml
consequence_counts:
  read: 38
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AskCrawl Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 45
overview: 'AskCrawl exposes 45 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AskCrawl
provider_slug: askcrawl
slug: askcrawl-agentic-access
source_filename: askcrawl-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: generated\nsource: openapi/askcrawl-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 38\n    acting: 7\n  by_consequence:\n    read: 38\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/serp/google/search\n  method: get\n  operationId: serp.google.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/serp/bing/search\n  method: get\n  operationId: serp.bing.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/serp/baidu/search\n\
  \  method: get\n  operationId: serp.baidu.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/serp/naver/search\n  method: get\n  operationId: serp.naver.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/serp/yahoo/search\n  method: get\n  operationId: serp.yahoo.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/serp/brave/search\n  method: get\n  operationId: serp.brave.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/douyin/search\n  method: get\n  operationId: sites.douyin.search\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/xiaohongshu/search\n  method: get\n  operationId: sites.xiaohongshu.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/wechat/search\n  method: get\n  operationId: sites.wechat.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/zhihu/search\n  method: get\n  operationId: sites.zhihu.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/bilibili/search\n  method: get\n  operationId: sites.bilibili.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/sites/weibo/search\n  method: get\n  operationId: sites.weibo.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/reddit/search\n  method: get\n  operationId: posts.reddit.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/reddit/get\n  method: get\n  operationId: posts.reddit.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/videos/youtube/search\n  method: get\n  operationId: videos.youtube.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/amazon/search\n  method: get\n  operationId:\
  \ products.amazon.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/walmart/search\n  method: get\n  operationId: products.walmart.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/web/pages/get\n  method: get\n  operationId: web.pages.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/web/screenshots/get\n  method: get\n  operationId: web.screenshots.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/links/targets/list\n  method: post\n  operationId: links.targets.list\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/questions/suggestions/list\n  method: get\n  operationId: questions.suggestions.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/questions/trends/history\n  method: get\n  operationId: questions.trends.history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/questions/volume/metrics\n  method: post\n  operationId: questions.volume.metrics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/questions/ai_volume/metrics\n  method: post\n  operationId: questions.ai_volume.metrics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/answers\n  method: post\n  operationId: answers.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/answers\n  method: get\n  operationId: answers.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/answers/quote\n  method: post\n  operationId: answers.quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/answers/{id}\n  method: get\n  operationId: answers.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/answers/{id}/evidence\n  method: get\n  operationId: answers.evidence.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}\n  method: get\n  operationId: jobs.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /v1/reports/visibility\n  method: post\n  operationId: reports.visibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reports/compare\n  method: post\n  operationId: reports.compare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/questions/from-answers\n  method: get\n  operationId: questions.from_answers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: get\n\
  \  operationId: account.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: usage.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls\n  method: get\n  operationId: calls.find\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls/{id}\n  method: get\n  operationId: calls.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls/{id}/result\n  method: get\n  operationId: calls.result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/status\n  method: get\n  operationId: status.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status/engines\n  method: get\n  operationId: status.engines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog\n  method: get\n  operationId: catalog.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/engines\n  method: get\n  operationId: catalog.engines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/capabilities\n  method: get\n  operationId: catalog.capabilities\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/errors\n  method: get\n  operationId: catalog.errors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/search\n  method: get\n  operationId: catalog.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/askcrawl/agentic-access/askcrawl-agentic-access.yml
summary_line: 45 operations · 7 acting
tags:
- AI Answers
- Data API
- Search
- Developer Tools
- Citations
---
