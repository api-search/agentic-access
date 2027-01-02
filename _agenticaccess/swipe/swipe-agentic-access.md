---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 29
api_specs:
- filename: swipe-customer-api-openapi.yml
  format: yaml
  label: Swipe Customer API
  slug: swipe-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-customer-api-openapi.yml
- filename: swipe-customer-v2-api-openapi.yml
  format: yaml
  label: Swipe Customer V2 API
  slug: swipe-customer-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-customer-v2-api-openapi.yml
- filename: swipe-document-api-openapi.yml
  format: yaml
  label: Swipe Document API
  slug: swipe-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-document-api-openapi.yml
- filename: swipe-document-v2-api-openapi.yml
  format: yaml
  label: Swipe Document V2 API
  slug: swipe-document-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-document-v2-api-openapi.yml
- filename: swipe-ewaybill-api-openapi.yml
  format: yaml
  label: Swipe Eway Bill API
  slug: swipe-ewaybill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-ewaybill-api-openapi.yml
- filename: swipe-expense-v2-api-openapi.yml
  format: yaml
  label: Swipe Expense V2 API
  slug: swipe-expense-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-expense-v2-api-openapi.yml
- filename: swipe-inventory-v2-api-openapi.yml
  format: yaml
  label: Swipe Inventory V2 API
  slug: swipe-inventory-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-inventory-v2-api-openapi.yml
- filename: swipe-payment-api-openapi.yml
  format: yaml
  label: Swipe Payment API
  slug: swipe-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-payment-api-openapi.yml
- filename: swipe-payment-v2-api-openapi.yml
  format: yaml
  label: Swipe Payment V2 API
  slug: swipe-payment-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-payment-v2-api-openapi.yml
- filename: swipe-product-api-openapi.yml
  format: yaml
  label: Swipe Product API
  slug: swipe-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-product-api-openapi.yml
- filename: swipe-product-v2-api-openapi.yml
  format: yaml
  label: Swipe Product V2 API
  slug: swipe-product-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-product-v2-api-openapi.yml
- filename: swipe-subscriptions-api-openapi.yml
  format: yaml
  label: Swipe Subscriptions API
  slug: swipe-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-subscriptions-api-openapi.yml
- filename: swipe-subscriptions-v2-api-openapi.yml
  format: yaml
  label: Swipe Subscriptions V2 API
  slug: swipe-subscriptions-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-subscriptions-v2-api-openapi.yml
- filename: swipe-utility-api-openapi.yml
  format: yaml
  label: Swipe Utility API
  slug: swipe-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-utility-api-openapi.yml
- filename: swipe-utility-v2-api-openapi.yml
  format: yaml
  label: Swipe Utility V2 API
  slug: swipe-utility-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-utility-v2-api-openapi.yml
- filename: swipe-vendor-v2-api-openapi.yml
  format: yaml
  label: Swipe Vendor V2 API
  slug: swipe-vendor-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-vendor-v2-api-openapi.yml
consequence_counts:
  physical: 7
  read: 29
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Swipe Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/doc
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/doc/{doc_hash_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/doc
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v2/doc/{doc_hash_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v2/doc/{doc_hash_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/payment
operation_count: 61
overview: 'Swipe exposes 61 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read, 25 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Swipe
provider_slug: swipe
slug: swipe-agentic-access
source_filename: swipe-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/swipe-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 61\n  by_action_class:\n    acting: 32\n    connected: 29\n  by_consequence:\n    write: 25\n    read: 29\n    physical: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/customer\n  method: post\n  operationId: post_customer_customer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customer\n  method: put\n  operationId: put_customer_customer\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customer/ledger\n  method: get\n  operationId: get_customer_ledger_customer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customer/list\n  method: get\n  operationId: get_customer_list_customer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customer/list\n  method: post\n  operationId: post_customer_list_customer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customer/{customer_id}\n  method: get\n  operationId: get_customer_customer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customer/{customer_id}\n  method: delete\n  operationId: delete_customer_customer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/doc\n  method: post\n  operationId: post_invoice_resource_document\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/doc/pdf/{doc_hash_id}\n  method: get\n  operationId: get_pdf_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/doc/{doc_hash_id}\n  method: delete\n  operationId: delete_cancel_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payment\n  method: post\n  operationId: post_payment_payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/product\n  method: post\n  operationId: post_product_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/product\n  method: put\n  operationId: put_product_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/product/list\n  method: get\n  operationId: get_item_list_product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/product/list\n  method: post\n  operationId: post_item_list_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/product/{item_id}\n  method: get\n  operationId: get_product_product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/product/{item_id}\n  method: delete\n  operationId: delete_product_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/subscriptions/list\n  method: get\n  operationId: get_transactions_subscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions/{subscription_hash_id}\n  method: get\n  operationId: get_subscription_subscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/utils/gstin/{gstin}\n  method: get\n  operationId: get_utils_utility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/customer\n  method: post\n  operationId: post_customer_customer_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/customer\n  method: put\n  operationId: put_customer_customer_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/customer/ledger\n  method: get\n  operationId: get_customer_ledger_customer_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/customer/list\n  method: get\n  operationId: get_customer_list_customer_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/customer/list\n  method: post\n  operationId: post_customer_list_customer_v2\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/customer/{customer_id}\n  method: get\n  operationId: get_customer_customer_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/customer/{customer_id}\n  method: delete\n  operationId: delete_customer_customer_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/doc\n  method: post\n  operationId: post_invoice_resource_document_v2\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/doc/list\n  method: get\n  operationId: get_transactions_document_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/doc/pdf/{doc_hash_id}\n  method: get\n  operationId: get_pdf_document_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/doc/{doc_hash_id}\n  method: get\n  operationId: get_invoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/doc/{doc_hash_id}\n\
  \  method: put\n  operationId: put_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/doc/{doc_hash_id}\n  method: delete\n  operationId: delete_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/ewaybill/pdf/{doc_hash_id}\n  method: get\n  operationId: get_pdf_ewaybill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v2/ewaybill/{doc_hash_id}\n  method: post\n  operationId: post_eway_bill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/expense\n  method: post\n  operationId: post_expense_resource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/expense/list\n  method: get\n  operationId: get_expense_transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/expense/pdf/{hash_id}\n  method:\
  \ get\n  operationId: get_expense_pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/expense/{hash_id}\n  method: get\n  operationId: get_expense\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/expense/{hash_id}\n  method: put\n  operationId: put_expense\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/expense/{hash_id}\n  method: delete\n  operationId: delete_expense\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/inventory/stock\n  method: post\n  operationId: post_inventory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/inventory/warehouses/list\n  method: get\n  operationId: get_warehouses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/payment\n  method: post\n  operationId: post_payment_payment_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/payment/list\n  method: get\n  operationId: get_timeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/product\n  method: post\n  operationId: post_product_product_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/product\n  method: put\n  operationId: put_product_product_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v2/product/list\n  method: get\n  operationId: get_item_list_product_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/product/list\n  method: post\n  operationId: post_item_list_product_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/product/{item_id}\n  method: get\n  operationId: get_product_product_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/product/{item_id}\n  method: delete\n  operationId: delete_product_product_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/subscriptions/list\n  method: get\n  operationId: get_transactions_subscriptions_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/subscriptions/{subscription_hash_id}\n  method: get\n  operationId: get_subscription_subscriptions_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/utils/gstin/{gstin}\n  method: get\n  operationId: get_utils_utility_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/vendor\n  method: post\n  operationId: post_vendor\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/vendor\n  method: put\n  operationId: put_vendor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/vendor/ledger\n  method: get\n  operationId: get_vendor_ledger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/vendor/list\n  method: get\n  operationId: get_vendor_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/vendor/list\n  method: post\n  operationId: post_vendor_list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/vendor/{vendor_id}\n  method: get\n  operationId: get_vendor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/vendor/{vendor_id}\n  method: delete\n  operationId: delete_vendor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/swipe/agentic-access/swipe-agentic-access.yml
summary_line: 61 operations · 32 acting
tags:
- Billing
- Invoicing
- Inventory
- Point-of-Sale
- GST
- E-Invoicing
- Payments
- Accounting
- Small Business
- India
- MCP
---
