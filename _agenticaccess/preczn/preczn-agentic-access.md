---
acting_count: 54
action_class_counts:
  acting: 54
  connected: 41
api_specs:
- filename: preczn-bin-lookup-api-openapi.yml
  format: yaml
  label: Preczn BIN Lookup API
  slug: preczn-bin-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-bin-lookup-api-openapi.yml
- filename: preczn-boarding-domains-api-openapi.yml
  format: yaml
  label: Preczn Boarding Domains API
  slug: preczn-boarding-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-boarding-domains-api-openapi.yml
- filename: preczn-boarding-form-templates-api-openapi.yml
  format: yaml
  label: Preczn Boarding Form Templates API
  slug: preczn-boarding-form-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-boarding-form-templates-api-openapi.yml
- filename: preczn-boarding-forms-api-openapi.yml
  format: yaml
  label: Preczn Boarding Forms API
  slug: preczn-boarding-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-boarding-forms-api-openapi.yml
- filename: preczn-loans-api-openapi.yml
  format: yaml
  label: Preczn Loans API
  slug: preczn-loans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-loans-api-openapi.yml
- filename: preczn-merchant-contacts-api-openapi.yml
  format: yaml
  label: Preczn Merchant Contacts API
  slug: preczn-merchant-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-merchant-contacts-api-openapi.yml
- filename: preczn-merchant-locations-api-openapi.yml
  format: yaml
  label: Preczn Merchant Locations API
  slug: preczn-merchant-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-merchant-locations-api-openapi.yml
- filename: preczn-merchant-vault-api-openapi.yml
  format: yaml
  label: Preczn Merchant Vault API
  slug: preczn-merchant-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-merchant-vault-api-openapi.yml
- filename: preczn-payment-processing-api-openapi.yml
  format: yaml
  label: Preczn Payment Processing API
  slug: preczn-payment-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-payment-processing-api-openapi.yml
- filename: preczn-payment-tokens-api-openapi.yml
  format: yaml
  label: Preczn Payment Tokens API
  slug: preczn-payment-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-payment-tokens-api-openapi.yml
- filename: preczn-plans-api-openapi.yml
  format: yaml
  label: Preczn Plans API
  slug: preczn-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-plans-api-openapi.yml
- filename: preczn-requirements-template-api-openapi.yml
  format: yaml
  label: Preczn Requirements Template API
  slug: preczn-requirements-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-requirements-template-api-openapi.yml
- filename: preczn-saq-api-openapi.yml
  format: yaml
  label: Preczn SAQ API
  slug: preczn-saq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-saq-api-openapi.yml
- filename: preczn-session-management-api-openapi.yml
  format: yaml
  label: Preczn Session Management API
  slug: preczn-session-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-session-management-api-openapi.yml
- filename: preczn-token-migrations-api-openapi.yml
  format: yaml
  label: Preczn Token Migrations API
  slug: preczn-token-migrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-token-migrations-api-openapi.yml
- filename: preczn-webhooks-api-api-openapi.yml
  format: yaml
  label: Preczn Webhooks API
  slug: preczn-webhooks-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-webhooks-api-api-openapi.yml
consequence_counts:
  physical: 4
  read: 41
  safety-critical: 1
  write: 49
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Preczn Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/merchants/{merchantId}/connections/{connectionId}/reset
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/saq/{id}/connection/{connectionId}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tokens
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/tokens/{tokenId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/transactions
operation_count: 95
overview: 'Preczn exposes 95 API operations that an AI agent could call, of which 54 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 41 read, 49 write, 4 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Preczn
provider_slug: preczn
slug: preczn-agentic-access
source_filename: preczn-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: generated\nsource: openapi/preczn-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 95\n  by_action_class:\n    acting: 54\n    connected: 41\n  by_consequence:\n    write: 49\n    read: 41\n    safety-critical: 1\n    physical: 4\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/binlookup\n  method: post\n  operationId: binLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/boarding-domains\n  method: post\n  operationId: createBoardingDomain\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/boarding-domains\n  method: get\n  operationId: getBoardingDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/boarding-domains\n  method: delete\n  operationId: deleteBoardingDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/boarding-domains/detail\n  method: get\n  operationId: getBoardingDomain\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/formTemplates\n  method: post\n  operationId: createFormTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/formTemplates\n  method: get\n  operationId: getAllFormTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/formTemplates/{id}\n  method: patch\n  operationId: updateFormTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /v1/formTemplates/{id}\n  method: get\n  operationId: getFormTemplateByID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms\n  method: post\n  operationId: createForm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/merchant/{merchantId}\n  method: get\n  operationId: getMerchantForms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/{formId}\n  method: get\n  operationId: getForm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/{formId}/ConnectionSpecificRequirements\n  method: get\n  operationId: getConnectionSpecificRequirements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/{formId}/ConnectionSpecificRequirements\n  method: patch\n  operationId: updateConnectionSpecificRequirements\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{formId}/connections/contact-roles\n  method: put\n  operationId: putFormConnectionContactRoles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{formId}/connections/contact-roles\n  method: get\n  operationId: getFormConnectionContactRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/{formId}/contacts\n  method: get\n  operationId: listFormContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/{formId}/contacts/{contactId}\n  method: patch\n  operationId: patchFormContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{formId}/locations\n\
  \  method: post\n  operationId: createFormLocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{formId}/locations\n  method: get\n  operationId: listFormLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/{formId}/locations/{locationId}\n  method: get\n  operationId: getFormLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/{formId}/locations/{locationId}\n  method: patch\n  operationId: updateFormLocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{formId}/locations/{locationId}\n  method: delete\n  operationId: deleteFormLocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{formId}/primary-location\n  method: put\n  operationId: setFormPrimaryLocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{formId}/termsAndConditions\n  method: get\n\
  \  operationId: getTermsAndConditions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/loans\n  method: get\n  operationId: getLoans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/loans/{loanId}\n  method: get\n  operationId: getLoan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merchants\n  method: get\n  operationId: listMerchants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merchants\n  method: post\n  operationId: createMerchant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}\n  method: get\n  operationId: getMerchant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merchants/{merchantId}\n  method: patch\n  operationId: updateMerchant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}\n  method: delete\n  operationId: deleteMerchant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/attachments\n  method: post\n  operationId: addMerchantAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/bankaccounts\n  method: post\n  operationId: addMerchantBank\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/bankaccounts/{bankId}\n  method: patch\n  operationId: patchBankDetails\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/bankaccounts/{bankId}/documents\n  method: post\n  operationId: addBankingAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/bankaccounts/{bankId}/documents/{documentId}\n  method: put\n  operationId: updateBankAccountAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/connections/{connectionId}\n  method: patch\n  operationId: patchConnectionDetails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/connections/{connectionId}/available-platform-connections\n  method: get\n  operationId: getAvailablePlatformConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merchants/{merchantId}/connections/{connectionId}/billing-groups\n  method: get\n  operationId: getMerchantConnectionBillingGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merchants/{merchantId}/connections/{connectionId}/billing-groups\n  method: post\n  operationId: addBillingGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/connections/{connectionId}/billing-groups/{billingGroupId}\n  method: delete\n  operationId: deleteBillingGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/connections/{connectionId}/close\n  method: post\n  operationId: closeMerchantAccountAtConnection\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/connections/{connectionId}/contact-roles\n  method: put\n  operationId: putMerchantConnectionContactRoles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/connections/{connectionId}/contact-roles\n  method: get\n  operationId: getMerchantConnectionContactRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merchants/{merchantId}/connections/{connectionId}/onboard\n\
  \  method: post\n  operationId: onboardMerchantToConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/connections/{connectionId}/reset\n  method: post\n  operationId: resetMerchantConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/merchants/{merchantId}/contacts\n  method: post\n  operationId: createMerchantContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/contacts\n  method: get\n  operationId: listMerchantContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merchants/{merchantId}/contacts/{contactId}\n  method: get\n  operationId: getMerchantContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merchants/{merchantId}/contacts/{contactId}\n  method: patch\n  operationId: updateMerchantContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/locations\n  method: post\n  operationId: createMerchantLocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/locations\n  method: get\n  operationId: listMerchantLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merchants/{merchantId}/locations/{locationId}\n  method: get\n  operationId: getMerchantLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merchants/{merchantId}/locations/{locationId}\n  method: patch\n  operationId:\
  \ updateMerchantLocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/locations/{locationId}\n  method: delete\n  operationId: deleteMerchantLocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/owners\n  method: post\n  operationId: addMerchantOwner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/owners/{ownerId}\n  method: patch\n  operationId: updateMerchantOwner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/owners/{ownerId}/attachments\n  method: post\n  operationId: addOwnerAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/owners/{ownerId}/attachments/{attachmentId}\n  method: put\n  operationId: updateOwnerAttachment\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchants/{merchantId}/requirement\n  method: get\n  operationId: getMerchantRequirement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/plans\n  method: get\n  operationId: getPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/requirements\n  method: get\n  operationId: getPlatformRequirementTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/requirements\n  method: post\n  operationId: createRequirementsTemplate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/requirements/supportedParameters/{connection}\n  method: get\n  operationId: getConnectionParameters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/requirements/{requirementsTemplateId}\n  method: get\n  operationId: getRequirementsTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/requirements/{requirementsTemplateId}\n  method: patch\n  operationId: updateRequirementsTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/requirements/{requirementsTemplateId}\n  method: delete\n  operationId: deleteRequirementsTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/saq\n  method: post\n  operationId: createSaq\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/saq/merchant/{merchantId}\n  method: get\n  operationId: getMerchantSaqs\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/saq/sign/{saqId}\n  method: post\n  operationId: signPDF\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/saq/template/upload\n  method: post\n  operationId: uploadSAQTemplatePdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/saq/upload/{id}\n  method: post\n  operationId: uploadSignedSAQPdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/saq/{id}\n  method: get\n  operationId: getSaq\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/saq/{id}/connection/{connectionId}/send\n  method: post\n  operationId: sendSaqToConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/saq/{id}/file/draft\n  method: get\n  operationId: getDraftPDF\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/saq/{id}/file/signed\n  method: get\n  operationId: getSignedPDF\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/saq/{saqId}\n  method: patch\n  operationId: updateSaq\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions\n  method: post\n  operationId: createClientSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/token-migrations\n\
  \  method: post\n  operationId: createTokenMigration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/token-migrations\n  method: get\n  operationId: listTokenMigrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/token-migrations/{tokenMigrationId}\n  method: get\n  operationId: getTokenMigration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/token-migrations/{tokenMigrationId}/report\n  method: get\n  operationId: downloadTokenMigrationReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tokens\n  method: post\n  operationId: createToken\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tokens\n  method: get\n  operationId: listTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tokens/{tokenId}\n  method: get\n  operationId: getToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tokens/{tokenId}\n  method: patch\n  operationId: updateToken\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions\n  method: post\n  operationId: processTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions\n  method: get\n  operationId: listTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions/{transactionId}\n  method: get\n  operationId: getTransaction\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: getWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{webhookId}\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{webhookId}\n  method: delete\n  operationId: deleteWebhook\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhookId}\n  method: patch\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/preczn/agentic-access/preczn-agentic-access.yml
summary_line: 95 operations · 54 acting · 1 human-in-the-loop
tags:
- Company
- Data
- Technology
- Platform
---
