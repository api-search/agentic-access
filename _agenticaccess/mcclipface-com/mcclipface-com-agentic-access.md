---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 9
api_specs:
- filename: mcclipface-com-activity-api-openapi.yml
  format: yaml
  label: McClipFace Activity API
  slug: mcclipface-com-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-activity-api-openapi.yml
- filename: mcclipface-com-deals-api-openapi.yml
  format: yaml
  label: McClipFace Deals API
  slug: mcclipface-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-deals-api-openapi.yml
- filename: mcclipface-com-deeplink-api-openapi.yml
  format: yaml
  label: McClipFace Deeplink API
  slug: mcclipface-com-deeplink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-deeplink-api-openapi.yml
- filename: mcclipface-com-discover-api-openapi.yml
  format: yaml
  label: McClipFace Discover API
  slug: mcclipface-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-discover-api-openapi.yml
- filename: mcclipface-com-guide-api-openapi.yml
  format: yaml
  label: McClipFace Guide API
  slug: mcclipface-com-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-guide-api-openapi.yml
- filename: mcclipface-com-metrics-api-openapi.yml
  format: yaml
  label: McClipFace Metrics API
  slug: mcclipface-com-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-metrics-api-openapi.yml
- filename: mcclipface-com-reports-api-openapi.yml
  format: yaml
  label: McClipFace Reports API
  slug: mcclipface-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-reports-api-openapi.yml
- filename: mcclipface-com-shop-api-openapi.yml
  format: yaml
  label: McClipFace Shop API
  slug: mcclipface-com-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-shop-api-openapi.yml
- filename: mcclipface-com-stats-api-openapi.yml
  format: yaml
  label: McClipFace Stats API
  slug: mcclipface-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-stats-api-openapi.yml
- filename: mcclipface-com-version-api-openapi.yml
  format: yaml
  label: McClipFace Version API
  slug: mcclipface-com-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-version-api-openapi.yml
- filename: mcclipface-com-coupons-api-openapi.yml
  format: yaml
  label: McClipFace Coupons API
  slug: mcclipface-com-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-coupons-api-openapi.yml
consequence_counts:
  read: 9
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: McClipFace Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'McClipFace exposes 14 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: McClipFace
provider_slug: mcclipface-com
slug: mcclipface-com-agentic-access
source_filename: mcclipface-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/mcclipface-com-activity-api-openapi.yml, openapi/mcclipface-com-coupons-api-openapi.yml,\n  openapi/mcclipface-com-deals-api-openapi.yml, openapi/mcclipface-com-deeplink-api-openapi.yml,\n  openapi/mcclipface-com-discover-api-openapi.yml, openapi/mcclipface-com-guide-api-openapi.yml,\n  openapi/mcclipface-com-metrics-api-openapi.yml, openapi/mcclipface-com-reports-api-openapi.yml,\n  openapi/mcclipface-com-shop-api-openapi.yml, openapi/mcclipface-com-stats-api-openapi.yml,\n  openapi/mcclipface-com-version-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 9\n    acting: 5\n  by_consequence:\n    read: 9\n    write: 5\n  human_in_the_loop_required:\
  \ 0\noperations:\n- path: /api/activity/recent\n  method: get\n  operationId: getRecentActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/coupons\n  method: get\n  operationId: findCoupons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/deals\n  method: get\n  operationId: getDeals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/deeplink\n  method: post\n  operationId: buildDeepLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/discover\n  method: post\n  operationId: discoverDeals\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/guide\n  method: get\n  operationId: getGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guide/{section}.md\n  method: get\n  operationId: getGuideMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/metrics/usage\n  method: get\n  operationId: getUsageMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/reports/coupon\n  method: post\n  operationId: reportCoupon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reports/offer\n  method: post\n  operationId: reportOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reports/offer/batch\n  method: post\n  operationId: reportOfferBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /api/shop/proof\n  method: get\n  operationId: getShopProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/version\n  method: get\n  operationId: skillVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mcclipface-com/agentic-access/mcclipface-com-agentic-access.yml
summary_line: 14 operations · 5 acting
tags:
- Artificial Intelligence
- Shopping
- Coupons
- Deals
- Price Comparison
- Affiliates
- MCP
---
