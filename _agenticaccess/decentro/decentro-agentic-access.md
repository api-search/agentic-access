---
acting_count: 38
action_class_counts:
  acting: 38
  connected: 24
api_specs:
- filename: decentro-kyc-api-openapi.yml
  format: yaml
  label: Decentro KYC & Onboarding API
  slug: kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-kyc-api-openapi.yml
- filename: decentro-virtual-accounts-api-openapi.yml
  format: yaml
  label: Decentro Virtual Accounts API
  slug: virtual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-virtual-accounts-api-openapi.yml
- filename: decentro-accounts-api-openapi.yml
  format: yaml
  label: Decentro Accounts API
  slug: decentro-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-accounts-api-openapi.yml
- filename: decentro-forensics-api-openapi.yml
  format: yaml
  label: Decentro Forensics API
  slug: decentro-forensics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-forensics-api-openapi.yml
- filename: decentro-journals-api-openapi.yml
  format: yaml
  label: Decentro Journals API
  slug: decentro-journals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-journals-api-openapi.yml
- filename: decentro-transactions-api-openapi.yml
  format: yaml
  label: Decentro Transactions API
  slug: decentro-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-transactions-api-openapi.yml
- filename: decentro-verification-api-openapi.yml
  format: yaml
  label: Decentro Verification API
  slug: decentro-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-verification-api-openapi.yml
- filename: decentro-auth-api-openapi.yml
  format: yaml
  label: Decentro Auth API
  slug: decentro-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-auth-api-openapi.yml
- filename: decentro-banking-api-openapi.yml
  format: yaml
  label: Decentro Banking API
  slug: decentro-banking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-banking-api-openapi.yml
- filename: decentro-decentro-api-openapi.yml
  format: yaml
  label: Decentro Decentro API
  slug: decentro-decentro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-decentro-api-openapi.yml
- filename: decentro-deposit-simulation-api-openapi.yml
  format: yaml
  label: Decentro Deposit Simulation API
  slug: decentro-deposit-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-deposit-simulation-api-openapi.yml
- filename: decentro-payments-api-openapi.yml
  format: yaml
  label: Decentro Payments API
  slug: decentro-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-payments-api-openapi.yml
- filename: decentro-collections-api-openapi.yml
  format: yaml
  label: Decentro Collections API
  slug: decentro-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-collections-api-openapi.yml
consequence_counts:
  physical: 22
  read: 24
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Decentro Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deposit_simulation/ecollect
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/banking/account/virtual
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/banking/account/virtual_transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/banking/settlement_account_setup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/enach/bulk/mandate/presentation/status?decentro_txn_id=XX&page=1
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/enach/mandate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/enach/mandate/execute
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/enach/mandate/execute/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/enach/mandate/manage
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/netbanking/intent
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/netbanking/qr
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/netbanking/redirection
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/rpd/intent
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/transaction/action
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/upi/autopay/mandate/link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/upi/autopay/mandate/manage
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/upi/autopay/mandate/notify
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/upi/autopay/mandate/presentation
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/upi/collect
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/upi/link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/upi/qr
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/payments/upi/refund
operation_count: 62
overview: 'Decentro exposes 62 API operations that an AI agent could call, of which 38 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 16 write, and 22 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Decentro
provider_slug: decentro
slug: decentro-agentic-access
source_filename: decentro-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/decentro-accounts-api-openapi.yml, openapi/decentro-auth-api-openapi.yml, openapi/decentro-banking-api-openapi.yml,\n  openapi/decentro-decentro-api-openapi.yml, openapi/decentro-deposit-simulation-api-openapi.yml,\n  openapi/decentro-forensics-api-openapi.yml, openapi/decentro-journals-api-openapi.yml, openapi/decentro-kyc-api-openapi.yml,\n  openapi/decentro-payments-api-openapi.yml, openapi/decentro-transactions-api-openapi.yml,\n  openapi/decentro-verification-api-openapi.yml, openapi/decentro-virtual-accounts-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 62\n  by_action_class:\n    acting: 38\n    connected: 24\n  by_consequence:\n    write: 16\n    read: 24\n\
  \    physical: 22\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/ledger/account\n  method: post\n  operationId: createLedgerAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/ledger/account/{id}\n  method: get\n  operationId: getLedgerAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/auth/token\n  method: get\n  operationId: testing-credentials-v3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/banking/account/virtual\n  method: post\n  operationId: payments_api-virtualaccounts3-create-va\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/banking/account/virtual\n  method: get\n  operationId: get-virtual-account-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/banking/balance\n  method: get\n  operationId: payments_api-virtualaccounts3-balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/banking/settlement_account_setup\n  method: post\n  operationId: payments_api-settlementsv3-manage-settlement\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/banking/account/statement\n  method: get\n  operationId: payments_api-virtualaccounts3-statement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/banking/register_remitter_account\n  method: post\n  operationId: remitter-whitelisting-1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/banking/manage_split_settlement\n  method: post\n  operationId: add-split-settlement-rule-api\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/banking/manage_split_settlement\n  method: put\n  operationId: update-split-settlement-rule-api\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/banking/manage_split_settlement\n  method: get\n  operationId: get-split-settlement-rule-api\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/banking/account/virtual_transfer\n  method: post\n  operationId: virtual-transfer-api\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/banking/settlement_account_details\n  method: get\n  operationId: get-settlement-account-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/banking/manage_default_settlement_configuration\n  method: post\n  operationId: set-default-split-settlement-rule-configuration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/banking/account_validation/status\n\
  \  method: get\n  operationId: v3-get-verification-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/banking/verify_pay\n  method: post\n  operationId: verifypay-V3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /decentro/bulk/enach_mandate_presentation\n  method: post\n  operationId: bulk-presentation-api-json\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: //decentro/bulk/enach_mandate_presentation\n \
  \ method: post\n  operationId: bulk-execution-api-csv\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deposit_simulation/ecollect\n  method: post\n  operationId: simulate-e-collect-transaction-staging\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/kyc/forensics/document_classification\n  method: post\n  operationId: classifyDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/kyc/forensics/face_match\n  method: post\n  operationId: faceMatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/ledger/journal\n  method: post\n  operationId: createJournalEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/kyc/identities/aadhaar/otp/generate\n  method: post\n  operationId: generateAadhaarOtp\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/kyc/identities/aadhaar/otp/validate\n  method: post\n  operationId: validateAadhaarOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/kyc/digilocker/initialize\n  method: post\n  operationId: initializeDigilocker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/payments/upi/autopay/mandate/link\n\
  \  method: post\n  operationId: payments_api-upi-autopay-create-mandate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/payments/upi/autopay/mandate/notify\n  method: post\n  operationId: payments_api-upi-autopay-pre-debit-notification\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/payments/upi/autopay/mandate/status\n  method: get\n  operationId: payments_api-upi-autopay-get-mandate-status\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/payments/upi/autopay/mandate/presentation\n  method: post\n  operationId: payments_api-upi-autopay-mandate-presentation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/payments/upi/autopay/presentation/status\n  method: get\n  operationId: payments_api-get-mandate-execution-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/payments/upi/link\n  method: post\n  operationId: payments_api-collectionsv3-paymentlink\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/payments/transaction/action\n  method: post\n  operationId: release-capture-api\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/payments/upi/refund\n  method: post\n  operationId: payments_api-collectionsv3-refund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/payments/upi/qr\n  method: post\n  operationId: payments_api-collectionsv3-dynamicqr\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/payments/transaction/advance/status?{decentro_txn_id}\n  method: get\n  operationId: get-transaction-status-advance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/payments/upi/collect\n  method: post\n  operationId: payments_v3-collectrequest\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/payments/transaction/status?{decentro_txn_id}\n  method: get\n  operationId: get-transaction-status-basic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/payments/enach/bank_support\n  method: get\n  operationId: enach-v3-supported-banks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/payments/enach/mandate\n  method: post\n  operationId: enach-v3-mandate-registration\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/payments/enach/mandate/status\n  method: get\n  operationId: enach-v3-mandate-registration-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/payments/enach/mandate/execute\n  method: post\n  operationId: enach-v3-mandate-execution\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/payments/enach/mandate/execute/status\n  method: get\n  operationId: enach-v3-mandate-execution-status\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/payments/rpd/intent\n  method: post\n  operationId: penny-pull-intent-api-pa\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/payments/upi/autopay/mandate/manage\n  method: post\n  operationId: upi-autopay-mandate-management-api\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /v3/payments/enach/mandate/execute/cancel\n  method: post\n  operationId: enach-presentation-cancel-api\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/payments/enach/bulk/mandate/presentation/status?decentro_txn_id=XX&page=1\n  method: post\n  operationId: bulk-execution-status-check\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/payments/enach/mandate_frequencies\n  method:\
  \ get\n  operationId: enach-supported-frequencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/payments/enach/category_codes\n  method: get\n  operationId: enach-supported-category-codes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/payments/upi/autopay/notification/status\n  method: get\n  operationId: upi-autopay-get-mandate-pre-debit-notification-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/payments/enach/mandate/manage\n  method: post\n  operationId: enach-mandate-management-api\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/payments/netbanking/qr\n  method: post\n  operationId: generate-netbanking-qr\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/payments/netbanking/intent\n  method: post\n  operationId: generate-netbanking-intent-link\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v3/payments/netbanking/redirection\n  method: post\n  operationId: generate-netbanking-redirection\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/payments/netbanking/status?{decentro_txn_id}\n  method: get\n  operationId: get-netbanking-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/ledger/transactions\n  method: get\n  operationId: listLedgerTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/kyc/public_registry/validate\n  method:\
  \ post\n  operationId: validatePublicRegistry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/banking/account\n  method: post\n  operationId: createVirtualAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/banking/account/{accountNumber}\n  method: get\n  operationId: getVirtualAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/banking/account/balance\n  method: get\n  operationId: getVirtualAccountBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v2/banking/account/statement\n  method: get\n  operationId: getVirtualAccountStatement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/banking/account/whitelist\n  method: post\n  operationId: whitelistRemitter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/decentro/agentic-access/decentro-agentic-access.yml
summary_line: 62 operations · 38 acting
tags:
- Banking
- Banking as a Service
- Fintech
- India
- KYC
- Ledger
- Payments
- UPI
- Virtual Accounts
---
