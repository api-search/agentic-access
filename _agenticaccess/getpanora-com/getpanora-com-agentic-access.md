---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 32
api_specs:
- filename: getpanora-com-addresses-api-openapi.yml
  format: yaml
  label: Panora Addresses API
  slug: getpanora-com-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpanora-com/openapi/getpanora-com-addresses-api-openapi.yml
- filename: getpanora-com-api-keys-api-openapi.yml
  format: yaml
  label: Panora API Keys API
  slug: getpanora-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpanora-com/openapi/getpanora-com-api-keys-api-openapi.yml
- filename: getpanora-com-customers-api-openapi.yml
  format: yaml
  label: Panora Customers API
  slug: getpanora-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpanora-com/openapi/getpanora-com-customers-api-openapi.yml
- filename: getpanora-com-emails-api-openapi.yml
  format: yaml
  label: Panora Emails API
  slug: getpanora-com-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpanora-com/openapi/getpanora-com-emails-api-openapi.yml
- filename: getpanora-com-files-api-openapi.yml
  format: yaml
  label: Panora Files API
  slug: getpanora-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpanora-com/openapi/getpanora-com-files-api-openapi.yml
- filename: getpanora-com-inventory-items-api-openapi.yml
  format: yaml
  label: Panora Inventory Items API
  slug: getpanora-com-inventory-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpanora-com/openapi/getpanora-com-inventory-items-api-openapi.yml
- filename: getpanora-com-metrics-api-openapi.yml
  format: yaml
  label: Panora Metrics API
  slug: getpanora-com-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpanora-com/openapi/getpanora-com-metrics-api-openapi.yml
- filename: getpanora-com-pricing-exceptions-api-openapi.yml
  format: yaml
  label: Panora Pricing Exceptions API
  slug: getpanora-com-pricing-exceptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpanora-com/openapi/getpanora-com-pricing-exceptions-api-openapi.yml
- filename: getpanora-com-purchase-orders-api-openapi.yml
  format: yaml
  label: Panora Purchase Orders API
  slug: getpanora-com-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpanora-com/openapi/getpanora-com-purchase-orders-api-openapi.yml
- filename: getpanora-com-quotes-api-openapi.yml
  format: yaml
  label: Panora Quotes API
  slug: getpanora-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpanora-com/openapi/getpanora-com-quotes-api-openapi.yml
- filename: getpanora-com-signals-api-openapi.yml
  format: yaml
  label: Panora Signals API
  slug: getpanora-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpanora-com/openapi/getpanora-com-signals-api-openapi.yml
- filename: getpanora-com-users-api-openapi.yml
  format: yaml
  label: Panora Users API
  slug: getpanora-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpanora-com/openapi/getpanora-com-users-api-openapi.yml
- filename: getpanora-com-webhooks-api-openapi.yml
  format: yaml
  label: Panora Webhooks API
  slug: getpanora-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpanora-com/openapi/getpanora-com-webhooks-api-openapi.yml
- filename: getpanora-com-health-checks-api-openapi.yml
  format: yaml
  label: Panora Health Checks API
  slug: getpanora-com-health-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpanora-com/openapi/getpanora-com-health-checks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 32
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Panora Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /purchase_orders/emails/webhooks/email_agent
operation_count: 45
overview: 'Panora exposes 45 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read, 12 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Panora
provider_slug: getpanora-com
slug: getpanora-com-agentic-access
source_filename: getpanora-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/getpanora-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 32\n    acting: 13\n  by_consequence:\n    read: 32\n    write: 12\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: read_root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: read_health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /refresh-openapi\n\
  \  method: get\n  operationId: refresh_openapi_refresh_openapi_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/login\n  method: post\n  operationId: login_user_users_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users\n  method: post\n  operationId: create_user_users_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{id_user}\n  method: get\n  operationId: get_user_by_id_users__id_user__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id_user}\n  method: patch\n  operationId: update_user_users__id_user__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api_keys\n  method: get\n  operationId: list_api_keys_api_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api_keys\n  method: post\n  operationId: create_api_key_api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quotes\n  method: get\n  operationId: list_quotes_quotes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes/{id_quote}\n  method: get\n  operationId: get_quote_quotes__id_quote__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes/{id_quote}\n  method: patch\n  operationId: update_quote_quotes__id_quote__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers\n  method: get\n  operationId: list_customers_customers_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers\n  method: post\n  operationId: create_customer_customers_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{id_customer}\n  method: get\n  operationId: get_customer_customers__id_customer__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{id_customer}\n  method: patch\n  operationId: update_customer_customers__id_customer__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /metrics/dashboard\n  method: get\n  operationId: get_dashboard_metrics_metrics_dashboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files\n  method: get\n  operationId: list_files_files_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files\n  method: post\n  operationId: upload_file_files_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/{file_id}\n  method: get\n\
  \  operationId: get_file_by_id_files__file_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files/{file_id}/download\n  method: get\n  operationId: get_file_download_url_files__file_id__download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /addresses\n  method: get\n  operationId: list_addresses_addresses_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /addresses/{id_address}\n  method: get\n  operationId: get_address_addresses__id_address__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /purchase_orders\n  method: get\n  operationId: list_purchase_orders_purchase_orders_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /purchase_orders/{id_purchase_order}\n  method: get\n  operationId: get_purchase_order_purchase_orders__id_purchase_order__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inventory_items/search\n  method: get\n  operationId: search_inventory_inventory_items_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inventory_items/search/autocomplete\n  method: get\n  operationId: autocomplete_inventory_items_search_autocomplete_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inventory_items/search/semantic\n\
  \  method: get\n  operationId: semantic_search_inventory_items_search_semantic_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inventory_items/search/hybrid\n  method: get\n  operationId: hybrid_search_inventory_items_search_hybrid_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inventory_items\n  method: get\n  operationId: list_inventory_items_inventory_items_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inventory_items/{id_inventory_item}\n  method: get\n  operationId: get_inventory_item_inventory_items__id_inventory_item__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /pricing_exceptions\n  method: get\n  operationId: list_pricing_exceptions_pricing_exceptions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing_exceptions\n  method: post\n  operationId: create_pricing_exception_endpoint_pricing_exceptions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pricing_exceptions/{id_pricing_exception}\n  method: get\n  operationId: get_pricing_exception_pricing_exceptions__id_pricing_exception__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals/{id_signal}/actions\n\
  \  method: post\n  operationId: create_signal_action_signals__id_signal__actions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signals/{id_signal}/actions/{id_action}\n  method: get\n  operationId: get_signal_action_signals__id_signal__actions__id_action__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals\n  method: get\n  operationId: list_signals_signals_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals/{id_signal}\n  method: get\n  operationId: get_signal_signals__id_signal__get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emails\n  method: get\n  operationId: list_emails_emails_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emails/{id_email}\n  method: get\n  operationId: get_email_emails__id_email__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: list_webhooks_webhooks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: create_webhook_webhooks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id_webhook}\n  method: get\n  operationId: get_webhook_webhooks__id_webhook__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /purchase_orders/emails/webhooks/email_agent\n  method: post\n  operationId: purchase_orders_email_webhook_purchase_orders_emails_webhooks_email_agent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pricing_exceptions/tools/chat\n  method: post\n  operationId: create_pricing_exception_from_chat_pricing_exceptions_tools_chat_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/getpanora-com/agentic-access/getpanora-com-agentic-access.yml
summary_line: 45 operations · 13 acting
tags:
- Company
- Purchase Orders
- Order Automation
- Artificial Intelligence
- ERP
- Distribution
- Supply Chain
- Y Combinator
---
