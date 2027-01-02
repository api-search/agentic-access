---
acting_count: 64
action_class_counts:
  acting: 64
  connected: 54
api_specs:
- filename: billingserv-com-checkout-api-openapi.yml
  format: yaml
  label: BillingServ Checkout API
  slug: billingserv-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-checkout-api-openapi.yml
- filename: billingserv-com-country-api-openapi.yml
  format: yaml
  label: BillingServ Country API
  slug: billingserv-com-country-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-country-api-openapi.yml
- filename: billingserv-com-county-api-openapi.yml
  format: yaml
  label: BillingServ County API
  slug: billingserv-com-county-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-county-api-openapi.yml
- filename: billingserv-com-currency-api-openapi.yml
  format: yaml
  label: BillingServ Currency API
  slug: billingserv-com-currency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-currency-api-openapi.yml
- filename: billingserv-com-customer-api-openapi.yml
  format: yaml
  label: BillingServ Customer API
  slug: billingserv-com-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-customer-api-openapi.yml
- filename: billingserv-com-domain-api-openapi.yml
  format: yaml
  label: BillingServ Domain API
  slug: billingserv-com-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-domain-api-openapi.yml
- filename: billingserv-com-group-api-openapi.yml
  format: yaml
  label: BillingServ Group API
  slug: billingserv-com-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-group-api-openapi.yml
- filename: billingserv-com-invoice-api-openapi.yml
  format: yaml
  label: BillingServ Invoice API
  slug: billingserv-com-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-invoice-api-openapi.yml
- filename: billingserv-com-licensing-api-openapi.yml
  format: yaml
  label: BillingServ Licensing API
  slug: billingserv-com-licensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-licensing-api-openapi.yml
- filename: billingserv-com-marketing-api-openapi.yml
  format: yaml
  label: BillingServ Marketing API
  slug: billingserv-com-marketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-marketing-api-openapi.yml
- filename: billingserv-com-module-api-openapi.yml
  format: yaml
  label: BillingServ Module API
  slug: billingserv-com-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-module-api-openapi.yml
- filename: billingserv-com-order-api-openapi.yml
  format: yaml
  label: BillingServ Order API
  slug: billingserv-com-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-order-api-openapi.yml
- filename: billingserv-com-package-api-openapi.yml
  format: yaml
  label: BillingServ Package API
  slug: billingserv-com-package-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-package-api-openapi.yml
- filename: billingserv-com-report-api-openapi.yml
  format: yaml
  label: BillingServ Report API
  slug: billingserv-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-report-api-openapi.yml
- filename: billingserv-com-setting-api-openapi.yml
  format: yaml
  label: BillingServ Setting API
  slug: billingserv-com-setting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-setting-api-openapi.yml
- filename: billingserv-com-support-api-openapi.yml
  format: yaml
  label: BillingServ Support API
  slug: billingserv-com-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-support-api-openapi.yml
- filename: billingserv-com-usage-api-openapi.yml
  format: yaml
  label: BillingServ Usage API
  slug: billingserv-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-usage-api-openapi.yml
- filename: billingserv-com-vpn-api-openapi.yml
  format: yaml
  label: BillingServ VPN API
  slug: billingserv-com-vpn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-vpn-api-openapi.yml
- filename: billingserv-com-webhooks-api-openapi.yml
  format: yaml
  label: BillingServ Webhooks API
  slug: billingserv-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 22
  read: 54
  write: 42
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: BillingServ Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout/create
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/delete-pay-method
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice/accept-quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice/capture-payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice/create-invoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice/create-quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice/delete-invoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice/delete-quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice/send-invoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice/send-invoice-reminder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice/update-invoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice/update-transaction
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /order/accept-order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /order/add-order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /order/cancel-order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /order/change-package
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /order/check-fraud
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /order/delete-order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /order/fraud-order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /order/pending-order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /setting/invoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /vpn/servers/deploy
operation_count: 118
overview: 'BillingServ exposes 118 API operations that an AI agent could call, of which 64 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 54 read, 42 write, and 22 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BillingServ
provider_slug: billingserv-com
slug: billingserv-com-agentic-access
source_filename: billingserv-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: generated\nsource: openapi/billingserv-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 118\n  by_action_class:\n    acting: 64\n    connected: 54\n  by_consequence:\n    physical: 22\n    write: 42\n    read: 54\n  human_in_the_loop_required: 0\noperations:\n- path: /checkout/create\n  method: post\n  operationId: POST_checkout_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domain/lookup\n  method:\
  \ post\n  operationId: POST_domain_lookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /country/get\n  method: get\n  operationId: GET_country_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /country/lists\n  method: get\n  operationId: GET_country_lists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /county/lists-by-country\n  method: get\n  operationId: GET_county_lists_by_country\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /currency/lists\n  method: get\n  operationId: GET_currency_lists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/add-credit\n  method: post\n  operationId: POST_customer_add_credit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/add-note\n  method: post\n  operationId: POST_customer_add_note\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/check\n  method: post\n  operationId: POST_customer_check\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/create\n  method: post\n  operationId: POST_customer_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/delete\n  method: post\n  operationId: POST_customer_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/delete-pay-method\n\
  \  method: post\n  operationId: POST_customer_delete_pay_method\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/get\n  method: get\n  operationId: GET_customer_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/get-credit\n  method: get\n  operationId: GET_customer_get_credit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/lists\n  method: get\n  operationId: GET_customer_lists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/reset-password\n  method: get\n  operationId: GET_customer_reset_password\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/update\n  method: post\n  operationId: POST_customer_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/accept-quote\n  method: post\n  operationId: POST_invoice_accept_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/capture-payment\n  method: post\n  operationId: POST_invoice_capture_payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/create-invoice\n  method: post\n  operationId: POST_invoice_create_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/create-quote\n  method: post\n  operationId: POST_invoice_create_quote\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/delete-invoice\n  method: post\n  operationId: POST_invoice_delete_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/delete-quote\n  method: post\n  operationId: POST_invoice_delete_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n   \
  \   exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/get-payment-method\n  method: get\n  operationId: GET_invoice_get_payment_method\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoice/get-transactions\n  method: get\n  operationId: GET_invoice_get_transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoice/lists\n  method: get\n  operationId: GET_invoice_lists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoice/statuses\n  method: get\n  operationId: GET_invoice_statuses\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoice/send-invoice\n  method: post\n  operationId: POST_invoice_send_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/send-invoice-reminder\n  method: post\n  operationId: POST_invoice_send_invoice_reminder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/update-invoice\n\
  \  method: post\n  operationId: POST_invoice_update_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/update-transaction\n  method: post\n  operationId: POST_invoice_update_transaction\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketing/create-discount\n  method: post\n  operationId: POST_marketing_create_discount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketing/delete-discount\n  method: post\n  operationId: POST_marketing_delete_discount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketing/get-discount\n  method: get\n  operationId: GET_marketing_get_discount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketing/lists\n  method: get\n  operationId: GET_marketing_lists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /marketing/update-discount\n  method: post\n  operationId: POST_marketing_update_discount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /meter-event\n  method: post\n  operationId: POST_meter_event\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /meter/{customer_id}/get/{order_id}\n  method: get\n  operationId: GET_meter_customer_id_get_order_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /module/activate-deactivate\n  method: post\n  operationId: POST_module_activate_deactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /module/get-module-configuration\n  method: get\n  operationId: GET_module_get_module_configuration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /order/accept-order\n  method: post\n  operationId: POST_order_accept_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /order/add-order\n  method: post\n  operationId: POST_order_add_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /order/available-package-changes\n  method: get\n  operationId: GET_order_available_package_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /order/cancel-order\n  method: post\n  operationId: POST_order_cancel_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /order/change-package\n  method: post\n  operationId: POST_order_change_package\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /order/check-fraud\n  method: post\n  operationId: POST_order_check_fraud\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /order/delete-order\n\
  \  method: post\n  operationId: POST_order_delete_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /order/fraud-order\n  method: post\n  operationId: POST_order_fraud_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /order/get-orders\n  method: get\n  operationId: GET_order_get_orders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /order/get-orders-by-status\n  method: get\n  operationId: GET_order_get_orders_by_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /order/statuses\n  method: get\n  operationId: GET_order_statuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /order/pending-order\n  method: post\n  operationId: POST_order_pending_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /order/preview-package-change\n  method: get\n  operationId: GET_order_preview_package_change\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /package/create\n  method: post\n  operationId: POST_package_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /package/delete\n  method: post\n  operationId: POST_package_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /package/get\n  method: get\n  operationId: GET_package_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /package/get-by-customer\n  method: get\n  operationId: GET_package_get_by_customer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /package/group/create\n  method: post\n  operationId: POST_package_group_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /package/group/delete\n  method: post\n  operationId: POST_package_group_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /package/group/get\n  method: get\n  operationId: GET_package_group_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /package/group/lists\n  method: get\n  operationId: GET_package_group_lists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /package/group/update\n  method: post\n  operationId: POST_package_group_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /package/lists\n  method: get\n  operationId: GET_package_lists\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /package/option/create\n  method: post\n  operationId: POST_package_option_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /package/option/delete\n  method: post\n  operationId: POST_package_option_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /package/option/get\n  method: get\n  operationId: GET_package_option_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /package/option/lists\n  method: get\n  operationId: GET_package_option_lists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /package/option/update\n  method: post\n  operationId: POST_package_option_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /package/show\n  method: get\n  operationId: GET_package_show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /package/update\n  method: post\n  operationId: POST_package_update\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /report/annual-sales\n  method: get\n  operationId: GET_report_annual_sales\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /report/customer-credit\n  method: get\n  operationId: GET_report_customer_credit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /report/customer-debt\n  method: get\n  operationId: GET_report_customer_debt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /report/customer-invoice\n  method: get\n  operationId: GET_report_customer_invoice\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /report/customer-receipt\n  method: get\n  operationId: GET_report_customer_receipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /report/package-leaderboard\n  method: get\n  operationId: GET_report_package_leaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /report/revenue-trend\n  method: get\n  operationId: GET_report_revenue_trend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /report/sales-by-customer\n  method: get\n  operationId: GET_report_sales_by_customer\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /report/sales-by-staff\n  method: get\n  operationId: GET_report_sales_by_staff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /setting/create-staff\n  method: post\n  operationId: POST_setting_create_staff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setting/create-tax-class\n  method: post\n  operationId: POST_setting_create_tax_class\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setting/create-tax-zone\n  method: post\n  operationId: POST_setting_create_tax_zone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setting/delete-staff\n  method: post\n  operationId: POST_setting_delete_staff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setting/delete-tax-class\n  method: post\n  operationId: POST_setting_delete_tax_class\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setting/delete-tax-zone\n  method: post\n  operationId: POST_setting_delete_tax_zone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setting/get-staff\n  method: get\n  operationId: GET_setting_get_staff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /setting/get-tax-class\n  method: get\n  operationId: GET_setting_get_tax_class\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /setting/get-tax-zone\n  method: get\n  operationId: GET_setting_get_tax_zone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /setting/invoice\n  method: post\n  operationId: POST_setting_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setting/invoice\n  method: get\n  operationId: GET_setting_invoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /setting/lists-staff\n  method: get\n  operationId: GET_setting_lists_staff\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /setting/lists-tax-class\n  method: get\n  operationId: GET_setting_lists_tax_class\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /setting/lists-tax-zone\n  method: get\n  operationId: GET_setting_lists_tax_zone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /setting/update-staff\n  method: post\n  operationId: POST_setting_update_staff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setting/update-tax-class\n  method: post\n\
  \  operationId: POST_setting_update_tax_class\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setting/update-tax-zone\n  method: post\n  operationId: POST_setting_update_tax_zone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vpn/branding/create\n  method: post\n  operationId: POST_vpn_branding_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /vpn/branding/get\n  method: get\n  operationId: GET_vpn_branding_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vpn/connection/get\n  method: post\n  operationId: POST_vpn_connection_get\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vpn/connections/list\n  method: get\n  operationId: GET_vpn_connections_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vpn/disconnect\n  method: post\n  operationId: POST_vpn_disconnect\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vpn/get/details\n  method: post\n  operationId: POST_vpn_get_details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vpn/servers/create\n  method: post\n  operationId: POST_vpn_servers_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vpn/servers/delete\n  method: post\n  operationId: POST_vpn_servers_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vpn/servers/deploy\n  method: post\n  operationId: POST_vpn_servers_deploy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vpn/servers/get\n  method: post\n  operationId: POST_vpn_servers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vpn/servers/list\n  method: get\n  operationId: GET_vpn_servers_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (35 KB total) ---\n# Full source: https://artifacts.apis.io/billingserv-com/agentic-access/billingserv-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/billingserv-com/agentic-access/billingserv-com-agentic-access.yml
summary_line: 118 operations · 64 acting
tags:
- Billing
- Invoicing
- Software-as-a-Service
- Payments
- Automation
---
