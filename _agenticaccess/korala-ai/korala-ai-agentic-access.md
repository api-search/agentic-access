---
acting_count: 137
action_class_counts:
  acting: 137
  connected: 94
api_specs:
- filename: korala-ai-billing-api-openapi.yml
  format: yaml
  label: Korala AI Billing API
  slug: korala-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-billing-api-openapi.yml
- filename: korala-ai-catalog-api-openapi.yml
  format: yaml
  label: Korala AI Catalog API
  slug: korala-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-catalog-api-openapi.yml
- filename: korala-ai-collections-api-openapi.yml
  format: yaml
  label: Korala AI Collections API
  slug: korala-ai-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-collections-api-openapi.yml
- filename: korala-ai-documents-api-openapi.yml
  format: yaml
  label: Korala AI Documents API
  slug: korala-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-documents-api-openapi.yml
- filename: korala-ai-field-detection-api-openapi.yml
  format: yaml
  label: Korala AI Field Detection API
  slug: korala-ai-field-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-field-detection-api-openapi.yml
- filename: korala-ai-google-workspace-api-openapi.yml
  format: yaml
  label: Korala AI Google Workspace API
  slug: korala-ai-google-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-google-workspace-api-openapi.yml
- filename: korala-ai-public-workflows-api-openapi.yml
  format: yaml
  label: Korala AI Public Workflows API
  slug: korala-ai-public-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-public-workflows-api-openapi.yml
- filename: korala-ai-risk-api-openapi.yml
  format: yaml
  label: Korala AI Risk API
  slug: korala-ai-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-risk-api-openapi.yml
- filename: korala-ai-screening-api-openapi.yml
  format: yaml
  label: Korala AI Screening API
  slug: korala-ai-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-screening-api-openapi.yml
- filename: korala-ai-session-access-api-openapi.yml
  format: yaml
  label: Korala AI Session Access API
  slug: korala-ai-session-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-session-access-api-openapi.yml
- filename: korala-ai-session-configurations-api-openapi.yml
  format: yaml
  label: Korala AI Session Configurations API
  slug: korala-ai-session-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-session-configurations-api-openapi.yml
- filename: korala-ai-sessions-api-openapi.yml
  format: yaml
  label: Korala AI Sessions API
  slug: korala-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-sessions-api-openapi.yml
- filename: korala-ai-signatures-api-openapi.yml
  format: yaml
  label: Korala AI Signatures API
  slug: korala-ai-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-signatures-api-openapi.yml
- filename: korala-ai-signing-packets-api-openapi.yml
  format: yaml
  label: Korala AI Signing Packets API
  slug: korala-ai-signing-packets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-signing-packets-api-openapi.yml
- filename: korala-ai-template-field-detection-api-openapi.yml
  format: yaml
  label: Korala AI Template Field Detection API
  slug: korala-ai-template-field-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-template-field-detection-api-openapi.yml
- filename: korala-ai-template-preparation-api-openapi.yml
  format: yaml
  label: Korala AI Template Preparation API
  slug: korala-ai-template-preparation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-template-preparation-api-openapi.yml
- filename: korala-ai-template-preparation-browser-api-openapi.yml
  format: yaml
  label: Korala AI Template Preparation Browser API
  slug: korala-ai-template-preparation-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-template-preparation-browser-api-openapi.yml
- filename: korala-ai-templates-api-openapi.yml
  format: yaml
  label: Korala AI Templates API
  slug: korala-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-templates-api-openapi.yml
- filename: korala-ai-webhooks-api-openapi.yml
  format: yaml
  label: Korala AI Webhooks API
  slug: korala-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-webhooks-api-openapi.yml
- filename: korala-ai-workflows-api-openapi.yml
  format: yaml
  label: Korala AI Workflows API
  slug: korala-ai-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korala-ai/openapi/korala-ai-workflows-api-openapi.yml
consequence_counts:
  physical: 6
  read: 94
  safety-critical: 4
  write: 127
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Korala AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/risk/assessments/{id}/overrides
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/risk/investigation-ai-settings
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/risk/overrides/{id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/risk/sources/{id}/bindings
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/documents/{id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/documents/{id}/signers/{signerId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/risk/contexts/{contextId}/subjects/{subjectId}/evidence/batch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/signing-packets/{id}/remind
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/signing-packets/{id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/webhooks/{id}/test
operation_count: 231
overview: 'Korala AI exposes 231 API operations that an AI agent could call, of which 137 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 94 read, 127 write, 6 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Korala AI
provider_slug: korala-ai
slug: korala-ai-agentic-access
source_filename: korala-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-14'\nmethod: generated\nsource: openapi/korala-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 231\n  by_action_class:\n    connected: 94\n    acting: 137\n  by_consequence:\n    read: 94\n    write: 127\n    safety-critical: 4\n    physical: 6\n  human_in_the_loop_required: 4\noperations:\n- path: /api/v1/risk/policy-schema\n  method: get\n  operationId: RiskController_policySchema_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/policies/validate\n  method: post\n  operationId: RiskController_validatePolicy_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/policies/simulate\n  method: post\n  operationId: RiskController_simulatePolicy_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/verification-inputs\n  method: get\n  operationId: RiskController_verificationInputs_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/investigation-ai-settings\n  method: get\n  operationId: RiskController_investigationAiSettings_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/investigation-ai-settings\n\
  \  method: post\n  operationId: RiskController_setInvestigationAiSettings_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/risk/subjects/{id}/investigations\n  method: post\n  operationId: RiskController_investigate_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/investigations/{id}/state\n  method: get\n  operationId: RiskController_investigationState_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/investigations/{id}/reviews\n  method: post\n  operationId: RiskController_reviewInvestigation_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/action-queue\n  method: get\n  operationId: RiskController_actionQueue_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/{resource}\n  method: get\n  operationId: RiskController_list_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/{resource}/{id}\n  method: get\n  operationId: RiskController_get_v1\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/assessments/{id}/state\n  method: get\n  operationId: RiskController_state_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/subjects/{id}/journey\n  method: get\n  operationId: RiskController_journey_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/subjects/{id}/events/{eventId}/assessments\n  method: get\n  operationId: RiskController_eventAssessments_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/subjects/{id}/activities\n  method: post\n  operationId: RiskController_activity_v1\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/subjects\n  method: post\n  operationId: RiskController_subject_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/contexts\n  method: post\n  operationId: RiskController_createContext_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/risk/contexts/{id}/subjects\n  method: post\n  operationId: RiskController_addContextSubject_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/contexts/{id}/subjects\n  method: get\n  operationId: RiskController_contextSubjects_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/contexts/{id}/policies\n  method: get\n  operationId: RiskController_contextPolicies_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/contexts/{id}/policies\n  method: post\n  operationId: RiskController_configureContextPolicies_v1\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/policies\n  method: post\n  operationId: RiskController_policy_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/policies/{id}/publish\n  method: post\n  operationId: RiskController_publish_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/risk/sources\n  method: post\n  operationId: RiskController_createSource_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/sources/{id}/bindings\n  method: post\n  operationId: RiskController_updateSourceBindings_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/risk/subjects/{id}/evidence\n  method: post\n  operationId: RiskController_evidence_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/subjects/{id}/evidence/batch\n  method: post\n  operationId: RiskController_evidenceBatch_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/subjects/{id}/policy-selection\n  method: post\n  operationId: RiskController_selectPolicies_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/subjects/{id}/monitoring\n\
  \  method: get\n  operationId: RiskController_monitoring_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/subjects/{id}/monitoring\n  method: post\n  operationId: RiskController_configureMonitoring_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/subjects/{id}/verification-decisions\n  method: post\n  operationId: RiskController_recordVerificationDecision_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/risk/subjects/{id}/assessments\n  method: post\n  operationId: RiskController_assess_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/subjects/{id}/session-checks\n  method: post\n  operationId: RiskController_importCheck_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/assessments/{id}/overrides\n  method: post\n  operationId: RiskController_override_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/risk/overrides/{id}/revoke\n  method: post\n  operationId: RiskController_revoke_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/risk/actions/{id}/transitions\n  method: post\n  operationId: RiskController_transition_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/risk/contexts/{contextId}/subjects/{subjectId}/evidence\n  method: post\n  operationId: RiskContextEvaluationController_evidence_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/contexts/{contextId}/subjects/{subjectId}/evidence/{receiptId}\n  method: get\n  operationId: RiskContextEvaluationController_receipt_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/contexts/{contextId}/subjects/{subjectId}/evidence/batch\n  method: post\n  operationId: RiskContextEvaluationController_evidenceBatch_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/contexts/{contextId}/subjects/{subjectId}/evidence/batches/{batchId}\n  method: get\n  operationId: RiskContextEvaluationController_batchReceipt_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/contexts/{contextId}/subjects/{subjectId}/assessments\n  method: post\n  operationId: RiskContextEvaluationController_assess_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/contexts/{contextId}/subjects/{subjectId}/assessments/{assessmentId}/state\n\
  \  method: get\n  operationId: RiskContextEvaluationController_state_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/compositions\n  method: post\n  operationId: RiskCompositionController_create_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/compositions/{compositionVersionId}\n  method: get\n  operationId: RiskCompositionController_get_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/contexts/{contextId}/subjects/{subjectId}/compositions/{compositionVersionId}\n  method: get\n  operationId: RiskCompositionController_state_v1\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/subjects/{subjectId}/compositions/{compositionVersionId}\n  method: get\n  operationId: RiskCompositionController_subjectState_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/subjects/{subjectId}/compositions/{compositionVersionId}/monitoring\n  method: post\n  operationId: RiskCompositionController_configureSubjectMonitoring_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/subjects/{subjectId}/compositions/{compositionVersionId}/monitoring\n  method:\
  \ get\n  operationId: RiskCompositionController_subjectMonitoring_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/contexts/{contextId}/subjects/{subjectId}/compositions/{compositionVersionId}/monitoring\n  method: post\n  operationId: RiskCompositionController_configureContextMonitoring_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/contexts/{contextId}/subjects/{subjectId}/compositions/{compositionVersionId}/monitoring\n  method: get\n  operationId: RiskCompositionController_contextMonitoring_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/risk/contexts/{contextId}/subjects/{subjectId}/monitoring\n  method: post\n  operationId: RiskContextMonitoringController_configure_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk/contexts/{contextId}/subjects/{subjectId}/monitoring\n  method: get\n  operationId: RiskContextMonitoringController_list_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screening/runs\n  method: post\n  operationId: ScreeningController_createRun_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/screening/runs\n  method: get\n  operationId: ScreeningController_listRuns_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screening/runs/{id}\n  method: get\n  operationId: ScreeningController_getRun_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screening/matches/{id}/decision\n  method: post\n  operationId: ScreeningController_decide_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/screening/sources\n\
  \  method: get\n  operationId: ScreeningController_sources_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screening/adverse-media/runs\n  method: post\n  operationId: AdverseMediaController_createRun_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/screening/adverse-media/runs\n  method: get\n  operationId: AdverseMediaController_listRuns_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screening/adverse-media/runs/{id}\n  method: get\n  operationId: AdverseMediaController_getRun_v1\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screening/adverse-media/findings/{id}/decision\n  method: post\n  operationId: AdverseMediaController_decide_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/catalog/forms\n  method: get\n  operationId: CatalogController_listForms_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/forms/{versionId}/fields\n  method: get\n  operationId: CatalogController_getFormFields_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/catalog/forms/{versionId}/create-template\n  method: post\n  operationId: CatalogController_createTemplate_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/markdown/preview\n  method: post\n  operationId: TemplatesController_previewMarkdown_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/markdown\n  method: post\n  operationId: TemplatesController_createMarkdown_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}/markdown\n  method: patch\n  operationId: TemplatesController_updateMarkdown_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/upload-url\n  method: post\n  operationId: TemplatesController_createUploadUrl_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}/confirm\n  method: post\n  operationId: TemplatesController_confirmUpload_v1\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}/replace-file\n  method: post\n  operationId: TemplatesController_createReplaceFileUrl_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}/confirm-replace\n  method: post\n  operationId: TemplatesController_confirmReplaceFile_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/templates/{id}/duplicate\n  method: post\n  operationId: TemplatesController_duplicate_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates\n  method: get\n  operationId: TemplatesController_findAll_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{id}/versions/{versionId}\n  method: get\n  operationId: TemplatesController_approvedVersion_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{id}\n  method: get\n  operationId: TemplatesController_findOne_v1\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{id}\n  method: patch\n  operationId: TemplatesController_update_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}\n  method: delete\n  operationId: TemplatesController_delete_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}/docx-preparation\n  method: get\n  operationId: TemplatesController_getDocxPreparation_v1\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{id}/docx-preparation\n  method: post\n  operationId: TemplatesController_saveDocxPreparation_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}/merge-fields\n  method: get\n  operationId: TemplatesController_getMergeFields_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{id}/signer-roles\n  method: post\n  operationId: TemplatesController_addSignerRole_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}/signer-roles\n  method: get\n  operationId: TemplatesController_getSignerRoles_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{id}/signer-roles/{roleId}\n  method: patch\n  operationId: TemplatesController_updateSignerRole_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}/signer-roles/{roleId}\n  method: delete\n  operationId: TemplatesController_deleteSignerRole_v1\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}/fields\n  method: post\n  operationId: TemplatesController_addField_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}/fields\n  method: get\n  operationId: TemplatesController_getFields_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{id}/bookmarks\n  method: get\n  operationId: TemplatesController_getBookmarks_v1\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{id}/form-fields\n  method: get\n  operationId: TemplatesController_getFormFields_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{id}/form-fields/parties\n  method: get\n  operationId: TemplatesController_getFormFieldParties_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{id}/form-fields/parties/assign\n  method: post\n  operationId: TemplatesController_assignFormFieldParties_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}/form-fields/import\n  method: post\n  operationId: TemplatesController_importFormFields_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}/fields/{fieldId}\n  method: patch\n  operationId: TemplatesController_updateField_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}/fields/{fieldId}\n  method: delete\n  operationId: TemplatesController_deleteField_v1\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}/create-document\n  method: post\n  operationId: TemplatesController_createDocument_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}/generate\n  method: post\n  operationId: TemplatesController_generateDocument_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/collections\n  method: post\n  operationId: CollectionsController_create_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/collections\n  method: get\n  operationId: CollectionsController_list_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (74 KB total) ---\n# Full source: https://artifacts.apis.io/korala-ai/agentic-access/korala-ai-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/korala-ai/agentic-access/korala-ai-agentic-access.yml
summary_line: 231 operations · 137 acting · 4 human-in-the-loop
tags:
- Identity
- Fraud Prevention
- E-Signature
- Artificial Intelligence
---
