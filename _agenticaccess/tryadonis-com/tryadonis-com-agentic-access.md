---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 16
api_specs:
- filename: tryadonis-com-billing-api-openapi.yml
  format: yaml
  label: Adonis Billing API
  slug: adonis-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryadonis-com/openapi/tryadonis-com-billing-api-openapi.yml
- filename: tryadonis-com-eligibility-api-openapi.yml
  format: yaml
  label: Adonis Eligibility API
  slug: adonis-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryadonis-com/openapi/tryadonis-com-eligibility-api-openapi.yml
- filename: tryadonis-com-payers-api-openapi.yml
  format: yaml
  label: Adonis Payers API
  slug: tryadonis-com-payers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryadonis-com/openapi/tryadonis-com-payers-api-openapi.yml
consequence_counts:
  read: 16
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Adonis Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 36
overview: 'Adonis exposes 36 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 20 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Adonis
provider_slug: tryadonis-com
slug: tryadonis-com-agentic-access
source_filename: tryadonis-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/tryadonis-com-billing-api-openapi.yml, openapi/tryadonis-com-eligibility-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    acting: 20\n    connected: 16\n  by_consequence:\n    write: 20\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/billing/claim\n  method: post\n  operationId: post-v1-billing-claim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/claim/{claim_id}\n  method:\
  \ get\n  operationId: get-v1-billing-claim-claim_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/claim/submit\n  method: post\n  operationId: post-v1-billing-claim-submit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/claims\n  method: get\n  operationId: get-v1-billing-claims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/patient\n  method: post\n  operationId: post-user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/patient/{patient_id}\n  method: get\n  operationId: get-v1-billing-patient-patient_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/patient/{patient_id}\n  method: patch\n  operationId: patch-v1-billing-patient-patient_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/patient/{patient_id}\n  method: delete\n  operationId: delete-v1-billing-patient-patient_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/patients\n  method: get\n  operationId: get-v1-billing-patients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/facility\n  method: post\n  operationId: post-v1-billing-service_facility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/facility/{facility_id}\n  method: get\n  operationId: put-v1-billing-service_facility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/billing/facility/{facility_id}\n  method: patch\n  operationId: patch-v1-billing-facility-facility_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/facilities\n  method: get\n  operationId: get-v1-billing-facilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/provider/batch_create\n  method: post\n  operationId: post-v1-provider-batch_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/billing/providers\n  method: get\n  operationId: get-v1-providers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/provider/{provider_id}\n  method: get\n  operationId: get-v1-provider-provider_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/provider/{provider_id}\n  method: patch\n  operationId: patch-v1-provider-provider_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/provider/{provider_id}\n  method: delete\n  operationId: delete-v1-provider-provider_id\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/provider/{provider_id}/license/batch_create\n  method: post\n  operationId: post-v1-provider-provider_id-license-batch_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/provider/{provider_id}/identifier/batch_create\n  method: post\n  operationId: post-v1-provider-provider_id-identifier-batch_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/contract/batch_create\n  method: post\n  operationId: post-v1-contract-batch_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/contract/{contract_id}\n  method: patch\n  operationId: patch-v1-contract-contract_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/contract/{contract_id}\n  method: get\n  operationId: get-v1-contract-contract_id\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/contract/{contract_id}\n  method: delete\n  operationId: delete-v1-contract-contract_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/contracts\n  method: get\n  operationId: get-v1-contracts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/contract/provider_assignment/batch_create\n  method: post\n  operationId: post-v1-contract-provider_assignment-batch_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/contract/provider_assignment/{assignment_id}\n  method: get\n  operationId: get-v1-contract-provider_assignment-assignment_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/contract/provider_assignment/{assignment_id}\n  method: patch\n  operationId: patch-v1-contract-provider_assignment-assignment_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/contract/provider_assignments\n  method: get\n  operationId: get-v1-contract-provider_assignments\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/contract/provider_assignments\n  method: delete\n  operationId: delete-v1-contract-provider_assignments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/patients/batch_create\n  method: post\n  operationId: post-v1-billing-patients-batch_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/remittances/{remittance_id}\n  method: get\n\
  \  operationId: get-v1-billing-remittances-remittance_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/remittances\n  method: get\n  operationId: get-v1-billing-remittances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/remittance_claims\n  method: get\n  operationId: get-v1-billing-remittance_claims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eligibility\n  method: post\n  operationId: post-eligibility_verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /v1/payers\n  method: get\n  operationId: get-payers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tryadonis-com/agentic-access/tryadonis-com-agentic-access.yml
summary_line: 36 operations · 20 acting
tags:
- Company
- Healthcare
- Revenue Cycle Management
- Medical Billing
- Insurance Eligibility
- Claims
- Remittances
- Webhook
- Artificial Intelligence
---
