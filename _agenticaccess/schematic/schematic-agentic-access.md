---
acting_count: 96
action_class_counts:
  acting: 96
  connected: 122
api_specs:
- filename: schematic-accounts-api-openapi.yml
  format: yaml
  label: Schematic Accounts API
  slug: schematic-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-accounts-api-openapi.yml
- filename: schematic-billing-api-openapi.yml
  format: yaml
  label: Schematic Billing API
  slug: schematic-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-billing-api-openapi.yml
- filename: schematic-checkout-api-openapi.yml
  format: yaml
  label: Schematic Checkout API
  slug: schematic-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-checkout-api-openapi.yml
- filename: schematic-companies-api-openapi.yml
  format: yaml
  label: Schematic Companies API
  slug: schematic-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-companies-api-openapi.yml
- filename: schematic-components-api-openapi.yml
  format: yaml
  label: Schematic Components API
  slug: schematic-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-components-api-openapi.yml
- filename: schematic-componentspublic-api-openapi.yml
  format: yaml
  label: Schematic Componentspublic API
  slug: schematic-componentspublic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-componentspublic-api-openapi.yml
- filename: schematic-credits-api-openapi.yml
  format: yaml
  label: Schematic Credits API
  slug: schematic-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-credits-api-openapi.yml
- filename: schematic-entitlements-api-openapi.yml
  format: yaml
  label: Schematic Entitlements API
  slug: schematic-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-entitlements-api-openapi.yml
- filename: schematic-events-api-openapi.yml
  format: yaml
  label: Schematic Events API
  slug: schematic-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-events-api-openapi.yml
- filename: schematic-features-api-openapi.yml
  format: yaml
  label: Schematic Features API
  slug: schematic-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-features-api-openapi.yml
- filename: schematic-insights-api-openapi.yml
  format: yaml
  label: Schematic Insights API
  slug: schematic-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-insights-api-openapi.yml
- filename: schematic-planbundle-api-openapi.yml
  format: yaml
  label: Schematic Planbundle API
  slug: schematic-planbundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-planbundle-api-openapi.yml
- filename: schematic-plangroups-api-openapi.yml
  format: yaml
  label: Schematic Plangroups API
  slug: schematic-plangroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-plangroups-api-openapi.yml
- filename: schematic-planmigrations-api-openapi.yml
  format: yaml
  label: Schematic Planmigrations API
  slug: schematic-planmigrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-planmigrations-api-openapi.yml
- filename: schematic-plans-api-openapi.yml
  format: yaml
  label: Schematic Plans API
  slug: schematic-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-plans-api-openapi.yml
- filename: schematic-scheduledcheckout-api-openapi.yml
  format: yaml
  label: Schematic Scheduledcheckout API
  slug: schematic-scheduledcheckout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-scheduledcheckout-api-openapi.yml
- filename: schematic-webhooks-api-openapi.yml
  format: yaml
  label: Schematic Webhooks API
  slug: schematic-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-webhooks-api-openapi.yml
- filename: schematic-access-tokens-api-openapi.yml
  format: yaml
  label: Schematic Access Tokens API
  slug: schematic-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-access-tokens-api-openapi.yml
- filename: schematic-data-exports-api-openapi.yml
  format: yaml
  label: Schematic Data Exports API
  slug: schematic-data-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-data-exports-api-openapi.yml
- filename: schematic-integrations-api-api-openapi.yml
  format: yaml
  label: Schematic Integrations API
  slug: schematic-integrations-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-integrations-api-api-openapi.yml
consequence_counts:
  physical: 10
  read: 122
  safety-critical: 3
  write: 83
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Schematic Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /company-overrides
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /company-overrides/{company_override_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /company-overrides/{company_override_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/payment-methods
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout-internal
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout-internal/data
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout-internal/preview
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /manage-plan
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /manage-plan/subscription/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /scheduled-checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /scheduled-checkout/{scheduled_checkout_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /subscription/{subscription_id}/edit-trial-end
operation_count: 218
overview: 'Schematic exposes 218 API operations that an AI agent could call, of which 96 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 122 read, 83 write, 10 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Schematic
provider_slug: schematic
slug: schematic-agentic-access
source_filename: schematic-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/schematic-access-tokens-api-openapi.yml, openapi/schematic-accounts-api-openapi.yml,\n  openapi/schematic-billing-api-openapi.yml, openapi/schematic-checkout-api-openapi.yml, openapi/schematic-companies-api-openapi.yml,\n  openapi/schematic-components-api-openapi.yml, openapi/schematic-componentspublic-api-openapi.yml,\n  openapi/schematic-credits-api-openapi.yml, openapi/schematic-data-exports-api-openapi.yml,\n  openapi/schematic-entitlements-api-openapi.yml, openapi/schematic-events-api-openapi.yml,\n  openapi/schematic-features-api-openapi.yml, openapi/schematic-insights-api-openapi.yml, openapi/schematic-integrations-api-api-openapi.yml,\n  openapi/schematic-planbundle-api-openapi.yml, openapi/schematic-plangroups-api-openapi.yml,\n  openapi/schematic-planmigrations-api-openapi.yml, openapi/schematic-plans-api-openapi.yml,\n  openapi/schematic-scheduledcheckout-api-openapi.yml, openapi/schematic-webhooks-api-openapi.yml\n\
  description: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 218\n  by_action_class:\n    acting: 96\n    connected: 122\n  by_consequence:\n    write: 83\n    read: 122\n    physical: 10\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /temporary-access-tokens\n  method: post\n  operationId: issueTemporaryAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account-members\n  method: get\n  operationId: listAccountMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account-members/{account_member_id}\n  method: get\n  operationId: getAccountMember\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/{api_key_id}\n  method: get\n  operationId: getApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys/{api_key_id}\n  method: put\n  operationId: updateApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/{api_key_id}\n  method: delete\n  operationId: deleteApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/count\n  method: get\n  operationId: countApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /audit-log\n  method: get\n  operationId: listAuditLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audit-log/{audit_log_id}\n  method: get\n  operationId: getAuditLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audit-log/count\n  method: get\n  operationId: countAuditLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /environments\n  method: get\n  operationId: listEnvironments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /environments\n  method: post\n  operationId: createEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /environments/{environment_id}\n  method: get\n  operationId: getEnvironment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /environments/{environment_id}\n  method: put\n  operationId: updateEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /environments/{environment_id}\n  method: delete\n  operationId: deleteEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quickstart\n  method: post\n  operationId: quickstart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /whoami\n  method: get\n  operationId: getWhoAmI\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/coupons\n  method: get\n  operationId: listCoupons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/coupons\n  method: post\n  operationId:\
  \ upsertBillingCoupon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/customer/upsert\n  method: post\n  operationId: upsertBillingCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/customers\n  method: get\n  operationId: listCustomersWithSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/customers/count\n  method: get\n  operationId: countCustomers\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/invoices\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/invoices\n  method: post\n  operationId: upsertInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/meter\n  method: get\n  operationId: listMeters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/meter/upsert\n  method:\
  \ post\n  operationId: upsertBillingMeter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/payment-methods\n  method: get\n  operationId: listPaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/payment-methods\n  method: post\n  operationId: upsertPaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/price\n  method:\
  \ get\n  operationId: listBillingPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/price/upsert\n  method: post\n  operationId: upsertBillingPrice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/product/{billing_id}\n  method: delete\n  operationId: deleteBillingProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/product/prices\n  method: get\n  operationId: listBillingProductPrices\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/product/prices/{billing_id}\n  method: delete\n  operationId: deleteProductPrice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/product/upsert\n  method: post\n  operationId: upsertBillingProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/products\n  method: get\n  operationId: listBillingProducts\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/products/count\n  method: get\n  operationId: countBillingProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/subscription/upsert\n  method: post\n  operationId: upsertBillingSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkout-internal\n  method: post\n  operationId: checkoutInternal\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkout-internal/data\n  method: post\n  operationId: getCheckoutData\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkout-internal/preview\n  method: post\n  operationId: previewCheckoutInternal\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /manage-plan\n  method: post\n  operationId:\
  \ managePlan\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /manage-plan/preview\n  method: post\n  operationId: previewManagePlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /manage-plan/subscription/cancel\n  method: post\n  operationId: cancelSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /subscription/{subscription_id}/edit-trial-end\n  method: put\n  operationId: updateCustomerSubscriptionTrialEnd\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies\n  method: get\n  operationId: listCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies\n  method: post\n  operationId: upsertCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /companies/{company_id}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{company_id}\n  method: delete\n  operationId: deleteCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/count\n  method: get\n  operationId: countCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/create\n  method: post\n  operationId: createCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/delete\n  method: post\n  operationId: deleteCompanyByKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/lookup\n  method: get\n  operationId: lookupCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company-memberships\n  method: get\n  operationId: listCompanyMemberships\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company-memberships\n  method: post\n\
  \  operationId: getOrCreateCompanyMembership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /company-memberships/{company_membership_id}\n  method: delete\n  operationId: deleteCompanyMembership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /company-subscriptions\n  method: get\n  operationId: getActiveCompanySubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company-traits\n  method: post\n  operationId:\
  \ upsertCompanyTrait\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entity-key-definitions\n  method: get\n  operationId: listEntityKeyDefinitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entity-key-definitions/count\n  method: get\n  operationId: countEntityKeyDefinitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entity-trait-definitions\n  method: get\n  operationId: listEntityTraitDefinitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /entity-trait-definitions\n  method: post\n  operationId: getOrCreateEntityTraitDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entity-trait-definitions/{entity_trait_definition_id}\n  method: get\n  operationId: getEntityTraitDefinition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entity-trait-definitions/{entity_trait_definition_id}\n  method: put\n  operationId: updateEntityTraitDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /entity-trait-definitions/count\n  method: get\n  operationId: countEntityTraitDefinitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entity-trait-values\n  method: get\n  operationId: getEntityTraitValues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plan-changes\n  method: get\n  operationId: listPlanChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plan-changes/{plan_change_id}\n  method: get\n  operationId: getPlanChange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plan-traits\n\
  \  method: get\n  operationId: listPlanTraits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plan-traits/{plan_trait_id}\n  method: get\n  operationId: getPlanTrait\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plan-traits/bulk\n  method: post\n  operationId: updatePlanTraitsBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /plan-traits/count\n  method: get\n  operationId: countPlanTraits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /user-traits\n  method: post\n  operationId: upsertUserTrait\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: post\n  operationId: upsertUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{user_id}\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{user_id}\n  method: delete\n  operationId: deleteUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/count\n  method: get\n  operationId: countUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/create\n  method: post\n  operationId: createUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /users/delete\n  method: post\n  operationId: deleteUserByKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/lookup\n  method: get\n  operationId: lookupUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /components\n  method: get\n  operationId: listComponents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /components\n  method: post\n  operationId: createComponent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /components/{component_id}\n  method: get\n  operationId: getComponent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /components/{component_id}\n  method: put\n  operationId: updateComponent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /components/{component_id}\n  method: delete\n  operationId: deleteComponent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /components/count\n  method: get\n  operationId: countComponents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /components/preview-data\n  method: get\n  operationId: previewComponentData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/plans\n  method: get\n  operationId: getPublicPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/credits\n  method: get\n  operationId: listBillingCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/credits\n  method: post\n  operationId:\
  \ createBillingCredit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/credits/{credit_id}\n  method: get\n  operationId: getSingleBillingCredit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/credits/{credit_id}\n  method: put\n  operationId: updateBillingCredit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/credits/{credit_id}\n  method: delete\n  operationId: softDeleteBillingCredit\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/credits/balance\n  method: get\n  operationId: listCompanyCreditBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/credits/bundles\n  method: get\n  operationId: listCreditBundles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/credits/bundles\n  method: post\n  operationId: createCreditBundle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/credits/bundles/{bundle_id}\n  method: get\n  operationId: getCreditBundle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/credits/bundles/{bundle_id}\n  method: put\n  operationId: updateCreditBundleDetails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/credits/bundles/{bundle_id}\n  method: delete\n  operationId: deleteCreditBundle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/credits/bundles/count\n  method: get\n  operationId: countCreditBundles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/credits/count\n  method: get\n  operationId: countBillingCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/credits/grants/{grant_id}/zero-out\n  method: put\n  operationId: zeroOutGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/credits/grants/company\n  method: post\n  operationId: grantBillingCreditsToCompany\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/credits/grants/company/count\n  method: get\n  operationId: countCompanyGrants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/credits/grants/company/list\n  method: get\n  operationId: listCompanyGrants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/credits/grants/count\n  method: get\n  operationId: countBillingCreditsGrants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /billing/credits/grants/list\n  method: get\n  operationId: listGrantsForCredit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/credits/ledger\n  method: get\n  operationId: getEnrichedCreditLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/credits/ledger/count\n  method: get\n  operationId: countCreditLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/credits/plan-grants\n  method: get\n  operationId: listBillingPlanCreditGrants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (60 KB total) ---\n# Full\
  \ source: https://artifacts.apis.io/schematic/agentic-access/schematic-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/schematic/agentic-access/schematic-agentic-access.yml
summary_line: 218 operations · 96 acting · 3 human-in-the-loop
tags:
- Billing
- Entitlements
- Feature Flags
- Feature Management
- FinOps
- Metering
- Pricing
- Software-as-a-Service
---
