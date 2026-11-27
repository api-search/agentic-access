---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 27
api_specs:
- filename: comunicate-eu-public-catalogue-api-openapi.yml
  format: yaml
  label: Comunicate.eu Public catalogue API
  slug: comunicate-eu-public-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-public-catalogue-api-openapi.yml
- filename: comunicate-eu-publications-api-openapi.yml
  format: yaml
  label: Comunicate.eu Publications API
  slug: comunicate-eu-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-publications-api-openapi.yml
- filename: comunicate-eu-writing-orders-api-openapi.yml
  format: yaml
  label: Comunicate.eu Writing orders API
  slug: comunicate-eu-writing-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-writing-orders-api-openapi.yml
- filename: comunicate-eu-articles-api-openapi.yml
  format: yaml
  label: Comunicate.eu Articles API
  slug: comunicate-eu-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-articles-api-openapi.yml
- filename: comunicate-eu-balance-and-reports-api-openapi.yml
  format: yaml
  label: Comunicate.eu Balance and reports API
  slug: comunicate-eu-balance-and-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-balance-and-reports-api-openapi.yml
- filename: comunicate-eu-campaigns-api-openapi.yml
  format: yaml
  label: Comunicate.eu Campaigns API
  slug: comunicate-eu-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-campaigns-api-openapi.yml
- filename: comunicate-eu-catalogue-api-openapi.yml
  format: yaml
  label: Comunicate.eu Catalogue API
  slug: comunicate-eu-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-catalogue-api-openapi.yml
- filename: comunicate-eu-checks-api-openapi.yml
  format: yaml
  label: Comunicate.eu Checks API
  slug: comunicate-eu-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-checks-api-openapi.yml
- filename: comunicate-eu-domain-audit-api-openapi.yml
  format: yaml
  label: Comunicate.eu Domain audit API
  slug: comunicate-eu-domain-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-domain-audit-api-openapi.yml
- filename: comunicate-eu-key-and-permissions-api-openapi.yml
  format: yaml
  label: Comunicate.eu Key and permissions API
  slug: comunicate-eu-key-and-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-key-and-permissions-api-openapi.yml
- filename: comunicate-eu-media-api-openapi.yml
  format: yaml
  label: Comunicate.eu Media API
  slug: comunicate-eu-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-media-api-openapi.yml
consequence_counts:
  physical: 2
  read: 27
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Comunicate.eu Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /partner/redactare
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /partner/redactare/{orderId}/anuleaza
operation_count: 39
overview: 'Comunicate.eu exposes 39 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read, 10 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Comunicate.eu
provider_slug: comunicate-eu
slug: comunicate-eu-agentic-access
source_filename: comunicate-eu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/comunicate-eu-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    connected: 27\n    acting: 12\n  by_consequence:\n    read: 27\n    write: 10\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /public/catalog\n  method: get\n  operationId: get__public_catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/plan\n  method: get\n  operationId: get__public_plan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/campaign-types\n\
  \  method: get\n  operationId: get__public_campaign_types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/stats\n  method: get\n  operationId: get__public_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/niches\n  method: get\n  operationId: get__public_niches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/niches/{slug}\n  method: get\n  operationId: get__public_niches_slug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/statistici-piata\n  method: get\n  operationId: get__public_statistici_piata\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/me\n  method: get\n  operationId: get_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/catalog\n  method: get\n  operationId: get_catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - CATALOG_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/catalog/{siteId}\n  method: get\n  operationId: get_catalog_siteId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - CATALOG_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/campaign-types\n  method: get\n  operationId: get_campaign_types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - CATALOG_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/articles\n  method: post\n  operationId: post_articles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ARTICLES_WRITE\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/articles\n  method: get\n  operationId: get_articles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ARTICLES_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/articles/import\n  method: post\n  operationId: post_articles_import\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ARTICLES_WRITE\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/articles/drive\n  method: get\n  operationId: get_articles_drive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ARTICLES_WRITE\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/articles/drive\n  method: post\n  operationId: post_articles_drive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ARTICLES_WRITE\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/articles/{articleId}\n  method: patch\n  operationId: patch_articles_articleId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ARTICLES_WRITE\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/articles/{articleId}\n  method: get\n  operationId: get_articles_articleId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ARTICLES_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/articles/{articleId}\n  method: delete\n  operationId: delete_articles_articleId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ARTICLES_WRITE\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/redactare\n  method: post\n  operationId: post_redactare\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    scope:\n    - ARTICLES_WRITE\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/redactare\n  method: get\n  operationId: get_redactare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ARTICLES_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/redactare/{orderId}\n  method: get\n  operationId: get_redactare_orderId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ARTICLES_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/redactare/{orderId}/anuleaza\n  method: post\n  operationId: post_redactare_orderId_anuleaza\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    scope:\n    - ARTICLES_WRITE\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/articles/{articleId}/seo\n  method: get\n  operationId: get_articles_articleId_seo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ARTICLES_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/articles/{articleId}/potrivire\n  method: get\n  operationId: get_articles_articleId_potrivire\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ARTICLES_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/articles/{articleId}/revisions\n  method: get\n  operationId: get_articles_articleId_revisions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ARTICLES_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/media\n  method: post\n  operationId: post_media\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - MEDIA_WRITE\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/publications\n  method: post\n  operationId: post_publications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - PUBLICATIONS_WRITE\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/publications\n  method: get\n  operationId: get_publications\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - PUBLICATIONS_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/publications/{publicationId}\n  method: get\n  operationId: get_publications_publicationId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - PUBLICATIONS_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/campaigns\n  method: get\n  operationId: get_campaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - CAMPAIGNS_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/campaigns\n  method: post\n  operationId: post_campaigns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - CAMPAIGNS_WRITE\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/campaigns/{campaignId}\n  method: get\n  operationId: get_campaigns_campaignId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - CAMPAIGNS_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/campaigns/{campaignId}\n  method: patch\n  operationId: patch_campaigns_campaignId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - CAMPAIGNS_WRITE\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/campaigns/{campaignId}\n  method: delete\n  operationId: delete_campaigns_campaignId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - CAMPAIGNS_WRITE\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/balance\n  method: get\n  operationId: get_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - BALANCE_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/reports/summary\n  method: get\n  operationId: get_reports_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - REPORTS_READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/reports/publications\n  method: get\n  operationId: get_reports_publications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - REPORTS_READ\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /partner/audit\n  method: get\n  operationId: get_audit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/comunicate-eu/agentic-access/comunicate-eu-agentic-access.yml
summary_line: 39 operations · 12 acting
tags:
- Company
- Press Releases
- Advertorials
- Content Marketing
- SEO
- Publishing
- Media Marketplace
- Romania
- MCP
- PR
- Media
- Link Building
- Open Data
- Webhook
- Authentication
---
