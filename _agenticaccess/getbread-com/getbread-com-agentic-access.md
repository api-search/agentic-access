---
acting_count: 100
action_class_counts:
  acting: 100
  connected: 83
api_specs:
- filename: getbread-com-foundations-openapi.yml
  format: yaml
  label: BreadPay Platform Foundations API
  slug: breadpay-platform-foundations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getbread-com/openapi/getbread-com-foundations-openapi.yml
- filename: getbread-com-buyer-management-openapi.yml
  format: yaml
  label: BreadPay Platform Buyer Management API
  slug: breadpay-platform-buyer-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getbread-com/openapi/getbread-com-buyer-management-openapi.yml
- filename: getbread-com-checkout-openapi.yml
  format: yaml
  label: BreadPay Platform Checkout API
  slug: breadpay-platform-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getbread-com/openapi/getbread-com-checkout-openapi.yml
- filename: getbread-com-merchant-operations-openapi.yml
  format: yaml
  label: BreadPay Platform Merchant Operations API
  slug: breadpay-platform-merchant-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getbread-com/openapi/getbread-com-merchant-operations-openapi.yml
- filename: getbread-com-payments-openapi.yml
  format: yaml
  label: BreadPay Platform Payments API
  slug: breadpay-platform-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getbread-com/openapi/getbread-com-payments-openapi.yml
- filename: getbread-com-servicing-openapi.yml
  format: yaml
  label: BreadPay Platform Servicing API
  slug: breadpay-platform-servicing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getbread-com/openapi/getbread-com-servicing-openapi.yml
- filename: getbread-com-tradein-openapi.yml
  format: yaml
  label: BreadPay Platform Tradein API
  slug: breadpay-platform-tradein-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getbread-com/openapi/getbread-com-tradein-openapi.yml
- filename: getbread-com-webhook-openapi.yml
  format: yaml
  label: BreadPay Platform Webhook API
  slug: breadpay-platform-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getbread-com/openapi/getbread-com-webhook-openapi.yml
consequence_counts:
  physical: 54
  read: 83
  safety-critical: 2
  write: 44
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Bread Financial Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/payments/refund/stop-paper-check
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/webhook/subscription/{name}/event/{id}/dispatch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/application/instore/{shortcode}/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/application/{applicationID}/agreement/{agreementID}/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/application/{applicationID}/prepare-checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/auth/send-code
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/disclosure/payment-agreement/{paymentAgreementID}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/payments/payment-method
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/payments/payment-method/access-token
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/payments/payment-method/network-token
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/payments/payment-method/transient-token
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/payments/payment-method/unblock-ach-account
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/payments/payment-method/{paymentMethodID}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/payments/payment/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/payments/payment/fail-single-payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/payments/payment/receive
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/payments/payment/reverse
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/servicing/audit-action
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/servicing/generate-payment-schedule
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/servicing/payment-agreement-tag
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/servicing/payment-agreement-tag
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/servicing/payment-agreement/payment/future/process
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/servicing/payment-agreement/payment/future/process-single-payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/servicing/payment-agreement/payment/future/schedule
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/servicing/payment-agreement/payment/{paymentID}/future/cancel-payment
operation_count: 183
overview: 'Bread Financial exposes 183 API operations that an AI agent could call, of which 100 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 83 read, 44 write, 54 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bread Financial
provider_slug: getbread-com
slug: getbread-com-agentic-access
source_filename: getbread-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/getbread-com-buyer-management-openapi.yml, openapi/getbread-com-checkout-openapi.yml,\n  openapi/getbread-com-foundations-openapi.yml, openapi/getbread-com-merchant-operations-openapi.yml,\n  openapi/getbread-com-payments-openapi.yml, openapi/getbread-com-servicing-openapi.yml, openapi/getbread-com-tradein-openapi.yml,\n  openapi/getbread-com-webhook-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 183\n  by_action_class:\n    acting: 100\n    connected: 83\n  by_consequence:\n    write: 44\n    read: 83\n    physical: 54\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/buyer\n  method: post\n  operationId: registerBuyer\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - c:buyer\n    - c:buyer.unverified\n    - u:buyer\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/buyer\n  method: get\n  operationId: lookupBuyer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:buyer\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/buyer/unverified\n  method: post\n  operationId: registerUnverifiedBuyer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - c:buyer.unverified\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/buyer/{id}\n  method: get\n\
  \  operationId: getBuyer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:buyer\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/buyer/{id}\n  method: put\n  operationId: updateBuyer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - u:buyer\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/buyer/{id}/contact\n  method: post\n  operationId: createBuyerContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - c:buyer.contact\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/buyer/{id}/contact/{contact_id}\n\
  \  method: get\n  operationId: getBuyerContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:buyer\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/buyer/{id}/contact/{contact_id}\n  method: put\n  operationId: updateBuyerContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - u:buyer\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/buyer/{id}/creditReport/{cra}\n  method: get\n  operationId: getCreditReportData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:buyer\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/buyer/{id}/creditReport\n  method: get\n  operationId: getCreditReportDataByBuyerID\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:buyer\n    - r:buyer.credit\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/buyer/{id}/status\n  method: put\n  operationId: updateBuyerStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - u:buyer.authorizedThirdParty\n    - u:buyer.contact\n    - u:buyer.status\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/buyer/{id}/authorizedThirdParty\n  method: post\n  operationId: CreateAuthorizedThirdParty\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - c:buyer.authorizedthirdparty\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /api/buyer/{id}/authorizedThirdParty\n  method: get\n  operationId: listAuthorizedThirdParties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:buyer.authorizedthirdparty\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/buyer/{id}/authorizedThirdParty/{authorized_third_party_id}\n  method: get\n  operationId: getBuyerAuthorizedThirdParty\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:buyer\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/buyer/{id}/authorizedThirdParty/{authorized_third_party_id}\n  method: put\n  operationId: updateBuyerAuthorizedThirdParty\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - u:buyer.authorizedThirdParty\n    - u:buyer.status\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/buyer/{id}/audit/{audit_type}\n  method: get\n  operationId: getBuyerAudit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:buyer.audit\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/application\n  method: get\n  operationId: listApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:application\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/application\n  method: post\n  operationId: startApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - c:application\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /api/application/{applicationID}\n  method: get\n  operationId: getApplication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:application\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/application/{applicationID}/agreement/{agreementID}/checkout\n  method: post\n  operationId: checkoutApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - c:checkout\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/application/{applicationID}/prepare-checkout\n  method: post\n  operationId: prepareApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n  \
  \  subject: required\n    scope:\n    - c:checkout\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/application/instore/{shortcode}/checkout\n  method: post\n  operationId: checkoutInstoreApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - c:instore\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/virtual-card/issuance\n  method: post\n  operationId: issueVirtualCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - c:vc.issuance\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/virtual-card/issuance/{lookupKey}/wallet/applepay\n  method: post\n  operationId: issueApplePay\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - c:vc.issuance\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/virtual-card/issuance/{lookupKey}/wallet/googlepay\n  method: post\n  operationId: issueGooglePay\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - c:vc.issuance\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/virtual-card/issuance/{lookupKey}\n  method: get\n  operationId: getIssuance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:vc.issuance\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/virtual-card/issuance/{lookupKey}/card\n  method: get\n  operationId: getIssuanceCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:vc.issuance\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/virtual-card/issuance/{lookupKey}/card/pan\n  method: get\n  operationId: getIssuanceCardPan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:vc.restricted\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/virtual-card/issuance/{lookupKey}/card/{cardId}/reprovision\n  method: post\n  operationId: reprovisionVirtualCard\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - c:vc.issuance\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/virtual-card/issuance/{lookupKey}/wallet/{walletId}\n  method: get\n  operationId: getWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:vc.issuance\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/virtual-card/issuance/{lookupKey}/wallet/{walletId}/pan\n  method: get\n  operationId: getWalletPan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:vc.restricted\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/virtual-card/issuance/{lookupKey}/card/status\n  method: post\n  operationId: updateStatus\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    scope:\n    - u:vc.issuance\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/virtual-card/issuance/{lookupKey}/events\n  method: get\n  operationId: getNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:vc.issuance\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/virtual-card/issuance/{lookupKey}/transaction_data\n  method: get\n  operationId: getTransactionData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:vc.issuance\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/send-code\n  method: post\n  operationId: sendCode\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/code\n  method: get\n  operationId: listCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:otp\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/code/{referenceID}/status\n  method: get\n  operationId: getStatusByCodeID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/buyer/verify-code\n  method: post\n  operationId: verifyCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/buyer/authorize\n  method: post\n  operationId: buyerAuthorize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/login\n  method: post\n  operationId: BuyerLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/buyer/token/refresh\n  method: post\n  operationId: refreshBuyerToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - c:buyer.token.refresh\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/org/token/exchange\n  method: post\n  operationId: exchangeOrgToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - c:org.token\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/service/authorize\n  method: post\n  operationId: authorizeService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/buyer/token/exchange\n  method: post\n  operationId:\
  \ exchangeBuyerToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - c:anonymous.buyer.token.exchange\n    - c:buyer.token.exchange\n    - c:service.buyer.token.exchange\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/org/code\n  method: post\n  operationId: createOrgCodes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - c:org.code\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/org/code\n  method: get\n  operationId: getOrgCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:org.code\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/org/authorize\n  method: post\n  operationId: authorizeOrgCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/org/code/expire\n  method: post\n  operationId: expireOrgCodes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - d:org.code\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/identity\n  method: get\n  operationId: listAppIdentities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:auth.identities\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transaction/application/{applicationID}\n  method: get\n  operationId: getTransactionByApplicationID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:tx\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transaction\n  method: get\n  operationId: listTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:tx\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transaction/search\n  method: get\n  operationId: searchTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:tx\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transaction/search\n  method: post\n  operationId: searchTransactionsByKeyword\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - r:tx\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transaction/{transactionID}\n  method: get\n  operationId: getTransactionByID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:tx\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transaction/{transactionID}\n  method: patch\n  operationId: updateTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - u:tx\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/transaction/{transactionID}/extend-expiration\n  method: post\n  operationId: extendExpiration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - u:tx\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/transaction/{transactionID}/rescind\n  method: post\n  operationId: rescindTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - c:tx.rescind\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/transaction/{transactionID}/history\n  method: get\n  operationId: getTransactionHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:tx\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transaction/{transactionID}/fulfillment\n  method: get\n  operationId: getFulfillmentDetail\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - r:tx\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transaction/{transactionID}/fulfillment\n  method: post\n  operationId: addFulfillmentDetail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - u:tx\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/transaction/{transactionID}/authorize\n  method: post\n  operationId: authorizeTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - c:tx.authorization\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/transaction/{transactionID}/cancel\n  method: post\n  operationId: cancelTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - c:tx.cancellation\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/transaction/{transactionID}/refund\n  method: post\n  operationId: refundTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - c:tx.refund\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/transaction/{transactionID}/settle\n  method: post\n  operationId: settleTransaction\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - c:tx.settlement\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/transaction/kpi\n  method: get\n  operationId: kpi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:tx\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transaction/aggregation\n  method: get\n  operationId: aggregation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:tx\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cart\n  method: get\n  operationId: getCarts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:cart\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/cart\n  method: post\n  operationId: createCart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - w:cart\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cart/{id}\n  method: get\n  operationId: getCartByID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:cart\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cart/{id}\n  method: patch\n  operationId: updateCart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - u:cart\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cart/{id}\n  method:\
  \ delete\n  operationId: deleteCart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - d:cart\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cart/{id}/expire\n  method: post\n  operationId: expireCart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - u:cart\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cart/{id}/notify\n  method: post\n  operationId: notifyBuyer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - u:cart\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partner-analytics\n  method: get\n  operationId: getPartnerAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - upp:api\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reporting/report/loan-history\n  method: get\n  operationId: getLoanHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:reporting.analytics\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reporting/report/data-insight\n  method: get\n  operationId: getDataInsight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:reporting.analytics\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reporting/report/transaction\n  method: get\n  operationId: listTransactionsCSV\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:tx\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reporting/report/funding-aggregate-summary\n  method: get\n  operationId: listFundingAggregateSummaryJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:funding.funding_summary\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reporting/report/targeting-export\n  method: get\n  operationId: listTargetingExportCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:application\n    - r:tx\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reporting/report/settlement-report\n  method: get\n  operationId: listSettlementReportCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:funding.settlement_report\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reporting/report/settlement-report-legacy\n  method: get\n  operationId: getLegacySettlementReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:funding.settlement_report\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reporting/report/funding-daily-summary\n  method: get\n  operationId: listFundingDailySummaryJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:funding.funding_summary\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/payments/payment-method\n  method: post\n  operationId: createPaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - w:paymentMethod\n    - w:paymentMethod.externalCollection\n    - w:paymentMethod.manualPayment\n    - w:paymentMethod.tradeInCredit\n \
  \   audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/payments/payment-method\n  method: get\n  operationId: listPaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:paymentMethod.restricted\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/payments/payment-method/{paymentMethodID}\n  method: get\n  operationId: getPaymentMethod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:paymentMethod.restricted\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/payments/payment-method/{paymentMethodID}\n  method: delete\n  operationId: deletePaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    scope:\n    - d:paymentMethod\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/payments/payment-method/unblock-ach-account\n  method: put\n  operationId: unblockACHAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - u:payment.tool\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/payments/payment-method/access-token\n  method: post\n  operationId: createPaymentMethodAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - w:paymentMethod\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/payments/payment-method/transient-token\n  method: post\n  operationId: createPaymentMethodTransientToken\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - w:paymentMethod\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/payments/payment-method/failure/\n  method: get\n  operationId: listPaymentMethodFailures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:paymentMethod.restricted\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/payments/payment/{referenceID}\n  method: get\n  operationId: getPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:payment\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/payments/payment/bank-id/{ID}\n  method: get\n  operationId: getPaymentByBankID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:payment\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/payments/payment/cancel\n  method: put\n  operationId: cancelPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - u:payment.tool\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /api/payments/payment/fail-single-payment\n  method: put\n  operationId: failSinglePayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - u:payment.tool\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/payments/payment/{referenceID}/audit\n  method: get\n  operationId: listAudit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:payment\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/payments/refund\n  method: get\n  operationId: listRefunds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - r:payment\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated\
  \ at 32 KB (64 KB total) ---\n# Full source: https://artifacts.apis.io/getbread-com/agentic-access/getbread-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/getbread-com/agentic-access/getbread-com-agentic-access.yml
summary_line: 183 operations · 100 acting · 2 human-in-the-loop
tags:
- Company
- Buy Now Pay Later
- Consumer Financing
- Payments
- Fintech
- Credit Cards
- Ecommerce
- Webhooks
---
