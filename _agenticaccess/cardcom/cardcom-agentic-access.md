---
acting_count: 38
action_class_counts:
  acting: 38
  connected: 24
api_specs:
- filename: cardcom-account-api-openapi.yml
  format: yaml
  label: Cardcom Account API
  slug: cardcom-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-account-api-openapi.yml
- filename: cardcom-companyoperations-api-openapi.yml
  format: yaml
  label: Cardcom Company Operations API
  slug: cardcom-companyoperations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-companyoperations-api-openapi.yml
- filename: cardcom-documents-api-openapi.yml
  format: yaml
  label: Cardcom Documents API
  slug: cardcom-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-documents-api-openapi.yml
- filename: cardcom-financial-api-openapi.yml
  format: yaml
  label: Cardcom Financial API
  slug: cardcom-financial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-financial-api-openapi.yml
- filename: cardcom-lowprofile-api-openapi.yml
  format: yaml
  label: Cardcom Low Profile API
  slug: cardcom-lowprofile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-lowprofile-api-openapi.yml
- filename: cardcom-recuringpayments-api-openapi.yml
  format: yaml
  label: Cardcom Recuring Payments API
  slug: cardcom-recuringpayments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-recuringpayments-api-openapi.yml
- filename: cardcom-suspendeddealsjson-api-openapi.yml
  format: yaml
  label: Cardcom Suspended Deals JSON API
  slug: cardcom-suspendeddealsjson-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-suspendeddealsjson-api-openapi.yml
- filename: cardcom-taptransactions-api-openapi.yml
  format: yaml
  label: Cardcom Tap Transactions API
  slug: cardcom-taptransactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-taptransactions-api-openapi.yml
- filename: cardcom-transactions-api-openapi.yml
  format: yaml
  label: Cardcom Transactions API
  slug: cardcom-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-transactions-api-openapi.yml
consequence_counts:
  physical: 13
  read: 24
  safety-critical: 1
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Cardcom Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v11/Financial/CreditCardTransactionsHalted
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v11/Documents/CancelDoc
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v11/Documents/SendAllDocumentsToEmail
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v11/Financial/BankDeposites
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v11/Financial/CancelDigitalBankTransfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v11/Financial/CreateNewDigitalBankTransferRequest
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v11/Financial/MerchentsHovaZeheutGroupsFuture
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v11/Financial/SupplierApprovalForDWTransfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v11/Financial/TransferFromDigitalBank
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v11/RecuringPayments/ChangeStatusForHistoryRecurringToIrrevocable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v11/RecuringPayments/GetMuhlafim
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v11/RecuringPayments/GetMuhlafimByDate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v11/SuspendedDeals/Charge
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v11/Transactions/RefundByTransactionId
operation_count: 62
overview: 'Cardcom exposes 62 API operations that an AI agent could call, of which 38 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 24 write, 13 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cardcom
provider_slug: cardcom
slug: cardcom-agentic-access
source_filename: cardcom-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: generated\nsource: openapi/cardcom-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 62\n  by_action_class:\n    acting: 38\n    connected: 24\n  by_consequence:\n    write: 24\n    read: 24\n    physical: 13\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v11/LowProfile/Create\n  method: post\n  operationId: LowProfile_Create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/LowProfile/GetLpResult\n  method: post\n  operationId:\
  \ LowProfile_GetLpResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/RecuringPayments/GetMuhlafimFile\n  method: post\n  operationId: RecuringPayments_GetMuhlafimFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/RecuringPayments/GetMuhlafim\n  method: post\n  operationId: RecuringPayments_GetMuhlafim\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/RecuringPayments/GetRecurringPayment\n  method: get\n  operationId: RecuringPayments_GetRecurringPayment\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/RecuringPayments/GetRecurringPaymentHistory\n  method: get\n  operationId: RecuringPayments_GetRecurringPaymentHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/RecuringPayments/GetMuhlafimByDate\n  method: post\n  operationId: RecuringPayments_GetMuhlafimByDate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/RecuringPayments/IsBankNumberValid\n  method: get\n  operationId: RecuringPayments_IsBankNumberValid\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/RecuringPayments/ChangeStatusForHistoryRecurringToIrrevocable\n  method: post\n  operationId: RecuringPayments_ChangeStatusForHistoryRecurringToIrrevocable\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/Account/GetByAccountId\n  method: post\n  operationId: Account_GetByAccountId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/Transactions/ListTransactions\n  method: post\n  operationId: Transactions_ListTransactions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/Transactions/GetTransactionInfoById\n  method: post\n  operationId: Transactions_GetTransactionInfoById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/Transactions/Transaction\n  method: post\n  operationId: Transactions_Transaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/Transactions/RefundByTransactionId\n  method: post\n  operationId: Transactions_RefundByTransactionId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/Transactions/SpecialTransactions\n  method: post\n  operationId: Transactions_SpecialTransactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/Transactions/GetTransactionByExternalUniqTran\n  method: post\n  operationId: Transactions_GetTransactionByExternalUniqTran\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/Documents/CreateDocument\n  method: post\n  operationId: Documents_CreateDocument\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/Documents/CancelDoc\n  method: post\n  operationId: Documents_CancelDoc\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/Documents/SendAllDocumentsToEmail\n  method: post\n  operationId: Documents_SendAllDocumentsToEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/Documents/GetReport\n  method: post\n  operationId: Documents_GetReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/Documents/CrossDocument\n  method: post\n  operationId: Documents_CrossDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/Documents/CreateDocumentUrl\n  method: post\n  operationId: Documents_CreateDocumentUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/Documents/ExternalShopCreateDocument\n  method: post\n  operationId: Documents_ExternalShopCreateDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/CompanyOperations/GetCompanyStatus\n  method: get\n  operationId: CompanyOperations_GetCompanyStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/CompanyOperations/GetCompanyStatusV2\n  method: get\n  operationId: CompanyOperations_GetCompanyStatusV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/CompanyOperations/AddDocumentToCompany\n  method: post\n  operationId: CompanyOperations_AddDocumentToCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/CompanyOperations/ValidateCompanyCreation\n  method: post\n  operationId: CompanyOperations_ValidateCompanyCreation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/CompanyOperations/NewCompany\n  method: post\n  operationId: CompanyOperations_NewCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/CompanyOperations/OpenDigitalBankToAnExistingSapak\n  method: post\n  operationId: CompanyOperations_OpenDigitalBankToAnExistingSapak\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/CompanyOperations/CloseCompany\n  method: post\n  operationId: CompanyOperations_CloseCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/CompanyOperations/ReOpenCompany\n\
  \  method: post\n  operationId: CompanyOperations_ReOpenCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/CompanyOperations/GetCities\n  method: get\n  operationId: CompanyOperations_GetCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/CompanyOperations/GetStreets\n  method: get\n  operationId: CompanyOperations_GetStreets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/CompanyOperations/GetCountries\n  method: get\n  operationId: CompanyOperations_GetCountries\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/CompanyOperations/GetBanks\n  method: get\n  operationId: CompanyOperations_GetBanks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/CompanyOperations/GetBanksBranches\n  method: get\n  operationId: CompanyOperations_GetBanksBranches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/CompanyOperations/GetMainMCCs\n  method: get\n  operationId: CompanyOperations_GetMainMCCs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/CompanyOperations/GetSubMCCs\n  method: get\n  operationId: CompanyOperations_GetSubMCCs\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/CompanyOperations/MeagedAddCompany\n  method: post\n  operationId: CompanyOperations_MeagedAddCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/CompanyOperations/MeagedGetCompanyInfo\n  method: post\n  operationId: CompanyOperations_MeagedGetCompanyInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/Financial/SupplierApprovalForDWTransfer\n  method: post\n  operationId:\
  \ Financial_SupplierApprovalForDWTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/Financial/TransferFromDigitalBank\n  method: post\n  operationId: Financial_TransferFromDigitalBank\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/Financial/CancelDigitalBankTransfer\n  method: post\n  operationId: Financial_CancelDigitalBankTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/Financial/GetMoneyTransfers\n  method: post\n  operationId: Financial_GetMoneyTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/Financial/CreateNewDigitalBankTransferRequest\n  method: post\n  operationId: Financial_CreateNewDigitalBankTransferRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v11/Financial/GetDigitalBankBalance\n  method: post\n  operationId: Financial_GetDigitalBankBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/Financial/CreditCardTransactions\n  method: post\n  operationId: Financial_CreditCardTransactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/Financial/CreditCardTransactionsHalted\n  method: post\n  operationId: Financial_CreditCardTransactionsHalted\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v11/Financial/FinancialTransactions\n  method: post\n  operationId: Financial_FinancialTransactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/Financial/BankDeposites\n  method: post\n  operationId: Financial_BankDeposites\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/Financial/GetSlikaInvoices\n  method: post\n  operationId: Financial_GetSlikaInvoices\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v11/Financial/MerchentsHovaZeheutGroupsFuture\n  method: post\n  operationId: Financial_MerchentsHovaZeheutGroupsFuture\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/TapTransactions/PrepareDevice\n  method: post\n  operationId: TapTransactions_PrepareDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v11/TapTransactions/ProcessSDKTransaction\n  method: post\n  operationId: TapTransactions_ProcessSDKTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/TapTransactions/GetTransactions\n  method: post\n  operationId: TapTransactions_GetTransactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/TapTransactions/GetDevices\n  method: post\n  operationId: TapTransactions_GetDevices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v11/TapTransactions/UpdateWebhookSettings\n  method: post\n  operationId: TapTransactions_UpdateWebhookSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/SuspendedDeals/GetSuspendedDeals\n  method: post\n  operationId: SuspendedDealsJson_GetSuspendedDeals\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/SuspendedDeals/GetSuspendedDealInfo\n  method: post\n  operationId: SuspendedDealsJson_GetSuspendedDealInfo\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/SuspendedDeals/Charge\n  method: post\n  operationId: SuspendedDealsJson_Charge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v11/SuspendedDeals/Cancel\n  method: post\n  operationId: SuspendedDealsJson_Cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v11/SuspendedDeals/UpdateSuspendedDealInfo\n  method: post\n  operationId: SuspendedDealsJson_UpdateSuspendedDealInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/cardcom/agentic-access/cardcom-agentic-access.yml
summary_line: 62 operations · 38 acting · 1 human-in-the-loop
tags:
- Company
- Payments
- Fintech
- Merchant Services
---
