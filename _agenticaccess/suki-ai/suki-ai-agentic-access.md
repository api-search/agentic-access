---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 27
api_specs:
- filename: suki-ai-ambient-content-api-openapi.yml
  format: yaml
  label: Suki AI Ambient Content API
  slug: suki-ai-ambient-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-ambient-content-api-openapi.yml
- filename: suki-ai-ambient-sessions-api-openapi.yml
  format: yaml
  label: Suki AI Ambient Sessions API
  slug: suki-ai-ambient-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-ambient-sessions-api-openapi.yml
- filename: suki-ai-authentication-api-openapi.yml
  format: yaml
  label: Suki AI Authentication API
  slug: suki-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-authentication-api-openapi.yml
- filename: suki-ai-feedback-api-openapi.yml
  format: yaml
  label: Suki AI Feedback API
  slug: suki-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-feedback-api-openapi.yml
- filename: suki-ai-form-filling-content-api-openapi.yml
  format: yaml
  label: Suki AI Form Filling Content API
  slug: suki-ai-form-filling-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-form-filling-content-api-openapi.yml
- filename: suki-ai-form-filling-sessions-api-openapi.yml
  format: yaml
  label: Suki AI Form Filling Sessions API
  slug: suki-ai-form-filling-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-form-filling-sessions-api-openapi.yml
- filename: suki-ai-info-api-openapi.yml
  format: yaml
  label: Suki AI Info API
  slug: suki-ai-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-info-api-openapi.yml
- filename: suki-ai-notifications-api-openapi.yml
  format: yaml
  label: Suki AI Notifications API
  slug: suki-ai-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-notifications-api-openapi.yml
- filename: suki-ai-user-preferences-api-openapi.yml
  format: yaml
  label: Suki AI User Preferences API
  slug: suki-ai-user-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-user-preferences-api-openapi.yml
- filename: suki-ai-content-api-openapi.yml
  format: yaml
  label: Suki AI Content API
  slug: suki-ai-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-content-api-openapi.yml
- filename: suki-ai-preferences-api-openapi.yml
  format: yaml
  label: Suki AI Preferences API
  slug: suki-ai-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-preferences-api-openapi.yml
- filename: suki-ai-sessions-api-openapi.yml
  format: yaml
  label: Suki AI Sessions API
  slug: suki-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-sessions-api-openapi.yml
- filename: suki-ai-templates-api-openapi.yml
  format: yaml
  label: Suki AI Templates API
  slug: suki-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-templates-api-openapi.yml
consequence_counts:
  read: 27
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Suki AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 51
overview: 'Suki AI exposes 51 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read and 24 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Suki AI
provider_slug: suki-ai
slug: suki-ai-agentic-access
source_filename: suki-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/suki-ai-ambient-content-api-openapi.yml, openapi/suki-ai-ambient-sessions-api-openapi.yml,\n  openapi/suki-ai-authentication-api-openapi.yml, openapi/suki-ai-content-api-openapi.yml, openapi/suki-ai-feedback-api-openapi.yml,\n  openapi/suki-ai-form-filling-content-api-openapi.yml, openapi/suki-ai-form-filling-sessions-api-openapi.yml,\n  openapi/suki-ai-info-api-openapi.yml, openapi/suki-ai-notifications-api-openapi.yml, openapi/suki-ai-preferences-api-openapi.yml,\n  openapi/suki-ai-sessions-api-openapi.yml, openapi/suki-ai-templates-api-openapi.yml, openapi/suki-ai-user-preferences-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 51\n  by_action_class:\n    connected:\
  \ 27\n    acting: 24\n  by_consequence:\n    read: 27\n    write: 24\n  human_in_the_loop_required: 0\noperations:\n- path: /ambient/sessions/{id}/content\n  method: get\n  operationId: getAmbientSessionContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ambient/sessions/{id}/transcript\n  method: get\n  operationId: getAmbientSessionTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ambient/sessions/{id}/recording\n  method: get\n  operationId: getAmbientSessionRecording\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ambient/sessions/{id}/structured-data\n  method: get\n  operationId: getAmbientSessionStructuredData\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ambient/encounters/{id}/content\n  method: get\n  operationId: getEncounterContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ambient/encounters/{id}/structured-data\n  method: get\n  operationId: getEncounterStructuredData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ambient/sessions\n  method: post\n  operationId: createAmbientSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ambient/sessions/{id}/context\n\
  \  method: post\n  operationId: seedAmbientContext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ambient/sessions/{id}/context\n  method: patch\n  operationId: updateAmbientContext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ambient/sessions/{id}/end\n  method: post\n  operationId: endAmbientSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /ambient/sessions/{id}/status\n  method: get\n  operationId: getAmbientSessionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/register\n  method: post\n  operationId: registerProvider\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/login\n  method: post\n  operationId: loginProvider\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /auth/jwks\n  method: get\n  operationId: getJwks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ambient/sessions/{sessionId}/content\n  method: get\n  operationId: getAmbientSessionContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ambient/sessions/{sessionId}/transcript\n  method: get\n  operationId: getAmbientSessionTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ambient/sessions/{sessionId}/recording\n  method: get\n  operationId: getAmbientSessionRecording\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ambient/sessions/{sessionId}/structured-data\n\
  \  method: get\n  operationId: getAmbientSessionStructuredData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /encounters/{encounterId}/content\n  method: get\n  operationId: getEncounterContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /encounters/{encounterId}/structured-data\n  method: get\n  operationId: getEncounterStructuredData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /form-filling/sessions/{sessionId}/structured-data\n  method: get\n  operationId: getFormFillingStructuredData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback/ambient\n \
  \ method: post\n  operationId: submitAmbientFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /form-filling/sessions/{sessionId}/feedback\n  method: post\n  operationId: submitFormFillingFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feedback\n  method: post\n  operationId: submitFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /form-filling/sessions/{id}/structured-data\n  method: get\n  operationId: getFormFillingStructuredData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /form-filling/sessions\n  method: post\n  operationId: createFormFillingSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /form-filling/sessions/{id}/context\n  method: post\n  operationId: seedFormContext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /form-filling/sessions/{id}/context\n  method: patch\n  operationId: updateFormContext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /form-filling/sessions/{id}/end\n  method: post\n  operationId: endFormFillingSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /form-filling/sessions/{id}/status\n  method: get\n  operationId: getFormFillingSessionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /info/specialties\n  method: get\n  operationId: listSpecialties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /info/diagnoses\n  method: get\n  operationId: listDiagnoses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /info/encounter-types\n  method: get\n  operationId: listEncounterTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /info/visit-types\n  method: get\n  operationId: listVisitTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /info/provider-roles\n  method: get\n  operationId: listProviderRoles\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/notifications\n  method: post\n  operationId: receiveNotifications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user-preferences\n  method: get\n  operationId: getUserPreferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user-preferences\n  method: patch\n  operationId: updateUserPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ambient/sessions\n  method: post\n  operationId: createAmbientSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ambient/sessions/{sessionId}/context\n  method: post\n  operationId: seedAmbientSessionContext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ambient/sessions/{sessionId}/context\n  method: patch\n  operationId: updateAmbientSessionContext\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ambient/sessions/{sessionId}/end\n  method: post\n  operationId: endAmbientSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ambient/sessions/{sessionId}/status\n  method: get\n  operationId: getAmbientSessionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /form-filling/sessions\n  method: post\n  operationId: createFormFillingSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /form-filling/sessions/{sessionId}/context\n  method: post\n  operationId: seedFormFillingContext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /form-filling/sessions/{sessionId}/context\n  method: patch\n  operationId: updateFormFillingContext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /form-filling/sessions/{sessionId}/end\n\
  \  method: post\n  operationId: endFormFillingSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /form-filling/sessions/{sessionId}/status\n  method: get\n  operationId: getFormFillingStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /form-filling/templates\n  method: get\n  operationId: listFormTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user-preferences\n  method: get\n  operationId: getUserPreferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /user-preferences\n  method: patch\n  operationId: updateUserPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/suki-ai/agentic-access/suki-ai-agentic-access.yml
summary_line: 51 operations · 24 acting
tags:
- Healthcare
- Ambient AI
- Clinical Documentation
- Voice AI
- Speech Recognition
- EHR Integration
- SDK
- Dictation
- Real-Time
---
