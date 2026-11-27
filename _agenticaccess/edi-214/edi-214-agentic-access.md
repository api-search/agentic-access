---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 10
api_specs:
- filename: edi-214-claim-acknowledgments-api-openapi.yml
  format: yaml
  label: Edi 214 Claim acknowledgments API
  slug: edi-214-claim-acknowledgments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edi-214/openapi/edi-214-claim-acknowledgments-api-openapi.yml
- filename: edi-214-claim-submission-api-openapi.yml
  format: yaml
  label: Edi 214 Claim submission API
  slug: edi-214-claim-submission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edi-214/openapi/edi-214-claim-submission-api-openapi.yml
- filename: edi-214-coordination-of-benefits-api-openapi.yml
  format: yaml
  label: Edi 214 Coordination of benefits API
  slug: edi-214-coordination-of-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edi-214/openapi/edi-214-coordination-of-benefits-api-openapi.yml
- filename: edi-214-insurance-discovery-api-openapi.yml
  format: yaml
  label: Edi 214 Insurance discovery API
  slug: edi-214-insurance-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edi-214/openapi/edi-214-insurance-discovery-api-openapi.yml
- filename: edi-214-payers-api-openapi.yml
  format: yaml
  label: Edi 214 Payers API
  slug: edi-214-payers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edi-214/openapi/edi-214-payers-api-openapi.yml
- filename: edi-214-real-time-claim-status-api-openapi.yml
  format: yaml
  label: Edi 214 Real-time claim status API
  slug: edi-214-real-time-claim-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edi-214/openapi/edi-214-real-time-claim-status-api-openapi.yml
- filename: edi-214-real-time-eligibility-check-api-openapi.yml
  format: yaml
  label: Edi 214 Real-time eligibility check API
  slug: edi-214-real-time-eligibility-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edi-214/openapi/edi-214-real-time-eligibility-check-api-openapi.yml
- filename: edi-214-remittances-api-openapi.yml
  format: yaml
  label: Edi 214 Remittances API
  slug: edi-214-remittances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edi-214/openapi/edi-214-remittances-api-openapi.yml
consequence_counts:
  read: 10
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Edi 214 Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Edi 214 exposes 23 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Edi 214
provider_slug: edi-214
slug: edi-214-agentic-access
source_filename: edi-214-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/edi-214-claim-acknowledgments-api-openapi.yml, openapi/edi-214-claim-submission-api-openapi.yml,\n  openapi/edi-214-coordination-of-benefits-api-openapi.yml, openapi/edi-214-insurance-discovery-api-openapi.yml,\n  openapi/edi-214-payers-api-openapi.yml, openapi/edi-214-real-time-claim-status-api-openapi.yml,\n  openapi/edi-214-real-time-eligibility-check-api-openapi.yml, openapi/edi-214-remittances-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 10\n    acting: 13\n  by_consequence:\n    read: 10\n    write: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /change/medicalnetwork/reports/v2/{transactionId}/277\n  method:\
  \ get\n  operationId: ConvertReport277\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /change/medicalnetwork/institutionalclaims/v1/raw-x12-submission\n  method: post\n  operationId: InstitutionalClaimsRawX12Submission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /change/medicalnetwork/institutionalclaims/v1/submission\n  method: post\n  operationId: InstitutionalClaimsSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /change/medicalnetwork/professionalclaims/v3/raw-x12-submission\n  method: post\n  operationId: ClaimsRawX12Submission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /change/medicalnetwork/professionalclaims/v3/submission\n  method: post\n  operationId: ClaimsSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dental-claims/raw-x12-submission\n  method: post\n  operationId: DentalClaimsRawX12Submission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dental-claims/submission\n  method: post\n  operationId: DentalClaimsSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /export/pdf\n  method: get\n  operationId: ExportPDF\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /export/{transactionId}/1500/pdf\n  method: get\n  operationId: GetPDF1500\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coordination-of-benefits\n\
  \  method: post\n  operationId: CoordinationOfBenefits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /insurance-discovery/check/v1\n  method: post\n  operationId: InsuranceDiscoveryCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /insurance-discovery/check/v1/{discoveryId}\n  method: get\n  operationId: GetInsuranceDiscoveryCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payer/{stediId}\n  method: get\n\
  \  operationId: GetPayerRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payers\n  method: get\n  operationId: ListPayerRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payers/csv\n  method: get\n  operationId: ListPayerRecordsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payers/search\n  method: get\n  operationId: SearchPayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /change/medicalnetwork/claimstatus/v2\n  method: post\n  operationId: ClaimStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /change/medicalnetwork/claimstatus/v2/raw-x12\n  method: post\n  operationId: ClaimStatusRawX12\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /change/medicalnetwork/eligibility/v3\n  method: post\n  operationId: EligibilityCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /change/medicalnetwork/eligibility/v3/raw-x12\n  method:\
  \ post\n  operationId: EligibilityRawX12Check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /eligibility-check\n  method: post\n  operationId: CreateEligibilityCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /change/medicalnetwork/reports/v2/{transactionId}/835\n  method: get\n  operationId: ConvertReport835\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /electronic-remittance-advice/{transactionId}/pdf\n\
  \  method: get\n  operationId: GetElectronicRemittanceAdvicePdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/edi-214/agentic-access/edi-214-agentic-access.yml
summary_line: 23 operations · 13 acting
tags:
- EDI
- Logistics
- Transaction
---
