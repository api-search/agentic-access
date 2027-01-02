---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 19
api_specs:
- filename: birinchishop-uz-account-api-openapi.yml
  format: yaml
  label: Birinchi Shop Account API
  slug: birinchishop-uz-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-account-api-openapi.yml
- filename: birinchishop-uz-ads-api-openapi.yml
  format: yaml
  label: Birinchi Shop Ads API
  slug: birinchishop-uz-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-ads-api-openapi.yml
- filename: birinchishop-uz-ai-api-openapi.yml
  format: yaml
  label: Birinchi Shop AI API
  slug: birinchishop-uz-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-ai-api-openapi.yml
- filename: birinchishop-uz-events-api-openapi.yml
  format: yaml
  label: Birinchi Shop Events API
  slug: birinchishop-uz-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-events-api-openapi.yml
- filename: birinchishop-uz-links-api-openapi.yml
  format: yaml
  label: Birinchi Shop Links API
  slug: birinchishop-uz-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-links-api-openapi.yml
- filename: birinchishop-uz-meta-api-openapi.yml
  format: yaml
  label: Birinchi Shop Meta API
  slug: birinchishop-uz-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-meta-api-openapi.yml
- filename: birinchishop-uz-offers-api-openapi.yml
  format: yaml
  label: Birinchi Shop Offers API
  slug: birinchishop-uz-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-offers-api-openapi.yml
- filename: birinchishop-uz-orders-api-openapi.yml
  format: yaml
  label: Birinchi Shop Orders API
  slug: birinchishop-uz-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-orders-api-openapi.yml
- filename: birinchishop-uz-sandbox-api-openapi.yml
  format: yaml
  label: Birinchi Shop Sandbox API
  slug: birinchishop-uz-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-sandbox-api-openapi.yml
- filename: birinchishop-uz-stats-api-openapi.yml
  format: yaml
  label: Birinchi Shop Stats API
  slug: birinchishop-uz-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-stats-api-openapi.yml
- filename: birinchishop-uz-webhooks-api-openapi.yml
  format: yaml
  label: Birinchi Shop Webhooks API
  slug: birinchishop-uz-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 19
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Birinchi Shop Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sandbox/orders/{order_id}/status
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/{webhook_id}/test
operation_count: 30
overview: 'Birinchi Shop exposes 30 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 8 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Birinchi Shop
provider_slug: birinchishop-uz
slug: birinchishop-uz-agentic-access
source_filename: birinchishop-uz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/birinchishop-uz-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 19\n    acting: 11\n  by_consequence:\n    read: 19\n    write: 8\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - account:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /offers\n  method: get\n  operationId: listOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - offers:read\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /offers/{offer_id}\n  method: get\n  operationId: getOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - offers:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /links\n  method: get\n  operationId: listLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - links:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /links\n  method: post\n  operationId: createLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - links:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /links/{link_id}\n  method: get\n  operationId: getLink\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - links:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - orders:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: post\n  operationId: createOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - orders:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/orders/{order_id}/status\n  method: post\n  operationId: setTestOrderStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - orders:write\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{order_id}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - orders:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - stats:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/cohorts\n  method: get\n  operationId: getCohorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - stats:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/attribution\n  method: get\n  operationId:\
  \ getAttribution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - stats:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{order_id}/sale-chance\n  method: get\n  operationId: getOrderSaleChance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - insights:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights\n  method: get\n  operationId: getInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - insights:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ads/status\n  method: get\n  operationId: getAdsStatus\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ads/campaigns\n  method: get\n  operationId: listCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ads/campaigns/{campaign_id}/pause\n  method: post\n  operationId: pauseCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ads:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ads/campaigns/{campaign_id}/resume\n  method: post\n  operationId: resumeCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - ads:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ads/campaigns/{campaign_id}/budget\n  method: post\n  operationId: changeCampaignBudget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ads:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /actions/{action_id}\n  method: get\n  operationId: getAction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    scope:\n    - webhooks:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook_id}\n  method: patch\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook_id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - webhooks:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook_id}/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - webhooks:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook_id}/deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - webhooks:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n\
  \  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reference\n  method: get\n  operationId: getReference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/birinchishop-uz/agentic-access/birinchishop-uz-agentic-access.yml
summary_line: 30 operations · 11 acting
tags:
- Affiliate Marketing
- CPA Network
- E-Commerce
- Cash on Delivery
- Uzbekistan
- Webhook
- MCP
- A2A
- Lead Generation
- Company
---
