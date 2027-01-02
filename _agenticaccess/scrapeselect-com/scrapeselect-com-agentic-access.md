---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 11
api_specs:
- filename: scrapeselect-com-alerts-api-openapi.yml
  format: yaml
  label: ScrapeSelect Alerts API
  slug: scrapeselect-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeselect-com/openapi/scrapeselect-com-alerts-api-openapi.yml
- filename: scrapeselect-com-catalog-api-openapi.yml
  format: yaml
  label: ScrapeSelect Catalog API
  slug: scrapeselect-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeselect-com/openapi/scrapeselect-com-catalog-api-openapi.yml
- filename: scrapeselect-com-changes-api-openapi.yml
  format: yaml
  label: ScrapeSelect Changes API
  slug: scrapeselect-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeselect-com/openapi/scrapeselect-com-changes-api-openapi.yml
- filename: scrapeselect-com-compare-api-openapi.yml
  format: yaml
  label: ScrapeSelect Compare API
  slug: scrapeselect-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeselect-com/openapi/scrapeselect-com-compare-api-openapi.yml
- filename: scrapeselect-com-estimate-api-openapi.yml
  format: yaml
  label: ScrapeSelect Estimate API
  slug: scrapeselect-com-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeselect-com/openapi/scrapeselect-com-estimate-api-openapi.yml
- filename: scrapeselect-com-meta-api-openapi.yml
  format: yaml
  label: ScrapeSelect Meta API
  slug: scrapeselect-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeselect-com/openapi/scrapeselect-com-meta-api-openapi.yml
- filename: scrapeselect-com-recommend-api-openapi.yml
  format: yaml
  label: ScrapeSelect Recommend API
  slug: scrapeselect-com-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeselect-com/openapi/scrapeselect-com-recommend-api-openapi.yml
- filename: scrapeselect-com-text-api-openapi.yml
  format: yaml
  label: ScrapeSelect Text API
  slug: scrapeselect-com-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeselect-com/openapi/scrapeselect-com-text-api-openapi.yml
consequence_counts:
  read: 11
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ScrapeSelect Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'ScrapeSelect exposes 16 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ScrapeSelect
provider_slug: scrapeselect-com
slug: scrapeselect-com-agentic-access
source_filename: scrapeselect-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/scrapeselect-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 11\n    acting: 5\n  by_consequence:\n    read: 11\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: health_api_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/providers\n  method: get\n  operationId: list_providers_api_v1_providers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/out/{provider_slug}\n  method: get\n  operationId: visit_provider_api_v1_out__provider_slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/providers/{provider_slug}\n  method: get\n  operationId: get_provider_api_v1_providers__provider_slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{provider_slug}/{product_slug}\n  method: get\n  operationId: get_product_api_v1_products__provider_slug___product_slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changes\n  method: get\n  operationId: list_changes_api_v1_changes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changes/{change_id}\n  method: get\n  operationId: get_change_api_v1_changes__change_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/estimate\n  method: post\n  operationId: estimate_api_v1_estimate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/recommend\n  method: post\n  operationId: recommend_stack_api_v1_recommend_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/compare\n  method: post\n  operationId: compare_api_v1_compare_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/providers/{provider_slug}/text\n  method: get\n  operationId: provider_as_text_api_v1_providers__provider_slug__text_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{provider_slug}/{product_slug}/text\n  method: get\n  operationId: product_as_text_api_v1_products__provider_slug___product_slug__text_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changes-text\n  method: get\n  operationId: changes_as_text_api_v1_changes_text_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alerts/subscribe\n  method: post\n  operationId: subscribe_api_v1_alerts_subscribe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/alerts/confirm\n  method: post\n  operationId: confirm_api_v1_alerts_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/alerts/unsubscribe\n  method: post\n  operationId: unsubscribe_api_v1_alerts_unsubscribe_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/scrapeselect-com/agentic-access/scrapeselect-com-agentic-access.yml
summary_line: 16 operations · 5 acting
tags:
- Web Scraping
- Infrastructure
---
