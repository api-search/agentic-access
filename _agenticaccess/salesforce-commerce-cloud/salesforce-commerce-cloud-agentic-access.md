---
acting_count: 234
action_class_counts:
  acting: 234
  connected: 149
api_specs:
- filename: salesforce-commerce-cloud-shopper-api-openapi.yml
  format: yaml
  label: Salesforce Commerce Cloud Shopper API
  slug: salesforce-commerce-cloud-shopper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-commerce-cloud/openapi/salesforce-commerce-cloud-shopper-api-openapi.yml
- filename: salesforce-commerce-cloud-tenants-api-openapi.yml
  format: yaml
  label: Salesforce Commerce Cloud Tenants API
  slug: salesforce-commerce-cloud-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-commerce-cloud/openapi/salesforce-commerce-cloud-tenants-api-openapi.yml
- filename: salesforce-commerce-cloud-turnstile-api-openapi.yml
  format: yaml
  label: Salesforce Commerce Cloud Turnstile API
  slug: salesforce-commerce-cloud-turnstile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-commerce-cloud/openapi/salesforce-commerce-cloud-turnstile-api-openapi.yml
- filename: salesforce-commerce-cloud-organizations-api-openapi.yml
  format: yaml
  label: Salesforce Commerce Cloud Organizations API
  slug: salesforce-commerce-cloud-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-commerce-cloud/openapi/salesforce-commerce-cloud-organizations-api-openapi.yml
consequence_counts:
  physical: 36
  read: 149
  safety-critical: 6
  write: 192
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: Salesforce Commerce Cloud Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /organizations/{organizationId}/customers/password/actions/create-reset-token
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /organizations/{organizationId}/customers/password/actions/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /organizations/{organizationId}/oauth2/password/action
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /organizations/{organizationId}/oauth2/password/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /organizations/{organizationId}/oauth2/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /organizations/{organizationId}/zones/{zoneId}/ocapicachingpagerule
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /organizations/{organizationId}/baskets/actions/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /organizations/{organizationId}/baskets/{basketId}/payment-instruments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /organizations/{organizationId}/baskets/{basketId}/payment-instruments/{paymentInstrumentId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /organizations/{organizationId}/baskets/{basketId}/payment-instruments/{paymentInstrumentId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /organizations/{organizationId}/baskets/{basketId}/shipments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /organizations/{organizationId}/baskets/{basketId}/shipments/{shipmentId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /organizations/{organizationId}/baskets/{basketId}/shipments/{shipmentId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /organizations/{organizationId}/baskets/{basketId}/shipments/{shipmentId}/shipping-address
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /organizations/{organizationId}/baskets/{basketId}/shipments/{shipmentId}/shipping-method
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /organizations/{organizationId}/customers/{customerId}/payment-instruments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /organizations/{organizationId}/customers/{customerId}/payment-instruments/{paymentInstrumentId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /organizations/{organizationId}/customers/{customerId}/payment-instruments/{paymentInstrumentId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /organizations/{organizationId}/customers/{customerId}/payment-method-references/actions/complete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /organizations/{organizationId}/customers/{customerId}/payment-method-references/actions/setup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /organizations/{organizationId}/customers/{customerId}/payment-method-references/{paymentMethodReferenceId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /organizations/{organizationId}/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /organizations/{organizationId}/orders/{orderNo}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /organizations/{organizationId}/orders/{orderNo}/actions/fail
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /organizations/{organizationId}/orders/{orderNo}/actions/oms-cancel-order
operation_count: 383
overview: 'Salesforce Commerce Cloud exposes 383 API operations that an AI agent could call, of which 234 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 149 read, 192 write, 36 physical, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Salesforce Commerce Cloud
provider_slug: salesforce-commerce-cloud
slug: salesforce-commerce-cloud-agentic-access
source_filename: salesforce-commerce-cloud-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/salesforce-commerce-cloud-organizations-api-openapi.yml, openapi/salesforce-commerce-cloud-shopper-api-openapi.yml,\n  openapi/salesforce-commerce-cloud-tenants-api-openapi.yml, openapi/salesforce-commerce-cloud-turnstile-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 383\n  by_action_class:\n    acting: 234\n    connected: 149\n  by_consequence:\n    write: 192\n    read: 149\n    safety-critical: 6\n    physical: 36\n  human_in_the_loop_required: 6\noperations:\n- path: /organizations/{organizationId}/oauth2/login\n  method: post\n  operationId: authenticateCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/passwordless/login\n  method: post\n  operationId: authorizePasswordlessCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/logout\n  method: get\n  operationId: logoutCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/oauth2/authorize\n  method: get\n  operationId: authorizeCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/oauth2/token\n  method: post\n  operationId: getAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/session-bridge/token\n  method: post\n  operationId: getSessionBridgeAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/trusted-system/token\n  method: post\n  operationId: getTrustedSystemAccessToken\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/trusted-agent/authorize\n  method: get\n  operationId: getTrustedAgentAuthorizationToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/oauth2/trusted-agent/token\n  method: post\n  operationId: getTrustedAgentAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/password/reset\n\
  \  method: post\n  operationId: getPasswordResetToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /organizations/{organizationId}/oauth2/password/action\n  method: post\n  operationId: resetPassword\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /organizations/{organizationId}/oauth2/passwordless/token\n  method: post\n  operationId: getPasswordLessAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/revoke\n  method: post\n  operationId: revokeToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /organizations/{organizationId}/oauth2/introspect\n  method: post\n  operationId: introspectToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /organizations/{organizationId}/oauth2/userinfo\n  method: get\n  operationId: getUserInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/oauth2/.well-known/openid-configuration\n  method: get\n  operationId: getWellknownOpenidConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/oauth2/jwks\n  method: get\n  operationId: getJwksUri\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/oauth2/webauthn/register/authorize\n  method: post\n  operationId: authorizeWebauthnRegistration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/webauthn/register/start\n  method: post\n  operationId: startWebauthnUserRegistration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/webauthn/register/finish\n  method: post\n  operationId: finishWebauthnUserRegistration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /organizations/{organizationId}/oauth2/webauthn/authenticate/start\n  method: post\n  operationId: startWebauthnAuthentication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/webauthn/authenticate/finish\n  method: post\n  operationId: finishWebauthnAuthentication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/webauthn/passkey/user/{loginId}\n  method: get\n  operationId: getPasskeyUserByLoginId\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.pwdless_login\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/oauth2/webauthn/passkey/user/{loginId}\n  method: delete\n  operationId: deletePasskeyUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.pwdless_login\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/webauthn/passkey/user/{loginId}/credentials/{credentialId}\n  method: delete\n  operationId: deletePasskeyCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.pwdless_login\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/otp/request\n  method: post\n  operationId: requestOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.pwdless_login\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/otp/verify\n  method: post\n  operationId: verifyOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.pwdless_login\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/campaigns\n  method: post\n  operationId: campaignsSearch\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.promotions\n    - sfcc.promotions.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/campaigns/{campaignId}\n  method: get\n  operationId: getCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.promotions\n    - sfcc.promotions.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/campaigns/{campaignId}\n  method: put\n  operationId: createCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.promotions.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/campaigns/{campaignId}\n\
  \  method: delete\n  operationId: deleteCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.promotions.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/campaigns/{campaignId}\n  method: patch\n  operationId: updateCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.promotions.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/campaigns/{campaignId}/promotions\n  method: get\n  operationId: getCampaignPromotionAssignments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - sfcc.promotions\n    - sfcc.promotions.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/campaigns/{campaignId}/promotions/{promotionId}\n  method: get\n  operationId: getCampaignPromotionAssignment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.promotions\n    - sfcc.promotions.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/campaigns/{campaignId}/promotions/{promotionId}\n  method: put\n  operationId: assignPromotionToCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.promotions.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/campaigns/{campaignId}/promotions/{promotionId}\n\
  \  method: patch\n  operationId: updateCampaignPromotionAssignment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.promotions.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/campaigns/{campaignId}/promotions/{promotionId}\n  method: delete\n  operationId: unassignPromotionFromCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.promotions.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/catalogs\n  method: get\n  operationId: getCatalogs\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - sfcc.catalogs\n    - sfcc.catalogs.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/catalogs/{catalogId}\n  method: get\n  operationId: getCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.catalogs\n    - sfcc.catalogs.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/catalogs/{catalogId}\n  method: patch\n  operationId: updateCatalog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.catalogs.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories\n  method: get\n  operationId: getCategoriesFromCatalog\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.catalogs\n    - sfcc.catalogs.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}\n  method: get\n  operationId: getCategoryFromCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.catalogs\n    - sfcc.catalogs.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}\n  method: put\n  operationId: createCategoryInCatalog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.catalogs.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}\n\
  \  method: delete\n  operationId: deleteCategoryFromCatalog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.catalogs.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}\n  method: patch\n  operationId: updateCategoryInCatalog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.catalogs.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/category-product-assignment-search\n  method: post\n  operationId: searchProductsAssignedToCategory\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.catalogs\n    - sfcc.catalogs.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/products/{productId}\n  method: get\n  operationId: getAssignedProductFromCategory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.catalogs\n    - sfcc.catalogs.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/products/{productId}\n  method: put\n  operationId: assignProductToCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.catalogs.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/products/{productId}\n  method: delete\n  operationId: unassignProductFromCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.catalogs.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/products/{productId}\n  method: patch\n  operationId: updateProductCategoryAssignment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.catalogs.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/rules-execution\n  method: get\n  operationId: getCategorizationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.catalogs\n    - sfcc.catalogs.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/rules-execution\n  method: post\n  operationId: runCategoryRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.catalogs.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/excluded-products\n  method: get\n  operationId: getExclusionList\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.catalogs\n    - sfcc.catalogs.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/excluded-products\n  method: post\n  operationId: addProductsToExclusionList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.catalogs.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/excluded-products\n  method: delete\n  operationId: removeProductsFromExclusionList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.catalogs.rw\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/rules\n  method: get\n  operationId: getCategoryRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.catalogs\n    - sfcc.catalogs.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/rules\n  method: post\n  operationId: createCategoryRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.catalogs.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/rules\n\
  \  method: delete\n  operationId: deleteCategoryRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.catalogs.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/rules/{ruleId}\n  method: get\n  operationId: getRuleById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.catalogs\n    - sfcc.catalogs.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/rules/{ruleId}\n  method: put\n  operationId: createUpdateRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.catalogs.rw\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/rules/{ruleId}\n  method: delete\n  operationId: deleteRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.catalogs.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/rules/{ruleId}/conditions\n  method: get\n  operationId: getCategoryRuleConditions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.catalogs\n    - sfcc.catalogs.rw\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/rules/{ruleId}/conditions\n  method: delete\n  operationId: deleteCategoryRuleConditions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.catalogs.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/rules/{ruleId}/conditions/{conditionId}\n  method: get\n  operationId: getCategoryRuleCondition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.catalogs\n    - sfcc.catalogs.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/rules/{ruleId}/conditions/{conditionId}\n\
  \  method: put\n  operationId: createOrUpdateCategoryRuleCondition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.catalogs.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/catalogs/{catalogId}/categories/{categoryId}/rules/{ruleId}/conditions/{conditionId}\n  method: delete\n  operationId: deleteCategoryRuleCondition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.catalogs.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/catalogs/{catalogId}/category-search\n  method: post\n  operationId: searchCategoriesInCatalog\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.catalogs\n    - sfcc.catalogs.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/catalog-search\n  method: post\n  operationId: searchCatalogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.catalogs\n    - sfcc.catalogs.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/category-search\n  method: post\n  operationId: searchCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.catalogs\n    - sfcc.catalogs.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/coupons\n  method: post\n  operationId: couponsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - sfcc.promotions\n    - sfcc.promotions.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/coupons/redemptions\n  method: post\n  operationId: couponRedemptionsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.promotions\n    - sfcc.promotions.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/coupons/actions/redeem\n  method: post\n  operationId: redeemCoupon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.promotions.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/coupons/{couponId}\n  method: get\n  operationId: getCoupon\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.promotions\n    - sfcc.promotions.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/coupons/{couponId}\n  method: put\n  operationId: createCoupon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.promotions.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/coupons/{couponId}\n  method: delete\n  operationId: deleteCoupon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.promotions.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /organizations/{organizationId}/coupons/{couponId}\n  method: patch\n  operationId: updateCoupon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.promotions.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/coupons/{couponId}/codes\n  method: get\n  operationId: getCouponCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.promotions\n    - sfcc.promotions.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/coupons/{couponId}/codes\n  method: post\n  operationId: updateCouponCodes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.promotions.rw\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/customer-lists/{customerListId}/customer-search\n  method: post\n  operationId: searchCustomerInCustomerList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.customerlists\n    - sfcc.customerlists.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/customer-lists/{customerListId}/customers\n  method: post\n  operationId: createCustomerList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.customerlists.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /organizations/{organizationId}/customer-lists/{customerListId}/customers/{customerNo}\n  method: get\n  operationId: getCustomerFromCustomerList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.customerlists\n    - sfcc.customerlists.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/customer-lists/{customerListId}/customers/{customerNo}\n  method: put\n  operationId: createCustomerInCustomerList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.customerlists.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/customer-lists/{customerListId}/customers/{customerNo}\n  method: delete\n  operationId: deleteCustomerFromCustomerList\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.customerlists.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/customer-lists/{customerListId}/customers/{customerNo}\n  method: patch\n  operationId: updateCustomerInCustomerList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.customerlists.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (149 KB total) ---\n# Full source: https://artifacts.apis.io/salesforce-commerce-cloud/agentic-access/salesforce-commerce-cloud-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/salesforce-commerce-cloud/agentic-access/salesforce-commerce-cloud-agentic-access.yml
summary_line: 383 operations · 234 acting · 6 human-in-the-loop
tags:
- Commerce
- E-Commerce
- Headless Commerce
- Salesforce
- B2C Commerce
- B2B Commerce
- Demandware
---
