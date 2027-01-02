---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 14
api_specs:
- filename: healthtensor-customers-api-openapi.yml
  format: yaml
  label: Regard Customers API
  slug: healthtensor-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-customers-api-openapi.yml
- filename: healthtensor-dragon-copilot-api-openapi.yml
  format: yaml
  label: Regard Dragon Copilot API
  slug: healthtensor-dragon-copilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-dragon-copilot-api-openapi.yml
- filename: healthtensor-emr-auth-api-openapi.yml
  format: yaml
  label: Regard Emr Auth API
  slug: healthtensor-emr-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-emr-auth-api-openapi.yml
- filename: healthtensor-hcc-mapping-api-openapi.yml
  format: yaml
  label: Regard Hcc Mapping API
  slug: healthtensor-hcc-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-hcc-mapping-api-openapi.yml
- filename: healthtensor-internal-api-openapi.yml
  format: yaml
  label: Regard Internal API
  slug: healthtensor-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-internal-api-openapi.yml
- filename: healthtensor-internal-review-api-openapi.yml
  format: yaml
  label: Regard Internal Review API
  slug: healthtensor-internal-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-internal-review-api-openapi.yml
- filename: healthtensor-outpatient-api-openapi.yml
  format: yaml
  label: Regard Outpatient API
  slug: healthtensor-outpatient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-outpatient-api-openapi.yml
- filename: healthtensor-patient-hccs-api-openapi.yml
  format: yaml
  label: Regard Patient Hccs API
  slug: healthtensor-patient-hccs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-patient-hccs-api-openapi.yml
- filename: healthtensor-patients-api-openapi.yml
  format: yaml
  label: Regard Patients API
  slug: healthtensor-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-patients-api-openapi.yml
- filename: healthtensor-health-check-api-openapi.yml
  format: yaml
  label: Regard Health Check API
  slug: healthtensor-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-health-check-api-openapi.yml
consequence_counts:
  read: 14
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Regard Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'Regard exposes 20 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Regard
provider_slug: healthtensor
slug: healthtensor-agentic-access
source_filename: healthtensor-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: generated\nsource: openapi/healthtensor-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 14\n    acting: 6\n  by_consequence:\n    read: 14\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /healthcheck\n  method: get\n  operationId: healthcheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dragon-copilot/v1/process\n  method: post\n  operationId: process\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dragon-copilot/internal/card-preview\n  method: post\n  operationId: preview_card\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - outpatient:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dragon-copilot/internal/review-config\n  method: get\n  operationId: get_review_config\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - outpatient:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/auth-check\n  method: get\n  operationId: internal_auth_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outpatient/patient-hccs\n  method: get\n  operationId: get_patient_hccs\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - outpatient:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/hcc-mappings\n  method: get\n  operationId: get_internal_hcc_mappings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outpatient/analyze-patient\n  method: post\n  operationId: analyze_patient_endpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - outpatient:read\n    - outpatient:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outpatient/analysis-runs/{run_id}\n  method: get\n  operationId: get_analysis_run\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n  \
  \  - outpatient:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outpatient/last-analysis\n  method: get\n  operationId: get_last_analysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - outpatient:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outpatient/note-findings\n  method: get\n  operationId: get_note_findings_endpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - outpatient:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outpatient/patient-findings\n  method: get\n  operationId: get_patient_findings_endpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - outpatient:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outpatient/retro-analyze/export\n  method: post\n  operationId: export_retro_analyze_findings_endpoint\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - outpatient:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outpatient/retro-analyze/export-multi\n  method: post\n  operationId: export_multi_customer_retro_analyze_findings_endpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - outpatient:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outpatient/icd10-to-hcc\n  method: post\n  operationId: map_icd10_to_hcc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - outpatient:read\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /patients/search\n  method: post\n  operationId: search_patients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - outpatient:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /encounters\n  method: get\n  operationId: get_encounters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - outpatient:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notes\n  method: get\n  operationId: get_notes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - outpatient:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers\n  method: get\n  operationId: get_customers\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - arc:read\n    - outpatient:read\n    - scout:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/emr/session\n  method: post\n  operationId: redeem_emr_session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/healthtensor/agentic-access/healthtensor-agentic-access.yml
summary_line: 20 operations · 6 acting
tags:
- Company
- Artificial Intelligence
- Healthcare
- Clinical Documentation
- Revenue Cycle
---
