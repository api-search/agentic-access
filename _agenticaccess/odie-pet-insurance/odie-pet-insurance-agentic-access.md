---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 23
api_specs:
- filename: odie-pet-insurance-breed-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Breed API
  slug: odie-pet-insurance-breed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-breed-api-openapi.yml
- filename: odie-pet-insurance-cart-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Cart API
  slug: odie-pet-insurance-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-cart-api-openapi.yml
- filename: odie-pet-insurance-claim-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Claim API
  slug: odie-pet-insurance-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-claim-api-openapi.yml
- filename: odie-pet-insurance-document-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Document API
  slug: odie-pet-insurance-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-document-api-openapi.yml
- filename: odie-pet-insurance-pet-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Pet API
  slug: odie-pet-insurance-pet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-pet-api-openapi.yml
- filename: odie-pet-insurance-policy-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Policy API
  slug: odie-pet-insurance-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-policy-api-openapi.yml
- filename: odie-pet-insurance-quote-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Quote API
  slug: odie-pet-insurance-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-quote-api-openapi.yml
- filename: odie-pet-insurance-renewals-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Renewals API
  slug: odie-pet-insurance-renewals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-renewals-api-openapi.yml
- filename: odie-pet-insurance-user-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance User API
  slug: odie-pet-insurance-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-user-api-openapi.yml
- filename: odie-pet-insurance-webhook-events-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Webhook Events API
  slug: odie-pet-insurance-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-webhook-events-api-openapi.yml
consequence_counts:
  physical: 10
  read: 23
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Odie Pet Insurance Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/cart/{cartId}/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/claim/{claimNumber}/payment-method
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/user/{userId}/claims/payment-methods
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/user/{userId}/claims/payment-methods/default
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/user/{userId}/claims/payment-methods/{paymentMethodId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/user/{userId}/claims/payment-methods/{paymentMethodId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/user/{userId}/payment-method
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v2/claim/{claimNumber}/review-documents
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/renewals/renewal_created/send-webhooks
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/renewals/renewal_renewed/send-webhooks
operation_count: 47
overview: 'Odie Pet Insurance exposes 47 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 14 write, and 10 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Odie Pet Insurance
provider_slug: odie-pet-insurance
slug: odie-pet-insurance-agentic-access
source_filename: odie-pet-insurance-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: generated\nsource: openapi/odie-pet-insurance-insurance-service-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 47\n  by_action_class:\n    connected: 23\n    acting: 24\n  by_consequence:\n    read: 23\n    write: 14\n    physical: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /partner/last-quote\n  method: get\n  operationId: getLastQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/quote\n  method: post\n  operationId: createQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/quotes\n  method: get\n  operationId: getQuotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/breed\n  method: get\n  operationId: getBreeds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/breed/{breedId}\n  method: get\n  operationId: getBreedById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cart\n  method: post\n  operationId: setCart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cart/{cartId}\n  method: get\n  operationId: getCart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cart/{cartId}\n  method: patch\n  operationId: updateCart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cart/{cartId}/checkout\n  method: post\n  operationId: checkoutCart\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/claim/{claimNumber}\n  method: get\n  operationId: getClaim\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/claim/{claimNumber}/last-payment\n  method: get\n  operationId: lastClaimPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/claim/{claimNumber}/payment-method\n  method: post\n  operationId: submitClaimPaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/claim/{claimNumber}/webhook\n\
  \  method: patch\n  operationId: setClaimWebhookUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/document/presigned-url\n  method: get\n  operationId: getPresignedUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pet/{petId}\n  method: get\n  operationId: getPet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pet/{petId}\n  method: patch\n  operationId: updatePet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pet/{petId}/documents\n  method: post\n  operationId: createPetDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/policy/{policyNumber}\n  method: get\n  operationId: getPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/policy/{policyNumber}/add-routine-care\n  method: post\n  operationId: addRoutineCare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/policy/{policyNumber}/cancel\n  method: post\n  operationId: cancelPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/policy/{policyNumber}/cancellation-inquiry\n  method: get\n  operationId: cancelPolicyInquiry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/policy/{policyNumber}/claims\n  method: get\n  operationId: getClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/policy/{policyNumber}/claims\n  method: post\n  operationId: createClaim\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/policy/{policyNumber}/documents\n  method: post\n  operationId: createPolicyDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/policy/{policyNumber}/webhook\n  method: patch\n  operationId: setPolicyWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/quote/{quoteNumber}\n  method: get\n  operationId: getQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/renewals/daily\n  method: get\n  operationId: getDailyPolicyRenewal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/renewals/monthly\n  method: get\n  operationId: getMonthlyPolicyRenewal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user/{userId}\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user/{userId}\n  method: patch\n  operationId: updateUser\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/user/{userId}/billing\n  method: get\n  operationId: getBilling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user/{userId}/claims/payment-methods\n  method: get\n  operationId: getClaimsPaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user/{userId}/claims/payment-methods\n  method: post\n  operationId: createClaimsPaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/user/{userId}/claims/payment-methods/default\n  method: get\n  operationId: getClaimsDefaultPaymentMethod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user/{userId}/claims/payment-methods/default\n  method: post\n  operationId: setClaimsDefaultPaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/user/{userId}/claims/payment-methods/{paymentMethodId}\n  method: get\n  operationId: getClaimsPaymentMethod\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user/{userId}/claims/payment-methods/{paymentMethodId}\n  method: patch\n  operationId: updateClaimsPaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/user/{userId}/claims/payment-methods/{paymentMethodId}\n  method: delete\n  operationId: deleteClaimsPaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/user/{userId}/payment-method\n  method: post\n  operationId: updateUserPaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/user/{userId}/policies\n  method: get\n  operationId: getPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-events/resend-latest-webhook-events\n  method: post\n  operationId: resendLatestWebhookEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/claim/{claimNumber}/documents\n  method: post\n  operationId: createClaimDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/claim/{claimNumber}/review-documents\n  method: patch\n  operationId: reviewDocuments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/renewals/renewal_created\n  method: get\n  operationId: getRenewalCreatedWebhookPayloads\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/renewals/renewal_created/send-webhooks\n  method: post\n  operationId: sendRenewalCreatedWebhookPayloads\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/renewals/renewal_renewed\n  method: get\n  operationId: getRenewalRenewedWebhookPayloads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/renewals/renewal_renewed/send-webhooks\n  method: post\n  operationId: sendRenewalRenewedWebhookPayloads\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/odie-pet-insurance/agentic-access/odie-pet-insurance-agentic-access.yml
summary_line: 47 operations · 24 acting
tags:
- Insurance
- Pets
- Health
- Wellness
- United States
---
