---
acting_count: 103
action_class_counts:
  acting: 103
  connected: 55
api_specs:
- filename: gramgpt-io-accounts-api-openapi.yml
  format: yaml
  label: GramGPT Accounts API
  slug: gramgpt-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-accounts-api-openapi.yml
- filename: gramgpt-io-blacklists-api-openapi.yml
  format: yaml
  label: GramGPT Blacklists API
  slug: gramgpt-io-blacklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-blacklists-api-openapi.yml
- filename: gramgpt-io-history-api-openapi.yml
  format: yaml
  label: GramGPT History API
  slug: gramgpt-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-history-api-openapi.yml
- filename: gramgpt-io-marketplace-api-openapi.yml
  format: yaml
  label: GramGPT Marketplace API
  slug: gramgpt-io-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-marketplace-api-openapi.yml
- filename: gramgpt-io-me-api-openapi.yml
  format: yaml
  label: GramGPT Me API
  slug: gramgpt-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-me-api-openapi.yml
- filename: gramgpt-io-media-api-openapi.yml
  format: yaml
  label: GramGPT Media API
  slug: gramgpt-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-media-api-openapi.yml
- filename: gramgpt-io-meta-api-openapi.yml
  format: yaml
  label: GramGPT Meta API
  slug: gramgpt-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-meta-api-openapi.yml
- filename: gramgpt-io-parsing-api-openapi.yml
  format: yaml
  label: GramGPT Parsing API
  slug: gramgpt-io-parsing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-parsing-api-openapi.yml
- filename: gramgpt-io-photos-api-openapi.yml
  format: yaml
  label: GramGPT Photos API
  slug: gramgpt-io-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-photos-api-openapi.yml
- filename: gramgpt-io-prompts-api-openapi.yml
  format: yaml
  label: GramGPT Prompts API
  slug: gramgpt-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-prompts-api-openapi.yml
- filename: gramgpt-io-proxies-api-openapi.yml
  format: yaml
  label: GramGPT Proxies API
  slug: gramgpt-io-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-proxies-api-openapi.yml
- filename: gramgpt-io-reminder-templates-api-openapi.yml
  format: yaml
  label: GramGPT Reminder Templates API
  slug: gramgpt-io-reminder-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-reminder-templates-api-openapi.yml
- filename: gramgpt-io-stats-api-openapi.yml
  format: yaml
  label: GramGPT Stats API
  slug: gramgpt-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-stats-api-openapi.yml
- filename: gramgpt-io-tasks-api-openapi.yml
  format: yaml
  label: GramGPT Tasks API
  slug: gramgpt-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-tasks-api-openapi.yml
- filename: gramgpt-io-tools-api-openapi.yml
  format: yaml
  label: GramGPT Tools API
  slug: gramgpt-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-tools-api-openapi.yml
- filename: gramgpt-io-webhooks-api-openapi.yml
  format: yaml
  label: GramGPT Webhooks API
  slug: gramgpt-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 14
  read: 55
  safety-critical: 3
  write: 86
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: GramGPT Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/tools/delete_dialog/
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/tools/launch_account_op/
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/tools/mark_account_dead/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/accounts/auth/start/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/marketplace/orders/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v1/marketplace/orders/{order_id}/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/marketplace/orders/{order_id}/export/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/media/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/check_account_ggr/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/get_account_activity/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/launch_spam_pm/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/pick_healthy_accounts/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/reply_in_dm/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/send_media/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/send_reaction/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/send_typing/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/set_folder_order/
operation_count: 158
overview: 'GramGPT exposes 158 API operations that an AI agent could call, of which 103 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 55 read, 86 write, 14 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GramGPT
provider_slug: gramgpt-io
slug: gramgpt-io-agentic-access
source_filename: gramgpt-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/gramgpt-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 158\n  by_action_class:\n    connected: 55\n    acting: 103\n  by_consequence:\n    read: 55\n    write: 86\n    physical: 14\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /api/v1/accounts/\n  method: get\n  operationId: accounts_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{id}/\n  method: get\n  operationId: accounts_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/accounts/{id}/ggr/\n  method: get\n  operationId: accounts_ggr_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/import-tdata/\n  method: post\n  operationId: accounts_import_tdata_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/sessions/export/\n  method: post\n  operationId: sessions_export_start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/accounts/sessions/export/{export_id}/\n  method: get\n  operationId: sessions_export_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/blacklists/\n  method: get\n  operationId: blacklists_catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/blacklists/{kind}/\n  method: get\n  operationId: blacklists_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/blacklists/{kind}/\n  method: post\n  operationId: blacklists_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/blacklists/{kind}/\n  method: delete\n  operationId: blacklists_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/changelog/\n  method: get\n  operationId: changelog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/history/\n  method: get\n  operationId: history_catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/history/{module}/\n  method: get\n  operationId: history_export\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/marketplace/buy/\n  method: post\n  operationId: marketplace_buy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/marketplace/catalog/\n  method: get\n  operationId: marketplace_catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/marketplace/complaints/\n  method: get\n  operationId: marketplace_complaints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/marketplace/eligibility/\n  method: post\n  operationId:\
  \ marketplace_eligibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/marketplace/exchange/\n  method: get\n  operationId: marketplace_exchange_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/marketplace/exchange/buy/\n  method: post\n  operationId: marketplace_exchange_buy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/marketplace/exchange/orders/{order_id}/\n  method: get\n  operationId:\
  \ marketplace_exchange_order\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/marketplace/listings/\n  method: get\n  operationId: marketplace_listings_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/marketplace/listings/\n  method: post\n  operationId: marketplace_listings_publish\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/marketplace/listings/{listing_id}/\n  method: patch\n  operationId: marketplace_listing_reprice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/marketplace/listings/{listing_id}/\n  method: delete\n  operationId: marketplace_listing_unlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/marketplace/orders/\n  method: get\n  operationId: marketplace_orders_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/marketplace/orders/\n  method: post\n  operationId: marketplace_orders_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/marketplace/orders/{order_id}/\n  method: get\n  operationId: marketplace_order_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/marketplace/orders/{order_id}/\n  method: delete\n  operationId: marketplace_order_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/marketplace/orders/{order_id}/export/\n  method: post\n  operationId: marketplace_order_export\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/marketplace/pick/\n  method: get\n  operationId: marketplace_pick\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/marketplace/purchases/\n  method: get\n  operationId: marketplace_purchases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/marketplace/sales/\n  method: get\n  operationId: marketplace_sales\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/marketplace/stock/\n  method: get\n  operationId:\
  \ marketplace_stock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/\n  method: get\n  operationId: me_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/media/\n  method: post\n  operationId: media_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/parsing/db/\n  method: get\n  operationId: channel_db_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/parsing/db/filters/\n  method: get\n  operationId: channel_db_filters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/photos/\n  method: get\n  operationId: photos_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/photos/\n  method: post\n  operationId: photos_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/photos/{id}/\n  method: get\n  operationId: photos_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/photos/{id}/\n  method: delete\n  operationId: photos_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/photos/{id}/use/\n  method: post\n  operationId: photos_use_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/photos/bulk-delete/\n  method: post\n  operationId: photos_bulk_delete_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/photos/bulk-update/\n  method: post\n  operationId: photos_bulk_update_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/photos/quota/\n  method: get\n  operationId: photos_quota_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/photos/random/\n  method: get\n  operationId: photos_random_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/\n  method: get\n  operationId: projects_list\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompts/\n  method: get\n  operationId: prompts_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompts/\n  method: post\n  operationId: prompts_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/prompts/{id}/\n  method: get\n  operationId: prompts_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompts/{id}/\n  method: patch\n  operationId: prompts_partial_update\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/proxies/\n  method: get\n  operationId: proxies_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/proxies/attach/\n  method: post\n  operationId: proxies_attach\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/proxies/check/\n  method: post\n  operationId: proxies_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/proxies/detach/\n  method: post\n  operationId: proxies_detach\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/proxies/shop/buy/\n  method: post\n  operationId: proxy_shop_buy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/proxies/shop/catalog/\n  method: get\n  operationId: proxy_shop_catalog\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/proxies/shop/purchases/\n  method: get\n  operationId: proxy_shop_purchases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/proxies/shop/quote/\n  method: get\n  operationId: proxy_shop_quote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/proxies/shop/renew/\n  method: post\n  operationId: proxy_shop_renew\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/proxies/shop/renew-quote/\n\
  \  method: post\n  operationId: proxy_shop_renew_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reminder-templates/{utility}/\n  method: get\n  operationId: reminder_templates_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reminder-templates/{utility}/{lang}/\n  method: get\n  operationId: reminder_templates_lang_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reminder-templates/{utility}/{lang}/\n  method: post\n  operationId: reminder_templates_lang_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reminder-templates/{utility}/{lang}/\n  method: put\n  operationId: reminder_templates_lang_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reminder-templates/{utility}/{lang}/\n  method: delete\n  operationId: reminder_templates_lang_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /api/v1/reminder-templates/{utility}/{lang}/{id}/\n  method: get\n  operationId: reminder_template_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reminder-templates/{utility}/{lang}/{id}/\n  method: put\n  operationId: reminder_template_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reminder-templates/{utility}/{lang}/{id}/\n  method: delete\n  operationId: reminder_template_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reminder-templates/{utility}/{lang}/{id}/album/\n  method: post\n  operationId: reminder_template_album_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reminder-templates/{utility}/{lang}/{id}/album/\n  method: delete\n  operationId: reminder_template_album_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reminder-templates/{utility}/{lang}/{id}/media/\n  method: get\n  operationId: reminder_template_media_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reminder-templates/{utility}/{lang}/{id}/media/\n  method: post\n  operationId: reminder_template_media_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reminder-templates/{utility}/{lang}/{id}/media/\n  method: delete\n  operationId: reminder_template_media_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/roles/\n  method: get\n  operationId: roles_list\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats/accounts/\n  method: get\n  operationId: stats_accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats/activity/\n  method: get\n  operationId: stats_activity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tasks/\n  method: get\n  operationId: task_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tasks/{task_id}/\n  method: get\n  operationId: tasks_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/v1/tasks/{task_id}/logs/\n  method: get\n  operationId: task_logs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tasks/{task_id}/results/\n  method: get\n  operationId: task_results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/\n  method: get\n  operationId: tools_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/\n  method: get\n  operationId: webhooks_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/\n  method: post\n  operationId: webhooks_create\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/\n  method: get\n  operationId: webhooks_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{id}/\n  method: patch\n  operationId: webhooks_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/\n  method: delete\n  operationId: webhooks_destroy\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/deliveries/\n  method: get\n  operationId: webhooks_deliveries_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{id}/deliveries/{delivery_id}/redeliver/\n  method: post\n  operationId: webhooks_deliveries_redeliver_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/auth/start/\n  method: post\n  operationId: account_auth_start\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/auth/verify/\n  method: post\n  operationId: account_auth_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/auth/cancel/\n  method: post\n  operationId: account_auth_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/tools/add_channels_to_blacklist/\n  method: post\n  operationId: tool_add_channels_to_blacklist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/add_targets/\n  method: post\n  operationId: tool_add_targets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/block_peer/\n  method: post\n  operationId: tool_block_peer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/cancel_task/\n  method: post\n  operationId: tool_cancel_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/check_account_ggr/\n  method: post\n  operationId: tool_check_account_ggr\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/check_balance/\n  method: post\n  operationId:\
  \ tool_check_balance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/click_button/\n  method: post\n  operationId: tool_click_button\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/delete_accounts/\n  method: post\n  operationId: tool_delete_accounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /api/v1/tools/delete_dialog/\n  method: post\n  operationId: tool_delete_dialog\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/tools/delete_messages/\n  method: post\n  operationId: tool_delete_messages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/edit_message/\n  method: post\n  operationId: tool_edit_message\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/get_account_activity/\n  method: post\n  operationId: tool_get_account_activity\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/get_account_detail/\n  method: post\n  operationId: tool_get_account_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/get_dialog/\n  method: post\n  operationId: tool_get_dialog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/get_media/\n  method: post\n  operationId: tool_get_media\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/get_module_guide/\n  method: post\n  operationId: tool_get_module_guide\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (49 KB total) ---\n# Full source:\
  \ https://artifacts.apis.io/gramgpt-io/agentic-access/gramgpt-io-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/gramgpt-io/agentic-access/gramgpt-io-agentic-access.yml
summary_line: 158 operations · 103 acting · 3 human-in-the-loop
tags:
- Company
- Telegram
- Social Media Automation
- Marketing Automation
- Artificial Intelligence
- MCP
- Messaging
---
