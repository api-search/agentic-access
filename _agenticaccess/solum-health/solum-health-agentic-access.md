---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 11
api_specs:
- filename: solum-health-monitoring-api-openapi.yml
  format: yaml
  label: Solum Health Monitoring API
  slug: solum-health-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-monitoring-api-openapi.yml
- filename: solum-health-patient-external-ids-api-openapi.yml
  format: yaml
  label: Solum Health Patient External IDs API
  slug: solum-health-patient-external-ids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-patient-external-ids-api-openapi.yml
- filename: solum-health-patient-policies-api-openapi.yml
  format: yaml
  label: Solum Health Patient Policies API
  slug: solum-health-patient-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-patient-policies-api-openapi.yml
- filename: solum-health-patients-api-openapi.yml
  format: yaml
  label: Solum Health Patients API
  slug: solum-health-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-patients-api-openapi.yml
- filename: solum-health-specialties-api-openapi.yml
  format: yaml
  label: Solum Health Specialties API
  slug: solum-health-specialties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-specialties-api-openapi.yml
- filename: solum-health-verification-of-benefits-api-openapi.yml
  format: yaml
  label: Solum Health Verification of Benefits API
  slug: solum-health-verification-of-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-verification-of-benefits-api-openapi.yml
consequence_counts:
  read: 11
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Solum Health Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'Solum Health exposes 29 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 18 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Solum Health
provider_slug: solum-health
slug: solum-health-agentic-access
source_filename: solum-health-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/solum-health-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 11\n    acting: 18\n  by_consequence:\n    read: 11\n    write: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/patients\n  method: get\n  operationId: ListPatients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/patients\n  method: post\n  operationId: CreatePatient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/patients/upsert\n  method: post\n  operationId: UpsertPatient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/patients/match-suggestion\n  method: post\n  operationId: SuggestPatientMatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/patients/{id}\n  method: get\n  operationId: GetPatient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/patients/{id}\n  method: patch\n  operationId: UpdatePatient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/patients/{id}\n  method: delete\n  operationId: DeletePatient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/patients/{patient_id}/timeline\n  method: get\n  operationId: ListPatientTimeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/patients/{patient_id}/external-ids\n\
  \  method: get\n  operationId: ListPatientExternalIds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/patients/{patient_id}/external-ids/{external_id_type_id}\n  method: put\n  operationId: UpsertPatientExternalId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/patients/{patient_id}/external-ids/{external_id_type_id}\n  method: delete\n  operationId: DeletePatientExternalId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/patient-policies\n  method: get\n  operationId: ListPatientPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/patient-policies\n  method: post\n  operationId: CreatePatientPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/patient-policies/reorder\n  method: post\n  operationId: ReorderPatientPolicies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/patient-policies/{id}\n  method:\
  \ get\n  operationId: GetPatientPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/patient-policies/{id}\n  method: patch\n  operationId: UpdatePatientPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/patient-policies/{id}\n  method: delete\n  operationId: DeletePatientPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verification-of-benefits\n  method: get\n  operationId: ListVobs\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verification-of-benefits\n  method: post\n  operationId: CreateVob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verification-of-benefits/preview\n  method: post\n  operationId: PreviewVob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verification-of-benefits/{vob_id}\n  method: get\n  operationId: GetVob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verification-of-benefits/{vob_id}\n  method:\
  \ patch\n  operationId: UpdateVob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verification-of-benefits/{vob_id}/preview\n  method: post\n  operationId: PreviewVobUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verification-of-benefits/{vob_id}/cancel\n  method: post\n  operationId: CancelVob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verification-of-benefits/{vob_id}/upgrade\n  method: post\n  operationId: UpgradeVob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verification-of-benefits/{vob_id}/review\n  method: post\n  operationId: ReviewVob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verification-of-benefits/{vob_id}/follow-up-request\n  method: post\n  operationId: RequestVobFollowUp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/specialties\n  method: get\n  operationId: ListSpecialties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: GetHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/solum-health/agentic-access/solum-health-agentic-access.yml
summary_line: 29 operations · 18 acting
tags:
- Company
- Healthcare
- Insurance Verification
- Eligibility
- Prior Authorization
- Revenue Cycle Management
- Patients
- Artificial Intelligence
- Webhook
---
