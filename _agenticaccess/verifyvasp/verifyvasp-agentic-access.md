---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 8
api_specs:
- filename: verifyvasp-enclave-api-api-openapi.yml
  format: yaml
  label: VerifyVASP Enclave API
  slug: verifyvasp-enclave-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyvasp/openapi/verifyvasp-enclave-api-api-openapi.yml
- filename: verifyvasp-vasp-api-api-openapi.yml
  format: yaml
  label: VerifyVASP VASP API
  slug: verifyvasp-vasp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyvasp/openapi/verifyvasp-vasp-api-api-openapi.yml
- filename: verifyvasp-vn-enclave-api-api-openapi.yml
  format: yaml
  label: VerifyVASP VN Enclave API
  slug: verifyvasp-vn-enclave-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyvasp/openapi/verifyvasp-vn-enclave-api-api-openapi.yml
- filename: verifyvasp-vn-vasp-api-api-openapi.yml
  format: yaml
  label: VerifyVASP VN VASP API
  slug: verifyvasp-vn-vasp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyvasp/openapi/verifyvasp-vn-vasp-api-api-openapi.yml
consequence_counts:
  read: 8
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: VerifyVASP Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'VerifyVASP exposes 27 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 19 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VerifyVASP
provider_slug: verifyvasp
slug: verifyvasp-agentic-access
source_filename: verifyvasp-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/verifyvasp-tr-integration-steps-api-openapi.yml, openapi/verifyvasp-vn-integration-steps-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    acting: 19\n    connected: 8\n  by_consequence:\n    write: 19\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /VASP_DEFINED_PATH_CALLBACK\n  method: post\n  operationId: travelrule-callback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /VASP_DEFINED_PATH_DECRYPT_DB_ENCKEY\n\
  \  method: post\n  operationId: travelrule-get-Decrypted-EncKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /VASP_DEFINED_PATH_TRANSACTION_CHECK\n  method: post\n  operationId: travelrule-check-Transaction-Status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /VASP_DEFINED_PATH_VERIFY_USER\n  method: post\n  operationId: travelrule-User-Verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /VASP_DEFINED_PATH_VERIFY_USER_ACCOUNT\n  method: post\n  operationId: travelrule-User-Account-Verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/risk-assessment/chainalysis-kyt\n  method: post\n  operationId: travelrule-Chainalysis-KYT\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/risk-assessment/chainalysis-sanction\n  method: post\n  operationId: travelrule-Chainalysis-Sanction\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/risk-assessment/refinitiv-wco\n  method: post\n  operationId: travelrule-Refinitiv-WCO\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vasps\n  method: get\n  operationId: travelrule-list-Vasp-ids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vasps/self\n  method: get\n  operationId: travelrule-get-Vasp-Id\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications\n  method: post\n  operationId: travelrule-encalve-request-User-Verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications\n  method: get\n  operationId: travelrule-enclave-list-Verification-Result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications/account\n  method: post\n  operationId: travelrule-Enclave-User-Account-Verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/error\n  method: post\n  operationId: travelrule-enclave-report-Error\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/tx\n  method: post\n  operationId: travelrule-enclave-report-Transaction-Result\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/tx/inquiry\n  method: post\n  operationId: travelrule-enclave-check-Transaction-Status\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/{uuid}\n  method: get\n  operationId: travelrule-enclave-get-Verification-Result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /VASP_DEFINED_PATH_CALLBACK\n  method: post\n  operationId: verifyName-Callback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /VASP_DEFINED_PATH_DECRYPT_DB_ENCKEY\n  method: post\n  operationId: verifyName-get-Decrypted-EncKey\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /VASP_DEFINED_PATH_VERIFY_NAME\n  method: post\n  operationId: verifyName-Request-Verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vasps/self\n  method: get\n  operationId: verifyname-get-Vasp-Id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/owner-verifications\n  method: post\n  operationId: verifyname-owner-verification\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/owner-verifications\n  method: get\n  operationId: verifyname-list-owner-verification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/owner-verifications/{request_id}\n  method: get\n  operationId: verifyname-get-owner-verification-result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/owner-verifications/{request_id}/result\n  method: post\n  operationId: verifyname-owner-verification-result-report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/owner-verifications/{request_id}/tx\n  method: post\n  operationId: verifyname-transaction-report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/vasps\n  method: get\n  operationId: verifyName-List-VASP\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/verifyvasp/agentic-access/verifyvasp-agentic-access.yml
summary_line: 27 operations · 19 acting
tags:
- Company
- Travel Rule
- Compliance
- RegTech
- Virtual Assets
- Cryptocurrency
- KYC
- AML
- Identity Verification
---
