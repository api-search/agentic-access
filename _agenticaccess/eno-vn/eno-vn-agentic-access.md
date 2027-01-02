---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 15
api_specs:
- filename: eno-vn-ads-api-openapi.yml
  format: yaml
  label: eno.vn Ads API
  slug: eno-vn-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-ads-api-openapi.yml
- filename: eno-vn-analytics-api-openapi.yml
  format: yaml
  label: eno.vn Analytics API
  slug: eno-vn-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-analytics-api-openapi.yml
- filename: eno-vn-listings-api-openapi.yml
  format: yaml
  label: eno.vn Listings API
  slug: eno-vn-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-listings-api-openapi.yml
- filename: eno-vn-media-api-openapi.yml
  format: yaml
  label: eno.vn Media API
  slug: eno-vn-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-media-api-openapi.yml
- filename: eno-vn-oauth-api-openapi.yml
  format: yaml
  label: eno.vn OAuth API
  slug: eno-vn-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-oauth-api-openapi.yml
- filename: eno-vn-sandbox-api-openapi.yml
  format: yaml
  label: eno.vn Sandbox API
  slug: eno-vn-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-sandbox-api-openapi.yml
- filename: eno-vn-shop-api-openapi.yml
  format: yaml
  label: eno.vn Shop API
  slug: eno-vn-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-shop-api-openapi.yml
- filename: eno-vn-status-api-openapi.yml
  format: yaml
  label: eno.vn Status API
  slug: eno-vn-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-status-api-openapi.yml
- filename: eno-vn-webhooks-api-openapi.yml
  format: yaml
  label: eno.vn Webhooks API
  slug: eno-vn-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-webhooks-api-openapi.yml
consequence_counts:
  read: 15
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: eno.vn Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 32
overview: 'eno.vn exposes 32 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: eno.vn
provider_slug: eno-vn
slug: eno-vn-agentic-access
source_filename: eno-vn-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: generated\nsource: openapi/eno-vn-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 15\n    acting: 17\n  by_consequence:\n    read: 15\n    write: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /status\n  method: get\n  operationId: getApiStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: createAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shop\n  method: get\n  operationId: getShop\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - listings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shop\n  method: patch\n  operationId: updateShop\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listings\n  method: get\n  operationId: listListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - listings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings\n  method: post\n  operationId: createListing\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listings/{id}\n  method: get\n  operationId: getListing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - listings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/{id}\n  method: patch\n  operationId: updateListing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listings/{id}\n  method: delete\n  operationId: deleteListing\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listings/{id}/status\n  method: post\n  operationId: setListingStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listings/{id}/confirm\n  method: post\n  operationId: confirmListing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listings/bulk\n  method: post\n  operationId: bulkCreateListings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listings/sync\n  method: post\n  operationId: syncListings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media\n  method: post\n  operationId: uploadMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - media:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analytics/summary\n  method: get\n  operationId: getAnalyticsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/listings\n  method: get\n  operationId: listListingAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ads/offer\n  method: get\n  operationId: getAdOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ads\n  method: post\n  operationId: buyAd\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ads\n  method: get\n  operationId: listAds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ads/{id}/stats\n  method: get\n  operationId: getAdStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - listings:read\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox\n  method: get\n  operationId: getSandbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sandbox/keys\n\
  \  method: post\n  operationId: createSandboxKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/listings\n  method: get\n  operationId: listSandboxListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sandbox/listings\n  method: post\n  operationId: createSandboxListing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/listings/{id}\n  method: get\n  operationId: getSandboxListing\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sandbox/listings/{id}\n  method: patch\n  operationId: updateSandboxListing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/categories\n  method: get\n  operationId: listSandboxCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sandbox/exports\n  method: post\n  operationId: startSandboxExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/exports/{jobId}\n  method: get\n  operationId: getSandboxExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/eno-vn/agentic-access/eno-vn-agentic-access.yml
summary_line: 32 operations · 17 acting
tags:
- Company
- Marketplace
- Classifieds
- Vietnam
- Expat
---
