---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 59
api_specs:
- filename: nautilus-analytics-api-openapi.yml
  format: yaml
  label: Nautilus Analytics API
  slug: nautilus-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-analytics-api-openapi.yml
- filename: nautilus-automations-api-openapi.yml
  format: yaml
  label: Nautilus Automations API
  slug: nautilus-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-automations-api-openapi.yml
- filename: nautilus-cancellations-api-openapi.yml
  format: yaml
  label: Nautilus Cancellations API
  slug: nautilus-cancellations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-cancellations-api-openapi.yml
- filename: nautilus-cases-api-openapi.yml
  format: yaml
  label: Nautilus Cases API
  slug: nautilus-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-cases-api-openapi.yml
- filename: nautilus-checkout-links-api-openapi.yml
  format: yaml
  label: Nautilus Checkout links API
  slug: nautilus-checkout-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-checkout-links-api-openapi.yml
- filename: nautilus-contact-lists-api-openapi.yml
  format: yaml
  label: Nautilus Contact lists API
  slug: nautilus-contact-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-contact-lists-api-openapi.yml
- filename: nautilus-contacts-api-openapi.yml
  format: yaml
  label: Nautilus Contacts API
  slug: nautilus-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-contacts-api-openapi.yml
- filename: nautilus-contract-api-openapi.yml
  format: yaml
  label: Nautilus Contract API
  slug: nautilus-contract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-contract-api-openapi.yml
- filename: nautilus-forms-api-openapi.yml
  format: yaml
  label: Nautilus Forms API
  slug: nautilus-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-forms-api-openapi.yml
- filename: nautilus-inventory-api-openapi.yml
  format: yaml
  label: Nautilus Inventory API
  slug: nautilus-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-inventory-api-openapi.yml
- filename: nautilus-legacy-api-openapi.yml
  format: yaml
  label: Nautilus Legacy API
  slug: nautilus-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-legacy-api-openapi.yml
- filename: nautilus-links-api-openapi.yml
  format: yaml
  label: Nautilus Links API
  slug: nautilus-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-links-api-openapi.yml
- filename: nautilus-marketing-api-openapi.yml
  format: yaml
  label: Nautilus Marketing API
  slug: nautilus-marketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-marketing-api-openapi.yml
- filename: nautilus-messaging-api-openapi.yml
  format: yaml
  label: Nautilus Messaging API
  slug: nautilus-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-messaging-api-openapi.yml
- filename: nautilus-pos-api-openapi.yml
  format: yaml
  label: Nautilus POS API
  slug: nautilus-pos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-pos-api-openapi.yml
- filename: nautilus-products-api-openapi.yml
  format: yaml
  label: Nautilus Products API
  slug: nautilus-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-products-api-openapi.yml
- filename: nautilus-purchases-api-openapi.yml
  format: yaml
  label: Nautilus Purchases API
  slug: nautilus-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-purchases-api-openapi.yml
- filename: nautilus-reports-api-openapi.yml
  format: yaml
  label: Nautilus Reports API
  slug: nautilus-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-reports-api-openapi.yml
- filename: nautilus-reviews-api-openapi.yml
  format: yaml
  label: Nautilus Reviews API
  slug: nautilus-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-reviews-api-openapi.yml
- filename: nautilus-sites-api-openapi.yml
  format: yaml
  label: Nautilus Sites API
  slug: nautilus-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-sites-api-openapi.yml
- filename: nautilus-surveys-api-openapi.yml
  format: yaml
  label: Nautilus Surveys API
  slug: nautilus-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-surveys-api-openapi.yml
- filename: nautilus-vouchers-api-openapi.yml
  format: yaml
  label: Nautilus Vouchers API
  slug: nautilus-vouchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-vouchers-api-openapi.yml
consequence_counts:
  physical: 2
  read: 59
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nautilus Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/email
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/message
operation_count: 62
overview: 'Nautilus exposes 62 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 59 read, 1 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nautilus
provider_slug: nautilus
slug: nautilus-agentic-access
source_filename: nautilus-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/nautilus-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 62\n  by_action_class:\n    connected: 59\n    acting: 3\n  by_consequence:\n    read: 59\n    write: 1\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/openapi.json\n  method: get\n  operationId: getPublicApiOpenApiDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cancellations/records\n  method: get\n  operationId: listCancellationRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/cancellations/records/{membershipId}\n  method: get\n  operationId: getCancellationRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites\n  method: get\n  operationId: listSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}\n  method: get\n  operationId: getSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/bay-counts\n  method: get\n  operationId: listBayCounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{productId}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/checkout-links\n  method: get\n  operationId: listCheckoutLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/checkout-links/{checkoutLinkId}\n  method: get\n  operationId: getCheckoutLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/purchases\n  method: get\n  operationId: listPurchases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/purchases/{purchaseId}\n  method: get\n  operationId: getPurchase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contact-lists\n  method: get\n  operationId: listContactLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contact-lists/{listId}\n  method: get\n  operationId: getContactList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contact-lists/{listId}/contacts\n  method: get\n  operationId: listContactListContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts\n\
  \  method: get\n  operationId: listContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts/{contactId}\n  method: get\n  operationId: getContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/marketing/signups\n  method: get\n  operationId: listMarketingSignups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/forms\n  method: get\n  operationId: listForms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/forms/{formId}\n  method: get\n  operationId: getForm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/forms/submissions\n  method: get\n  operationId: listFormSubmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/forms/{formId}/submissions\n  method: get\n  operationId: listFormSubmissionsForForm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/voucher-groups\n  method: get\n  operationId: listVoucherGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/voucher-groups/{groupId}\n  method: get\n  operationId: getVoucherGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/voucher-groups/{groupId}/vouchers\n  method: get\n  operationId: listVoucherGroupVouchers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/vouchers\n  method: get\n  operationId: listVouchers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/vouchers/{voucherId}\n  method: get\n  operationId: getVoucher\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/vouchers/redemptions\n  method: get\n  operationId: listVoucherRedemptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/links\n  method: get\n  operationId:\
  \ listLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/links/{linkId}\n  method: get\n  operationId: getLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/links/analytics\n  method: get\n  operationId: getLinkAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/links/{linkId}/analytics\n  method: get\n  operationId: getLinkAnalyticsForLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/automations\n  method: get\n  operationId: listAutomations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/automations/{automationId}\n  method: get\n  operationId: getAutomation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/automations/runs\n  method: get\n  operationId: listAutomationRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/automations/runs/{runId}\n  method: get\n  operationId: getAutomationRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/automations/{automationId}/runs\n  method: get\n  operationId: listAutomationRunsForAutomation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/surveys\n  method: get\n  operationId: listSurveys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/surveys/{surveyId}\n  method: get\n  operationId: getSurvey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/surveys/responses\n  method: get\n  operationId: listSurveyResponses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/surveys/{surveyId}/responses\n  method: get\n  operationId: listSurveyResponsesForSurvey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/surveys/{surveyId}/responses/{responseId}\n \
  \ method: get\n  operationId: getSurveyResponse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cases\n  method: get\n  operationId: listCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cases/{caseId}\n  method: get\n  operationId: getCase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reviews\n  method: get\n  operationId: listReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reviews/{reviewId}\n  method: get\n  operationId: getReview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pos/transactions\n  method: get\n  operationId: listPosTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pos/transactions/{transactionId}\n  method: get\n  operationId: getPosTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pos/customers\n  method: get\n  operationId: listPosCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pos/customers/{customerId}\n  method: get\n  operationId: getPosCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pos/recurring-accounts\n\
  \  method: get\n  operationId: listPosRecurringAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pos/recurring-accounts/{accountId}\n  method: get\n  operationId: getPosRecurringAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pos/recurring-account-details\n  method: get\n  operationId: listPosRecurringAccountDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pos/recurring-account-details/{accountId}\n  method: get\n  operationId: getPosRecurringAccountDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cancellations\n\
  \  method: get\n  operationId: getLegacyCancellationAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cancellation-survey\n  method: get\n  operationId: getLegacyCancellationSurveyAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cohorts\n  method: get\n  operationId: getLegacyCohorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/members\n  method: get\n  operationId: getLegacyMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/retention-offers\n  method: get\n  operationId: getLegacyRetentionOffers\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/inventory/expected\n  method: post\n  operationId: postExpectedDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/email\n  method: post\n  operationId: sendLegacyEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/message\n  method: post\n  operationId: sendLegacyMessage\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nautilus/agentic-access/nautilus-agentic-access.yml
summary_line: 62 operations · 3 acting
tags:
- Car Wash Software
- CRM
- Marketing Automation
- POS Integration
- AI Analytics
---
