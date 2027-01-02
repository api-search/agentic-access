---
acting_count: 29
action_class_counts:
  acting: 29
  connected: 29
api_specs:
- filename: netlicensing-io-bundle-api-openapi.yml
  format: yaml
  label: NetLicensing Bundle API
  slug: netlicensing-io-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-bundle-api-openapi.yml
- filename: netlicensing-io-license-api-openapi.yml
  format: yaml
  label: NetLicensing License API
  slug: netlicensing-io-license-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-license-api-openapi.yml
- filename: netlicensing-io-licensee-api-openapi.yml
  format: yaml
  label: NetLicensing Licensee API
  slug: netlicensing-io-licensee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-licensee-api-openapi.yml
- filename: netlicensing-io-licensetemplate-api-openapi.yml
  format: yaml
  label: NetLicensing License Template API
  slug: netlicensing-io-licensetemplate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-licensetemplate-api-openapi.yml
- filename: netlicensing-io-licensingmodel-api-openapi.yml
  format: yaml
  label: NetLicensing Licensing Model API
  slug: netlicensing-io-licensingmodel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-licensingmodel-api-openapi.yml
- filename: netlicensing-io-notification-api-openapi.yml
  format: yaml
  label: NetLicensing Notification API
  slug: netlicensing-io-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-notification-api-openapi.yml
- filename: netlicensing-io-product-api-openapi.yml
  format: yaml
  label: NetLicensing Product API
  slug: netlicensing-io-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-product-api-openapi.yml
- filename: netlicensing-io-productmodule-api-openapi.yml
  format: yaml
  label: NetLicensing Product Module API
  slug: netlicensing-io-productmodule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-productmodule-api-openapi.yml
- filename: netlicensing-io-reporting-api-openapi.yml
  format: yaml
  label: NetLicensing Reporting API
  slug: netlicensing-io-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-reporting-api-openapi.yml
- filename: netlicensing-io-token-api-openapi.yml
  format: yaml
  label: NetLicensing Token API
  slug: netlicensing-io-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-token-api-openapi.yml
- filename: netlicensing-io-transaction-api-openapi.yml
  format: yaml
  label: NetLicensing Transaction API
  slug: netlicensing-io-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-transaction-api-openapi.yml
- filename: netlicensing-io-utility-api-openapi.yml
  format: yaml
  label: NetLicensing Utility API
  slug: netlicensing-io-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-utility-api-openapi.yml
- filename: netlicensing-io-payment-method-api-openapi.yml
  format: yaml
  label: NetLicensing Payment Method API
  slug: netlicensing-io-payment-method-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-payment-method-api-openapi.yml
consequence_counts:
  physical: 2
  read: 29
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NetLicensing Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /licensee/{licenseeNumber}/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /paymentmethod/{paymentMethodNumber}
operation_count: 58
overview: 'NetLicensing exposes 58 API operations that an AI agent could call, of which 29 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read, 27 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NetLicensing
provider_slug: netlicensing-io
slug: netlicensing-io-agentic-access
source_filename: netlicensing-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/netlicensing-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 58\n  by_action_class:\n    connected: 29\n    acting: 29\n  by_consequence:\n    read: 29\n    write: 27\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /product\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product\n  method: post\n  operationId: createProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /product/{productNumber}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product/{productNumber}\n  method: post\n  operationId: updateProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /product/{productNumber}\n  method: delete\n  operationId: deleteProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /product/{productNumber}/discount/{promoCode}/resolve\n  method: post\n  operationId: resolveProductDiscount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /productmodule\n  method: get\n  operationId: listProductModules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /productmodule\n  method: post\n  operationId: createProductModule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /productmodule/{productModuleNumber}\n\
  \  method: get\n  operationId: getProductModule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /productmodule/{productModuleNumber}\n  method: post\n  operationId: updateProductModule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /productmodule/{productModuleNumber}\n  method: delete\n  operationId: deleteProductModule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /licensetemplate\n  method: get\n  operationId:\
  \ listLicenseTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /licensetemplate\n  method: post\n  operationId: createLicenseTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /licensetemplate/{licenseTemplateNumber}\n  method: get\n  operationId: getLicenseTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /licensetemplate/{licenseTemplateNumber}\n  method: post\n  operationId: updateLicenseTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /licensetemplate/{licenseTemplateNumber}\n  method: delete\n  operationId: deleteLicenseTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /licensee\n  method: get\n  operationId: listLicensees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /licensee\n  method: post\n  operationId: createLicensee\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /licensee/{licenseeNumber}\n  method: get\n  operationId: getLicensee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /licensee/{licenseeNumber}\n  method: post\n  operationId: updateLicensee\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /licensee/{licenseeNumber}\n  method: delete\n  operationId: deleteLicensee\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /licensee/{licenseeNumber}/validate\n  method: get\n  operationId: validateLicenseeGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /licensee/{licenseeNumber}/validate\n  method: post\n  operationId: validateLicensee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /licensee/{licenseeNumber}/transfer\n  method: post\n  operationId: transferLicenses\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /license\n  method: get\n  operationId: listLicenses\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /license\n  method: post\n  operationId: createLicense\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /license/{licenseNumber}\n  method: get\n  operationId: getLicense\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /license/{licenseNumber}\n  method: post\n  operationId: updateLicense\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /license/{licenseNumber}\n  method: delete\n  operationId: deleteLicense\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transaction\n  method: get\n  operationId: listTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transaction\n  method: post\n  operationId: createTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transaction/{transactionNumber}\n\
  \  method: get\n  operationId: getTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transaction/{transactionNumber}\n  method: post\n  operationId: updateTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transaction/{transactionNumber}/sendorderconfirmation\n  method: get\n  operationId: sendOrderConfirmation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token\n  method: get\n  operationId: listTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /token\n  method: post\n  operationId: createToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /token/{tokenNumber}\n  method: get\n  operationId: getToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token/{tokenNumber}\n  method: delete\n  operationId: deleteToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /paymentmethod\n  method: get\n  operationId: listPaymentMethods\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paymentmethod/{paymentMethodNumber}\n  method: get\n  operationId: getPaymentMethod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paymentmethod/{paymentMethodNumber}\n  method: post\n  operationId: updatePaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bundle\n  method: get\n  operationId: listBundles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /bundle\n  method: post\n  operationId: createBundle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bundle/{bundleNumber}\n  method: get\n  operationId: getBundle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bundle/{bundleNumber}\n  method: post\n  operationId: updateBundle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bundle/{bundleNumber}\n  method: delete\n  operationId:\
  \ deleteBundle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bundle/{bundleNumber}/obtain\n  method: post\n  operationId: obtainBundle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notification\n  method: get\n  operationId: listNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notification\n  method: post\n  operationId: createNotification\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notification/{notificationNumber}\n  method: get\n  operationId: getNotification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notification/{notificationNumber}\n  method: post\n  operationId: updateNotification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notification/{notificationNumber}\n  method: delete\n  operationId: deleteNotification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /utility/licensingModels\n  method: get\n  operationId: listLicensingModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /utility/licenseTypes\n  method: get\n  operationId: listLicenseTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /utility/countries\n  method: get\n  operationId: listCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /utility/currencies\n  method: get\n  operationId: listCurrencies\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /licensingmodel/PricingTable/render\n  method: get\n  operationId: renderPricingTable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reporting/{reportName}\n  method: get\n  operationId: getReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/netlicensing-io/agentic-access/netlicensing-io-agentic-access.yml
summary_line: 58 operations · 29 acting
tags:
- Company
- Software Licensing
- Licensing as a Service
- Entitlements
- Subscription
- Monetization
- MCP
- Software-as-a-Service
---
