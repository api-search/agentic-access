---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 18
api_specs:
- filename: cookiy-ai-quant-surveys-api-openapi.yml
  format: yaml
  label: Cookiy AI Quant Surveys API
  slug: cookiy-ai-quant-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-quant-surveys-api-openapi.yml
- filename: cookiy-ai-studies-api-openapi.yml
  format: yaml
  label: Cookiy AI Studies API
  slug: cookiy-ai-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-studies-api-openapi.yml
- filename: cookiy-ai-studies-checkout-api-openapi.yml
  format: yaml
  label: Cookiy AI Studies / Checkout API
  slug: cookiy-ai-studies-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-studies-checkout-api-openapi.yml
- filename: cookiy-ai-studies-discussion-guide-api-openapi.yml
  format: yaml
  label: Cookiy AI Studies / Discussion Guide API
  slug: cookiy-ai-studies-discussion-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-studies-discussion-guide-api-openapi.yml
- filename: cookiy-ai-studies-interviews-api-openapi.yml
  format: yaml
  label: Cookiy AI Studies / Interviews API
  slug: cookiy-ai-studies-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-studies-interviews-api-openapi.yml
- filename: cookiy-ai-studies-recruit-api-openapi.yml
  format: yaml
  label: Cookiy AI Studies / Recruit API
  slug: cookiy-ai-studies-recruit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-studies-recruit-api-openapi.yml
- filename: cookiy-ai-studies-report-api-openapi.yml
  format: yaml
  label: Cookiy AI Studies / Report API
  slug: cookiy-ai-studies-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-studies-report-api-openapi.yml
- filename: cookiy-ai-studies-synthetic-interview-api-openapi.yml
  format: yaml
  label: Cookiy AI Studies / Synthetic Interview API
  slug: cookiy-ai-studies-synthetic-interview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-studies-synthetic-interview-api-openapi.yml
- filename: cookiy-ai-user-api-openapi.yml
  format: yaml
  label: Cookiy AI User API
  slug: cookiy-ai-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-user-api-openapi.yml
consequence_counts:
  physical: 2
  read: 18
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Cookiy AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/studies/{id}/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/studies/{id}/fake-interview/preview
operation_count: 29
overview: 'Cookiy AI exposes 29 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 9 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cookiy AI
provider_slug: cookiy-ai
slug: cookiy-ai-agentic-access
source_filename: cookiy-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/cookiy-ai-quant-surveys-api-openapi.yml, openapi/cookiy-ai-studies-api-openapi.yml,\n  openapi/cookiy-ai-studies-checkout-api-openapi.yml, openapi/cookiy-ai-studies-discussion-guide-api-openapi.yml,\n  openapi/cookiy-ai-studies-interviews-api-openapi.yml, openapi/cookiy-ai-studies-recruit-api-openapi.yml,\n  openapi/cookiy-ai-studies-report-api-openapi.yml, openapi/cookiy-ai-studies-synthetic-interview-api-openapi.yml,\n  openapi/cookiy-ai-user-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 18\n    acting: 11\n  by_consequence:\n    read: 18\n    write: 9\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/quant/surveys\n\
  \  method: get\n  operationId: quantSurveyList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quant/surveys\n  method: post\n  operationId: quantSurveyCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quant/surveys/{sid}\n  method: get\n  operationId: quantSurveyGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quant/surveys/{sid}\n  method: patch\n  operationId: quantSurveyPatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quant/surveys/{sid}/status\n  method: get\n  operationId: quantSurveyStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quant/surveys/{sid}/report\n  method: get\n  operationId: quantSurveyReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quant/surveys/{sid}/raw-responses\n  method: get\n  operationId: quantSurveyRawResponses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quant/admin-link\n  method: get\n  operationId: quantAdminLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quant/recruit/preview\n  method: post\n  operationId: quantRecruitPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quant/recruit/confirm\n  method: post\n  operationId: quantRecruitConfirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/studies\n  method: post\n  operationId: studyCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/studies\n  method: get\n  operationId: studyList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/studies/{id}/activity\n  method: get\n  operationId: studyActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/studies/{id}/interview-link/translate\n  method: post\n  operationId: interviewLinkTranslate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/studies/{id}/interview-link\n  method: get\n  operationId: interviewLinkGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/studies/{id}/checkout\n  method: post\n  operationId: studyCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/studies/{id}/discussion-guide\n  method: get\n  operationId: guideGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/studies/{id}/discussion-guide\n  method: patch\n  operationId: guidePatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/studies/{id}/interviews\n  method: get\n  operationId: interviewList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/studies/{id}/interviews/playback\n  method: get\n  operationId: interviewPlayback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/studies/{id}/interviews/{interviewId}/transcript\n  method: get\n  operationId: interviewTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/studies/{id}/recruit/preview\n  method: post\n  operationId: recruitPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/studies/{id}/recruit/confirm\n  method: post\n  operationId: recruitConfirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/studies/{id}/report/generate\n  method: post\n  operationId: reportGenerate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/studies/{id}/report/content\n  method: get\n  operationId: reportContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/studies/{id}/report/share-link\n\
  \  method: post\n  operationId: reportShareLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/studies/{id}/fake-interview/preview\n  method: post\n  operationId: fakeInterviewPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/studies/{id}/fake-interview\n  method: post\n  operationId: fakeInterviewGenerate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/user/info\n  method: get\n  operationId: userInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/cookiy-ai/agentic-access/cookiy-ai-agentic-access.yml
summary_line: 29 operations · 11 acting
tags:
- Company
- User Research
- AI Interviews
- Surveys
- Market Research
- Participant Recruitment
- Qualitative Research
- Agent Skills
- AI Agents
---
