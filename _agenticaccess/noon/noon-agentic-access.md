---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 14
api_specs:
- filename: noon-analytics-api-openapi.yml
  format: yaml
  label: Noon Analytics API
  slug: noon-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-analytics-api-openapi.yml
- filename: noon-article-api-openapi.yml
  format: yaml
  label: Noon Article API
  slug: noon-article-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-article-api-openapi.yml
- filename: noon-category-api-openapi.yml
  format: yaml
  label: Noon Category API
  slug: noon-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-category-api-openapi.yml
- filename: noon-category-group-api-openapi.yml
  format: yaml
  label: Noon Category Group API
  slug: noon-category-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-category-group-api-openapi.yml
- filename: noon-faq-api-openapi.yml
  format: yaml
  label: Noon Faq API
  slug: noon-faq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-faq-api-openapi.yml
- filename: noon-feedback-api-openapi.yml
  format: yaml
  label: Noon Feedback API
  slug: noon-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-feedback-api-openapi.yml
- filename: noon-journey-api-openapi.yml
  format: yaml
  label: Noon Journey API
  slug: noon-journey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-journey-api-openapi.yml
- filename: noon-search-api-openapi.yml
  format: yaml
  label: Noon Search API
  slug: noon-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-search-api-openapi.yml
- filename: noon-system-api-openapi.yml
  format: yaml
  label: Noon System API
  slug: noon-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-system-api-openapi.yml
- filename: noon-ticket-api-openapi.yml
  format: yaml
  label: Noon Ticket API
  slug: noon-ticket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-ticket-api-openapi.yml
consequence_counts:
  read: 14
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Noon Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'Noon exposes 20 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Noon
provider_slug: noon
slug: noon-agentic-access
source_filename: noon-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 14\n    acting: 6\n  by_consequence:\n    read: 14\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /public/hc\n  method: get\n  operationId: health_check_public_hc_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/hc\n  method: get\n  operationId: health_check_api_api_public_hc_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/article/list\n\
  \  method: post\n  operationId: list_articles_api_article_list_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/article/get\n  method: post\n  operationId: get_article_api_article_get_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/article/view\n  method: post\n  operationId: view_article_api_article_view_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/category/list\n  method: post\n  operationId: list_categories_api_category_list_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/category/get\n  method: post\n  operationId: get_category_api_category_get_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/category-group/list\n  method: post\n  operationId: list_category_groups_api_category_group_list_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/faq/list\n  method: post\n  operationId: list_faq_api_faq_list_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/faq/section/get\n  method: post\n  operationId: get_faq_section_api_faq_section_get_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/ticket/create\n  method: post\n  operationId: create_ticket_api_ticket_create_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ticket/get\n  method: post\n  operationId: get_ticket_api_ticket_get_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ticket/list\n  method: post\n  operationId: list_tickets_api_ticket_list_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ticket/message/create\n  method: post\n  operationId: create_ticket_message_api_ticket_message_create_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ticket/message/list\n  method: post\n  operationId: list_ticket_messages_api_ticket_message_list_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/feedback\n  method: post\n  operationId: create_feedback_api_feedback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/analytics\n  method: post\n  operationId: log_event_api_analytics_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/search/quick\n  method: get\n  operationId: quick_search_api_search_quick_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search/quick/log\n  method: post\n  operationId: log_quick_search_api_search_quick_log_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/stage/list\n  method: post\n  operationId: list_stages_api_stage_list_post\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/noon/agentic-access/noon-agentic-access.yml
summary_line: 20 operations · 6 acting
tags:
- E-Commerce
- Marketplace
- Retail
- Online Shopping
- MENA
- Middle East
- United Arab Emirates
- Saudi Arabia
- Egypt
- Dubai
- Sellers
- Food Delivery
- Q-Commerce
- Grocery Delivery
- Payments
- Digital Wallet
- Logistics
- Last Mile Delivery
- Super App
---
