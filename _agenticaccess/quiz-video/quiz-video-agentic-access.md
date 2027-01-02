---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 17
api_specs:
- filename: quiz-video-account-api-openapi.yml
  format: yaml
  label: Quiz.video Account API
  slug: quiz-video-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-account-api-openapi.yml
- filename: quiz-video-flashcards-api-openapi.yml
  format: yaml
  label: Quiz.video Flashcards API
  slug: quiz-video-flashcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-flashcards-api-openapi.yml
- filename: quiz-video-hooks-api-openapi.yml
  format: yaml
  label: Quiz.video Hooks API
  slug: quiz-video-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-hooks-api-openapi.yml
- filename: quiz-video-media-api-openapi.yml
  format: yaml
  label: Quiz.video Media API
  slug: quiz-video-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-media-api-openapi.yml
- filename: quiz-video-questions-api-openapi.yml
  format: yaml
  label: Quiz.video Questions API
  slug: quiz-video-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-questions-api-openapi.yml
- filename: quiz-video-quizzes-api-openapi.yml
  format: yaml
  label: Quiz.video Quizzes API
  slug: quiz-video-quizzes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-quizzes-api-openapi.yml
- filename: quiz-video-renders-api-openapi.yml
  format: yaml
  label: Quiz.video Renders API
  slug: quiz-video-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-renders-api-openapi.yml
- filename: quiz-video-status-api-openapi.yml
  format: yaml
  label: Quiz.video Status API
  slug: quiz-video-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-status-api-openapi.yml
- filename: quiz-video-templates-api-openapi.yml
  format: yaml
  label: Quiz.video Templates API
  slug: quiz-video-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-templates-api-openapi.yml
consequence_counts:
  read: 17
  write: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Quiz.video Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 40
overview: 'Quiz.video exposes 40 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 23 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Quiz.video
provider_slug: quiz-video
slug: quiz-video-agentic-access
source_filename: quiz-video-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/quiz-video-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    connected: 17\n    acting: 23\n  by_consequence:\n    read: 17\n    write: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/quizzes\n  method: get\n  operationId: listQuizzes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    -\
  \ api:read\n- path: /api/v1/quizzes\n  method: post\n  operationId: createQuiz\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/quizzes/generate\n  method: post\n  operationId: generateQuiz\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/quizzes/{id}\n  method: get\n  operationId: getQuiz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n   \
  \ - api:read\n- path: /api/v1/quizzes/{id}\n  method: patch\n  operationId: updateQuiz\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/quizzes/{id}\n  method: delete\n  operationId: deleteQuiz\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/quizzes/{id}/questions\n  method: get\n  operationId: listQuizQuestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n    scope:\n    - api:read\n- path: /api/v1/quizzes/{id}/questions\n  method: post\n  operationId: addQuizQuestions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/quizzes/{id}/share\n  method: post\n  operationId: shareQuiz\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/quizzes/{id}/media\n  method: get\n  operationId: getQuizMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/quizzes/{id}/media\n  method: patch\n  operationId: updateQuizMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/media\n  method: get\n  operationId: listMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/media/uploads\n  method: post\n  operationId: createMediaUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/media/uploads/{id}/complete\n  method: post\n  operationId: completeMediaUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/media/{id}\n  method: delete\n  operationId: deleteMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/quizzes/{id}/results\n  method: get\n  operationId: getQuizResults\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/quizzes/{id}/hooks\n  method: get\n  operationId: listQuizHooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/quizzes/{id}/hooks\n  method: post\n  operationId: createQuizHook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/quizzes/{id}/hooks\n  method: patch\n  operationId: updateQuizHook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/quizzes/{id}/hooks\n  method: delete\n  operationId: deleteQuizHook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/flashcards\n  method: get\n  operationId: listFlashcardDecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/flashcards\n  method: post\n  operationId: createFlashcardDeck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/flashcards/{id}\n  method: get\n  operationId: getFlashcardDeck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/flashcards/{id}\n  method: delete\n  operationId: deleteFlashcardDeck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/renders\n  method: get\n  operationId: listRenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/renders\n  method: post\n  operationId: createRender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/renders/{sessionId}\n  method: get\n  operationId: getRender\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/renders/{sessionId}/download\n  method: post\n  operationId: createRenderDownloadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/images/upload\n  method: post\n  operationId: uploadImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/questions/{questionId}/images\n  method: post\n  operationId: attachQuestionImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/music\n  method: get\n  operationId: listMusicTracks\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/templates\n  method: post\n  operationId: createTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/templates/{id}\n\
  \  method: get\n  operationId: getTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/templates/{id}\n  method: put\n  operationId: updateTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/templates/{id}\n  method: delete\n  operationId: deleteTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/templates/{id}/apply\n\
  \  method: post\n  operationId: applyTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n"
source_yaml_url: https://artifacts.apis.io/quiz-video/agentic-access/quiz-video-agentic-access.yml
summary_line: 40 operations · 23 acting
tags:
- Artificial Intelligence
- Video
- Quiz
- Short-form
- Social Media
- Company
---
