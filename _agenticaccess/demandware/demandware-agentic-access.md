---
acting_count: 122
action_class_counts:
  acting: 122
  connected: 64
api_specs:
- filename: demandware-organizations-api-openapi.yml
  format: yaml
  label: Demandware Organizations API
  slug: demandware-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandware/openapi/demandware-organizations-api-openapi.yml
consequence_counts:
  physical: 33
  read: 64
  safety-critical: 5
  write: 84
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: Demandware Agentic Access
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
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /organizations/{organizationId}/baskets/actions/transfer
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
  path: /organizations/{organizationId}/baskets/{basketId}/shipments/{shipmentId}/shipping-address
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /organizations/{organizationId}/baskets/{basketId}/shipments/{shipmentId}/shipping-method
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
operation_count: 186
overview: 'Demandware exposes 186 API operations that an AI agent could call, of which 122 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 64 read, 84 write, 33 physical, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Demandware
provider_slug: demandware
slug: demandware-agentic-access
source_filename: demandware-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/demandware-auth-v1-openapi.yml, openapi/demandware-shopper-availability-v1-openapi.yml,\n  openapi/demandware-shopper-baskets-v1-openapi.yml, openapi/demandware-shopper-baskets-v2-openapi.yml,\n  openapi/demandware-shopper-configurations-v1-openapi.yml, openapi/demandware-shopper-consents-v1-openapi.yml,\n  openapi/demandware-shopper-context-v1-openapi.yml, openapi/demandware-shopper-customers-v1-openapi.yml,\n  openapi/demandware-shopper-delivery-estimates-v1-openapi.yml, openapi/demandware-shopper-experience-v1-openapi.yml,\n  openapi/demandware-shopper-gift-certificates-v1-openapi.yml, openapi/demandware-shopper-orders-v1-openapi.yml,\n  openapi/demandware-shopper-payments-v1-openapi.yml, openapi/demandware-shopper-products-v1-openapi.yml,\n  openapi/demandware-shopper-promotions-v1-openapi.yml, openapi/demandware-shopper-search-v1-openapi.yml,\n  openapi/demandware-shopper-seo-v1-openapi.yml, openapi/demandware-shopper-stores-v1-openapi.yml\n\
  description: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 186\n  by_action_class:\n    acting: 122\n    connected: 64\n  by_consequence:\n    write: 84\n    read: 64\n    safety-critical: 5\n    physical: 33\n  human_in_the_loop_required: 5\noperations:\n- path: /organizations/{organizationId}/oauth2/login\n  method: post\n  operationId: authenticateCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/passwordless/login\n  method: post\n  operationId: authorizePasswordlessCustomer\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/logout\n  method: get\n  operationId: logoutCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/oauth2/authorize\n  method: get\n  operationId: authorizeCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/oauth2/token\n  method: post\n  operationId: getAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/session-bridge/token\n  method: post\n  operationId: getSessionBridgeAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/trusted-system/token\n  method: post\n  operationId: getTrustedSystemAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/trusted-agent/authorize\n\
  \  method: get\n  operationId: getTrustedAgentAuthorizationToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/oauth2/trusted-agent/token\n  method: post\n  operationId: getTrustedAgentAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/password/reset\n  method: post\n  operationId: getPasswordResetToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /organizations/{organizationId}/oauth2/password/action\n  method: post\n  operationId: resetPassword\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /organizations/{organizationId}/oauth2/passwordless/token\n  method: post\n  operationId: getPasswordLessAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/revoke\n  method: post\n  operationId: revokeToken\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /organizations/{organizationId}/oauth2/introspect\n  method: post\n  operationId: introspectToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/userinfo\n  method: get\n  operationId: getUserInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/oauth2/.well-known/openid-configuration\n  method: get\n  operationId:\
  \ getWellknownOpenidConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/oauth2/jwks\n  method: get\n  operationId: getJwksUri\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/oauth2/webauthn/register/authorize\n  method: post\n  operationId: authorizeWebauthnRegistration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/webauthn/register/start\n  method: post\n  operationId: startWebauthnUserRegistration\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/webauthn/register/finish\n  method: post\n  operationId: finishWebauthnUserRegistration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/webauthn/authenticate/start\n  method: post\n  operationId: startWebauthnAuthentication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/webauthn/authenticate/finish\n  method: post\n  operationId: finishWebauthnAuthentication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/webauthn/passkey/user/{loginId}\n  method: get\n  operationId: getPasskeyUserByLoginId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.pwdless_login\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/oauth2/webauthn/passkey/user/{loginId}\n  method: delete\n  operationId: deletePasskeyUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    scope:\n    - sfcc.pwdless_login\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/webauthn/passkey/user/{loginId}/credentials/{credentialId}\n  method: delete\n  operationId: deletePasskeyCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.pwdless_login\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/otp/request\n  method: post\n  operationId: requestOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.pwdless_login\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/oauth2/otp/verify\n  method: post\n  operationId: verifyOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.pwdless_login\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/availability\n  method: get\n  operationId: getAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.shopper-availability\n    - sfcc.shopper-standard\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/baskets\n  method: post\n  operationId: createBasket\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/actions/transfer\n  method: post\n  operationId: transferBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/actions/merge\n  method: post\n  operationId: mergeBasket\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}\n  method: delete\n  operationId: deleteBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}\n  method: get\n  operationId: getBasket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.shopper-baskets-orders\n\
  \    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/baskets/{basketId}\n  method: patch\n  operationId: updateBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/agent\n  method: put\n  operationId: updateAsAgentBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/billing-address\n  method: put\n  operationId: updateBillingAddressForBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/coupons\n  method: post\n  operationId: addCouponToBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/coupons/{couponItemId}\n  method: delete\n  operationId: removeCouponFromBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/customer\n  method: put\n  operationId: updateCustomerForBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /organizations/{organizationId}/baskets/{basketId}/gift-certificate-items\n  method: post\n  operationId: addGiftCertificateItemToBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/gift-certificate-items/{giftCertificateItemId}\n  method: delete\n  operationId: removeGiftCertificateItemFromBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/gift-certificate-items/{giftCertificateItemId}\n  method: patch\n  operationId: updateGiftCertificateItemInBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/items\n  method: post\n  operationId: addItemToBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/items\n  method: patch\n  operationId: updateItemsInBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/items/{itemId}\n  method: delete\n  operationId: removeItemFromBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /organizations/{organizationId}/baskets/{basketId}/items/{itemId}\n  method: patch\n  operationId: updateItemInBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/items/{itemId}/taxes\n  method: put\n  operationId: addTaxesForBasketItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/payment-instruments\n\
  \  method: post\n  operationId: addPaymentInstrumentToBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/payment-instruments/{paymentInstrumentId}\n  method: delete\n  operationId: removePaymentInstrumentFromBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/payment-instruments/{paymentInstrumentId}\n  method: patch\n  operationId: updatePaymentInstrumentInBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/payment-methods\n  method: get\n  operationId: getPaymentMethodsForBasket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.shopper-baskets-orders\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /organizations/{organizationId}/baskets/{basketId}/price-adjustments\n  method: post\n  operationId: addPriceAdjustmentToBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/price-adjustments/{priceAdjustmentId}\n  method: delete\n  operationId: removePriceAdjustmentFromBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/price-adjustments/{priceAdjustmentId}\n  method: patch\n  operationId: updatePriceAdjustmentInBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/price-books\n  method: get\n  operationId: getPriceBooksForBasket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.shopper-baskets-orders\n    - sfcc.shopper-baskets-orders.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/baskets/{basketId}/price-books\n  method: put\n\
  \  operationId: addPriceBooksToBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/shipments\n  method: post\n  operationId: createShipmentForBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/shipments/{shipmentId}\n  method: delete\n\
  \  operationId: removeShipmentFromBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/shipments/{shipmentId}\n  method: patch\n  operationId: updateShipmentForBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /organizations/{organizationId}/baskets/{basketId}/shipments/{shipmentId}/shipping-address\n  method: put\n  operationId: updateShippingAddressForShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/shipments/{shipmentId}/shipping-method\n  method: put\n  operationId: updateShippingMethodForShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/shipments/{shipmentId}/shipping-methods\n  method: get\n  operationId: getShippingMethodsForShipment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.shopper-baskets-orders\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/baskets/{basketId}/storefront\n  method: put\n  operationId: updateAsStorefrontBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/taxes\n  method: get\n  operationId: getTaxesFromBasket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.shopper-baskets-orders\n    - sfcc.shopper-baskets-orders.rw\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/baskets/{basketId}/taxes\n  method: put\n  operationId: addTaxesForBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets\n  method: post\n  operationId: createBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/actions/transfer\n  method: post\n  operationId: transferBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/actions/merge\n  method: post\n  operationId: mergeBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}\n  method: get\n  operationId: getBasket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sfcc.shopper-baskets-orders\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/baskets/{basketId}\n  method: delete\n  operationId: deleteBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}\n  method: patch\n  operationId: updateBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/actions/promote\n  method: post\n  operationId: promoteTemporaryBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    - sfcc.shopper-standard\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /organizations/{organizationId}/baskets/{basketId}/agent\n  method: put\n  operationId: updateAsAgentBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sfcc.shopper-baskets-orders.rw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (78 KB total) ---\n# Full source: https://artifacts.apis.io/demandware/agentic-access/demandware-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/demandware/agentic-access/demandware-agentic-access.yml
summary_line: 186 operations · 122 acting · 5 human-in-the-loop
tags:
- Company
- Commerce
- E-Commerce
- Retail
- Commerce Cloud
- Storefront
- Shopper
- Catalog
- Order
- Software-as-a-Service
- Salesforce
---
