---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 10
api_specs:
- filename: office-ally-claim-status-api-openapi.yml
  format: yaml
  label: Office Ally Claim Status API
  slug: office-ally-claim-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-claim-status-api-openapi.yml
- filename: office-ally-dental-claims-api-openapi.yml
  format: yaml
  label: Office Ally Dental Claims API
  slug: office-ally-dental-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-dental-claims-api-openapi.yml
- filename: office-ally-eligibility-benefits-api-openapi.yml
  format: yaml
  label: Office Ally Eligibility & Benefits API
  slug: office-ally-eligibility-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-eligibility-benefits-api-openapi.yml
- filename: office-ally-institutional-claims-api-openapi.yml
  format: yaml
  label: Office Ally Institutional Claims API
  slug: office-ally-institutional-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-institutional-claims-api-openapi.yml
- filename: office-ally-professional-claims-api-openapi.yml
  format: yaml
  label: Office Ally Professional Claims API
  slug: office-ally-professional-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-professional-claims-api-openapi.yml
- filename: office-ally-realtime-api-openapi.yml
  format: yaml
  label: Office Ally Real Time API
  slug: office-ally-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-realtime-api-openapi.yml
consequence_counts:
  read: 10
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Office Ally Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'Office Ally exposes 22 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Office Ally
provider_slug: office-ally
slug: office-ally-agentic-access
source_filename: office-ally-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/office-ally-edi-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    acting: 12\n    connected: 10\n  by_consequence:\n    write: 12\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/professional-claims\n  method: post\n  operationId: ClaimV2_SubmitProfessionalClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/professional-claims/search\n  method: post\n  operationId: ClaimV2_SearchProfessionalClaims\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/professional-claims/{claimId}/eras\n  method: get\n  operationId: ClaimV2_GetProfessionalClaimEras\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/institutional-claims\n  method: post\n  operationId: ClaimV2_SubmitInstitutionalClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/institutional-claims/search\n  method: post\n  operationId: ClaimV2_SearchInstitutionalClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /v2/institutional-claims/{claimId}/eras\n  method: get\n  operationId: ClaimV2_GetInstitutionalClaimEras\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/dental-claims\n  method: post\n  operationId: ClaimV2_SubmitDentalClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/dental-claims/search\n  method: post\n  operationId: ClaimV2_SearchDentalClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/dental-claims/{claimId}/eras\n  method: get\n  operationId: ClaimV2_GetDentalClaimEras\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/eligibility\n  method: post\n  operationId: RealTimeV2_RealTimeEligibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/eligibility/x12\n  method: post\n  operationId: RealTimeV2_X12RealTimeEligibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/eligibility/soap\n  method: post\n  operationId: RealTimeV2_EligibilitySoap\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/eligibility/mime\n  method: post\n  operationId: RealTimeV2_EligibilityMime\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/eligibility/search\n  method: post\n  operationId: RealTimeV2_SearchEligibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/eligibility/{transactionId}\n  method: get\n  operationId: RealTimeV2_GetEligibility\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/eligibility/payer/search-options\n  method: post\n  operationId: RealTimeV2_PayerSearchOptionLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/claim-status\n  method: post\n  operationId: RealTimeV2_ClaimStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/claim-status/x12\n  method: post\n  operationId: RealTimeV2_ClaimStatusX12\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/claim-status/soap\n  method: post\n  operationId: RealTimeV2_ClaimStatusSoap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/claim-status/mime\n  method: post\n  operationId: RealTimeV2_ClaimStatusMime\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/claim-status/search\n  method: post\n  operationId: RealTimeV2_SearchClaimStatus\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/claim-status/{transactionId}\n  method: get\n  operationId: RealTimeV2_GetClaimStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/office-ally/agentic-access/office-ally-agentic-access.yml
summary_line: 22 operations · 12 acting
tags:
- Company
- Healthcare
- EDI
- Clearinghouse
- Revenue Cycle Management
- Insurance Eligibility
- Medical Claims
- X12
- HIPAA
---
