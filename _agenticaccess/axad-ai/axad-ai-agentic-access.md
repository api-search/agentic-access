---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 16
api_specs:
- filename: axad-ai-account-and-billing-api-openapi.yml
  format: yaml
  label: Axad Account and billing API
  slug: axad-ai-account-and-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-account-and-billing-api-openapi.yml
- filename: axad-ai-cards-api-openapi.yml
  format: yaml
  label: Axad Cards API
  slug: axad-ai-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-cards-api-openapi.yml
- filename: axad-ai-lessons-and-materials-api-openapi.yml
  format: yaml
  label: Axad Lessons and materials API
  slug: axad-ai-lessons-and-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-lessons-and-materials-api-openapi.yml
- filename: axad-ai-library-api-openapi.yml
  format: yaml
  label: Axad Library API
  slug: axad-ai-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-library-api-openapi.yml
- filename: axad-ai-oauth-api-openapi.yml
  format: yaml
  label: Axad OAuth API
  slug: axad-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-oauth-api-openapi.yml
- filename: axad-ai-practice-api-openapi.yml
  format: yaml
  label: Axad Practice API
  slug: axad-ai-practice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-practice-api-openapi.yml
- filename: axad-ai-profile-api-openapi.yml
  format: yaml
  label: Axad Profile API
  slug: axad-ai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-profile-api-openapi.yml
- filename: axad-ai-runbooks-api-openapi.yml
  format: yaml
  label: Axad Runbooks API
  slug: axad-ai-runbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-runbooks-api-openapi.yml
- filename: axad-ai-speech-and-pictures-api-openapi.yml
  format: yaml
  label: Axad Speech and pictures API
  slug: axad-ai-speech-and-pictures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-speech-and-pictures-api-openapi.yml
consequence_counts:
  physical: 2
  read: 16
  safety-critical: 2
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Axad Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /materials/{id}/answers
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /oauth/token
operation_count: 48
overview: 'Axad exposes 48 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 28 write, 2 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Axad
provider_slug: axad-ai
slug: axad-ai-agentic-access
source_filename: axad-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/axad-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 48\n  by_action_class:\n    connected: 16\n    acting: 32\n  by_consequence:\n    read: 16\n    write: 28\n    safety-critical: 2\n    physical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /profile\n  method: get\n  operationId: getProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - axad\n- path: /profile\n  method: put\n  operationId: putProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /settings\n  method: get\n  operationId: getSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - axad\n- path: /settings\n  method: put\n  operationId: putSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /materials\n  method: get\n  operationId: listMaterials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - axad\n- path:\
  \ /materials\n  method: post\n  operationId: createMaterial\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /materials/{id}\n  method: get\n  operationId: getMaterial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - axad\n- path: /materials/{id}\n  method: patch\n  operationId: patchMaterial\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /materials/{id}\n \
  \ method: delete\n  operationId: deleteMaterial\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /materials/{id}/page\n  method: put\n  operationId: putMaterialPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /materials/{id}/pages/{index}/worked\n  method: post\n  operationId: markPageWorked\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /materials/{id}/pages/{index}/speech\n  method: post\n  operationId: hearSpokenAnswer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /materials/{id}/pages/{index}/evaluate\n  method: post\n  operationId: evaluatePageAnswer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /materials/{id}/answers\n  method: delete\n  operationId: resetAnswers\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n    scope:\n    - axad\n- path: /materials/{id}/close\n  method: post\n  operationId: closeLesson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /materials/{id}/open\n  method: post\n  operationId: openLesson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /materials/{id}/sentences\n  method: get\n  operationId: readSentences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - axad\n- path: /materials/{id}/handin\n  method: post\n  operationId: handInExam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /materials/{id}/passages/{passage}/transcript\n  method: post\n  operationId: transcribePassage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /exams\n  method: post\n  operationId: createExam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /catalog\n  method: get\n  operationId: browseCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - axad\n- path: /catalog/{id}\n  method: post\n  operationId: addCatalogLesson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /runbooks\n  method: get\n  operationId: listRunbooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - axad\n- path: /runbooks/{id}/start\n  method: post\n  operationId: startRunbook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /runbooks/{id}/record\n  method: post\n  operationId: recordRunbookStep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n    scope:\n    - axad\n- path: /cards\n  method: get\n  operationId: listCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - axad\n- path: /cards/{id}\n  method: get\n  operationId: getCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - axad\n- path: /cards/{id}\n  method: delete\n  operationId: deleteCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /cards/{id}/exercises\n  method: post\n  operationId: writeExercises\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /practice\n  method: post\n  operationId: startPractice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /practice/{id}/next\n  method: get\n  operationId: nextExercise\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - axad\n- path: /practice/{id}/answers\n  method: post\n  operationId: answerExercise\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /speech\n  method: post\n  operationId: speak\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /audio/{hash}\n  method: get\n  operationId: getAudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - axad\n- path: /media/transcripts\n  method: post\n  operationId: findMediaTranscripts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - axad\n- path: /media/transcript\n  method: post\n  operationId: transcribeMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /images\n  method: get\n  operationId: findImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - axad\n- path: /images\n  method: post\n  operationId: nominateImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /images/{id}\n  method: get\n  operationId: getImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - axad\n- path: /image-files/{file}\n  method: get\n  operationId: getImageFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - axad\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - axad\n- path: /account\n  method: delete\n  operationId: deleteAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /billing/checkout\n  method: post\n  operationId: startCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /billing/portal\n  method: post\n  operationId: openBillingPortal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /billing/redeem\n  method: post\n  operationId:\
  \ redeemGift\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /oauth/register\n  method: post\n  operationId: registerClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /oauth/token\n  method: post\n  operationId: token\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - axad\n- path: /oauth/revoke\n  method: post\n  operationId: revokeToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n    scope:\n    - axad\n"
source_yaml_url: https://artifacts.apis.io/axad-ai/agentic-access/axad-ai-agentic-access.yml
summary_line: 48 operations · 32 acting · 2 human-in-the-loop
tags:
- Company
- Language Learning
- Education
- AI Tutor
- MCP
- Flashcards
- Dutch
- Exam Preparation
- OAuth 2.1
---
