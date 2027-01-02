---
acting_count: 64
action_class_counts:
  acting: 64
  connected: 54
api_specs:
- filename: infinicept-adjustments-api-openapi.yml
  format: yaml
  label: Infinicept Adjustments API
  slug: infinicept-adjustments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-adjustments-api-openapi.yml
- filename: infinicept-bank-account-api-openapi.yml
  format: yaml
  label: Infinicept Bank Account API
  slug: infinicept-bank-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-bank-account-api-openapi.yml
- filename: infinicept-chargebacks-api-openapi.yml
  format: yaml
  label: Infinicept Chargebacks API
  slug: infinicept-chargebacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-chargebacks-api-openapi.yml
- filename: infinicept-close-reason-api-openapi.yml
  format: yaml
  label: Infinicept Close Reason API
  slug: infinicept-close-reason-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-close-reason-api-openapi.yml
- filename: infinicept-commands-api-openapi.yml
  format: yaml
  label: Infinicept Commands API
  slug: infinicept-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-commands-api-openapi.yml
- filename: infinicept-event-center-api-openapi.yml
  format: yaml
  label: Infinicept Event Center API
  slug: infinicept-event-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-event-center-api-openapi.yml
- filename: infinicept-funding-instructions-api-openapi.yml
  format: yaml
  label: Infinicept Funding Instructions API
  slug: infinicept-funding-instructions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-funding-instructions-api-openapi.yml
- filename: infinicept-funding-return-api-openapi.yml
  format: yaml
  label: Infinicept Funding Return API
  slug: infinicept-funding-return-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-funding-return-api-openapi.yml
- filename: infinicept-hold-release-reason-api-openapi.yml
  format: yaml
  label: Infinicept Hold Release Reason API
  slug: infinicept-hold-release-reason-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-hold-release-reason-api-openapi.yml
- filename: infinicept-merchant-api-openapi.yml
  format: yaml
  label: Infinicept Merchant API
  slug: infinicept-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-merchant-api-openapi.yml
- filename: infinicept-pending-deposits-api-openapi.yml
  format: yaml
  label: Infinicept Pending Deposits API
  slug: infinicept-pending-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-pending-deposits-api-openapi.yml
- filename: infinicept-reports-api-openapi.yml
  format: yaml
  label: Infinicept Reports API
  slug: infinicept-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-reports-api-openapi.yml
- filename: infinicept-risk-exception-api-openapi.yml
  format: yaml
  label: Infinicept Risk Exception API
  slug: infinicept-risk-exception-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-risk-exception-api-openapi.yml
- filename: infinicept-transaction-api-openapi.yml
  format: yaml
  label: Infinicept Transaction API
  slug: infinicept-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-transaction-api-openapi.yml
- filename: infinicept-user-api-openapi.yml
  format: yaml
  label: Infinicept User API
  slug: infinicept-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-user-api-openapi.yml
- filename: infinicept-webhooks-api-openapi.yml
  format: yaml
  label: Infinicept Webhooks API
  slug: infinicept-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-webhooks-api-openapi.yml
consequence_counts:
  physical: 9
  read: 54
  safety-critical: 1
  write: 54
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Infinicept Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/{tenantId}/merchant/{submerchantId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/{tenantId}/Chargebacks/notification/chargeback/{chargebackId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/{tenantId}/Chargebacks/notification/{settingsId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/{tenantId}/fundinginstructions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/{tenantId}/fundinginstructions/bankaccounts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/{tenantId}/fundinginstructions/createandsubmit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/{tenantId}/fundinginstructions/{depositId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/{tenantId}/pendingdeposits/hold
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/{tenantId}/pendingdeposits/release
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/{tenantId}/webhooks/{subscriptionId}/sends/{sendId}/replay
operation_count: 118
overview: 'Infinicept exposes 118 API operations that an AI agent could call, of which 64 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 54 read, 54 write, 9 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Infinicept
provider_slug: infinicept
slug: infinicept-agentic-access
source_filename: infinicept-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/infinicept-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 118\n  by_action_class:\n    connected: 54\n    acting: 64\n  by_consequence:\n    read: 54\n    write: 54\n    physical: 9\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/{tenantId}/adjustments\n  method: get\n  operationId: Adjustments_GetAdjustments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/adjustments\n  method: post\n  operationId: Adjustments_CreateNew\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/adjustments/{id}\n  method: get\n  operationId: Adjustments_GetAdjustmentById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/bankaccount/submerchant/{submerchantId}\n  method: get\n  operationId: BankAccount_GetSubmerchantBanks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/bankaccount/submerchant/{submerchantId}\n  method: post\n  operationId: BankAccount_AddSubmerchantBankAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/bankaccount/submerchant/{submerchantId}/bankaccount/{bankAccountId}\n  method: put\n  operationId: BankAccount_UpdateBankAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/Chargebacks/paginated\n  method: get\n  operationId: Chargebacks_GetPaginated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/Chargebacks/{chargebackId}\n  method: get\n  operationId: Chargebacks_GetChargeback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/Chargebacks/documents/{chargebackId}\n  method: get\n  operationId: Chargebacks_GetDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/Chargebacks/documents/{chargebackId}\n  method: post\n  operationId: Chargebacks_UploadDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/Chargebacks/documents/{chargebackId}/{documentId}\n  method: get\n  operationId: Chargebacks_GetDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/Chargebacks/documents/delete/{documentId}\n\
  \  method: post\n  operationId: Chargebacks_DeleteDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/Chargebacks/changestatus/{chargebackId}\n  method: post\n  operationId: Chargebacks_ChangeStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/Chargebacks/notes/{chargebackId}\n  method: get\n  operationId: Chargebacks_GetNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/{tenantId}/Chargebacks/notes/{chargebackId}\n  method: post\n  operationId: Chargebacks_AddNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/Chargebacks/notes/update/{noteId}\n  method: post\n  operationId: Chargebacks_UpdateNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/Chargebacks/notes/delete/{noteId}\n  method: post\n  operationId: Chargebacks_DeleteNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/Chargebacks/notification/{settingsId}\n  method: post\n  operationId: Chargebacks_SendNotification\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/Chargebacks/notification/chargeback/{chargebackId}\n  method: post\n  operationId: Chargebacks_SendNotificationForChargeback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/Chargebacks/history/{chargebackId}\n  method: get\n  operationId: Chargebacks_GetHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/Chargebacks/achReturns\n  method: get\n  operationId: Chargebacks_GetAchReturns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/close-reasons\n  method: get\n  operationId: CloseReasons_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/close-reasons\n  method: post\n  operationId: CloseReasons_Create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/close-reasons/{id}\n  method: get\n  operationId: CloseReasons_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/close-reasons/{id}\n  method: put\n  operationId: CloseReasons_Update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/close-reasons/{id}\n  method: delete\n  operationId: CloseReasons_Delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/close-reasons/{id}/activate\n  method: post\n  operationId: CloseReasons_Activate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/commands/{commandFingerprint}\n  method: get\n  operationId: Commands_GetCommandInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/eventcenter\n  method: get\n  operationId: EventCenter_GetRecentEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/eventcenter/{eventId}\n  method: get\n  operationId: EventCenter_GetEventById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/fundinginstructions/paged\n  method: get\n  operationId: FundingInstructions_GetDepositsPaged\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/fundinginstructions/{depositId}\n  method: get\n  operationId: FundingInstructions_GetDeposit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/fundinginstructions/{depositId}\n  method: post\n  operationId: FundingInstructions_SubmitDeposit\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/fundinginstructions/submerchantdeposits/{submerchantId}\n  method: get\n  operationId: FundingInstructions_GetDepositsForSubmerchant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/fundinginstructions\n  method: post\n  operationId: FundingInstructions_CreateDeposit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/{tenantId}/fundinginstructions/createandsubmit\n  method: post\n  operationId: FundingInstructions_CreateAndSubmitDeposit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/fundinginstructions/bankaccounts\n  method: get\n  operationId: FundingInstructions_ListTenantBankAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/fundinginstructions/bankaccounts\n  method: post\n  operationId: FundingInstructions_FundBankAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/fundinginstructions/dailydeposits/paged/{submerchantId}\n  method: get\n  operationId: FundingInstructions_DailyDepositsPaginated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/fundingreturns\n  method: get\n  operationId: FundingReturns_GetAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/hold-release-reasons\n  method: get\n  operationId: HoldReleaseReasons_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/hold-release-reasons\n  method: post\n  operationId: HoldReleaseReasons_Create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/hold-release-reasons/{id}\n  method: get\n  operationId: HoldReleaseReasons_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/hold-release-reasons/{id}\n  method: put\n  operationId: HoldReleaseReasons_Update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/hold-release-reasons/{id}\n  method: delete\n  operationId: HoldReleaseReasons_Delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/merchant/{subMerchantId}\n  method: get\n  operationId: Merchant_GetSubmerchant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/merchant/identifier/{submerchantIdentifier}\n  method: get\n  operationId: Merchant_GetSubmerchantByIdentifier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/merchant/paginated\n\
  \  method: get\n  operationId: Merchant_GetSubmerchantsPaginated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/merchant/v{version}/paginated\n  method: get\n  operationId: Merchant_GetSubmerchantsPaginatedV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/merchant/MIDSummariesPaginated\n  method: get\n  operationId: Merchant_GetMIDSummariesPaginated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/merchant/{submerchantId}/hold\n  method: put\n  operationId: Merchant_HoldFunding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/merchant/{submerchantId}/release\n  method: put\n  operationId: Merchant_ReleaseFunding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/merchant/{submerchantId}/hold-release-history\n  method: get\n  operationId: Merchant_GetHoldReleaseHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/merchant/{submerchantId}\n  method: delete\n  operationId: Merchant_DeleteSubmerchant\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/{tenantId}/merchant/{submerchantId}\n  method: patch\n  operationId: Merchant_PatchSubmerchant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/merchant/{submerchantId}/identifiers\n  method: put\n  operationId: Merchant_UpdateSubmerchantIDs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/{tenantId}/merchant/board\n  method: post\n  operationId: Merchant_BoardSubmerchant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/merchant/{submerchantId}/contacts\n  method: post\n  operationId: Merchant_AddSubmerchantContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/merchant/{submerchantId}/approved-parameters\n  method: patch\n  operationId: Merchant_PatchSubmerchantApprovedParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/merchant/{submerchantId}/contacts/primary\n  method: patch\n  operationId: Merchant_PatchPrimaryContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/merchant/firstauth\n  method: post\n  operationId: Merchant_RunFirstAuth\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/merchant/firsttrans\n\
  \  method: post\n  operationId: Merchant_RunFirstTrans\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/merchant/closed-accounts/export\n  method: post\n  operationId: Merchant_GenerateClosedAccountsExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/pendingdeposits\n  method: get\n  operationId: PendingDeposits_GetPendingDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/pendingdeposits/overviews\n\
  \  method: get\n  operationId: PendingDeposits_GetPendingDepositsOverviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/pendingdeposits/overviews/{fundingProgramId}\n  method: get\n  operationId: PendingDeposits_GetPendingDepositDailyOverviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/pendingdeposits/submerchant-overviews/{fundingProgramId}\n  method: get\n  operationId: PendingDeposits_GetPendingDepositSubmerchantOverviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/pendingdeposits/hold\n  method: put\n  operationId: PendingDeposits_HoldPendingDeposits\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/pendingdeposits/release\n  method: put\n  operationId: PendingDeposits_ReleasePendingDeposits\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/Reports/delivery-configuration\n  method: get\n  operationId: Reports_GetExportDeliveryConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/{tenantId}/Reports/delivery-configuration\n  method: post\n  operationId: Reports_CreateExportDeliveryConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/Reports/delivery-configuration/{type}\n  method: delete\n  operationId: Reports_DeleteExportDeliveryConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/riskexceptions/paginated\n  method: get\n  operationId: RiskExceptions_GetAllPaginated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/riskexceptions/{riskExceptionId}\n  method: get\n  operationId: RiskExceptions_GetRiskException\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/riskexceptions/submerchantbatchexceptionsummaries\n  method: get\n  operationId: RiskExceptions_GetSubmerchantBatchExceptionSummaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/riskexceptions/submerchantbatchexceptionsummary/{submerchantId}/{riskExceptionBatchDate}\n  method: get\n  operationId: RiskExceptions_GetSubmerchantRiskExceptionBatchDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/riskexceptions/definitions/paginated\n\
  \  method: get\n  operationId: RiskExceptionDefinitions_GetPaginated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/riskexceptions/definitions\n  method: put\n  operationId: RiskExceptionDefinitions_CreateOrUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/riskexceptions/notes/{riskExceptionId}\n  method: get\n  operationId: RiskExceptions_GetNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/riskexceptions/notes/{riskExceptionId}\n  method: post\n  operationId: RiskExceptions_AddNote\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/transactions/paginated\n  method: get\n  operationId: Transactions_GetPaginated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/transactions/export/schedule/{scheduleId}\n  method: post\n  operationId: Transactions_GenerateScheduledExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/transactions/{transactionId}\n  method:\
  \ get\n  operationId: Transactions_GetById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/transactions/identifier\n  method: get\n  operationId: Transactions_GetByIdentifier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/transactions\n  method: post\n  operationId: Transactions_CreateNew\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/transactions/{transactionId}/hold\n  method: put\n  operationId: Transactions_HoldFunding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/transactions/{transactionId}/release\n  method: put\n  operationId: Transactions_ReleaseFunding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/transactions/{transactionId}/hold-release-history\n  method: get\n  operationId: Transactions_GetHoldReleaseHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{tenantId}/transactions/updateStatus\n  method: put\n  operationId: Transactions_UpdateTransactionStatus\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/transactions/holdmultiple\n  method: put\n  operationId: Transactions_HoldMultipleFunding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/transactions/holdmultiple/filter\n  method: put\n  operationId: Transactions_HoldMultipleFundingWithFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/transactions/releasemultiple\n  method: put\n  operationId: Transactions_ReleaseMultipleFunding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/transactions/releasemultiple/filter\n  method: put\n  operationId: Transactions_ReleaseMultipleFundingWithFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/transactions/{transactionId}/archive\n  method: put\n  operationId: Transactions_ArchiveFunding\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/transactions/{transactionId}/unarchive\n  method: put\n  operationId: Transactions_UnarchiveFunding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/transactions/archivemultiple\n  method: put\n  operationId: Transactions_ArchiveMultipleFunding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/{tenantId}/transactions/archivemultiple/filter\n  method: put\n  operationId: Transactions_ArchiveMultipleFundingWithFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (38 KB total) ---\n# Full source: https://artifacts.apis.io/infinicept/agentic-access/infinicept-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/infinicept/agentic-access/infinicept-agentic-access.yml
summary_line: 118 operations · 64 acting · 1 human-in-the-loop
tags:
- Payments
- Fintech
- Embedded Payments
- API Platform
- B2B
---
