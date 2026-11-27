---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 14
api_specs:
- filename: the-trivia-api-com-meta-api-openapi.yml
  format: yaml
  label: The Trivia API Meta API
  slug: the-trivia-api-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-trivia-api-com/openapi/the-trivia-api-com-meta-api-openapi.yml
- filename: the-trivia-api-com-questions-api-openapi.yml
  format: yaml
  label: The Trivia API Questions API
  slug: the-trivia-api-com-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-trivia-api-com/openapi/the-trivia-api-com-questions-api-openapi.yml
- filename: the-trivia-api-com-quizzes-api-openapi.yml
  format: yaml
  label: The Trivia API Quizzes API
  slug: the-trivia-api-com-quizzes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-trivia-api-com/openapi/the-trivia-api-com-quizzes-api-openapi.yml
- filename: the-trivia-api-com-sessions-api-openapi.yml
  format: yaml
  label: The Trivia API Sessions API
  slug: the-trivia-api-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-trivia-api-com/openapi/the-trivia-api-com-sessions-api-openapi.yml
consequence_counts:
  read: 14
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: The Trivia API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'The Trivia API exposes 19 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Trivia API
provider_slug: the-trivia-api-com
slug: the-trivia-api-com-agentic-access
source_filename: the-trivia-api-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/the-trivia-api-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 14\n    acting: 5\n  by_consequence:\n    read: 14\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /quizzes\n  method: get\n  operationId: getMyQuizzes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags\n  method: get\n  operationId: getTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /totals-per-tag\n  method: get\n  operationId:\
  \ getTotalsPerTag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata\n  method: get\n  operationId: getMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/content-filter\n  method: get\n  operationId: getContentFilterMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /languages\n  method: get\n  operationId: getAllLanguages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /question/{id}\n  method: get\n  operationId: getQuestionById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /question/{id}/report\n  method: post\n  operationId: reportQuestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /question/{id}/validate\n  method: post\n  operationId: validateQuestionAnswer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /questions\n  method: get\n  operationId: getRandomQuestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /questions/count\n  method: get\n  operationId: getQuestionCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /questions/search\n  method: post\n  operationId: searchQuestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quiz/{id}\n  method: get\n  operationId: getQuiz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quiz/{id}\n  method: delete\n  operationId: deleteQuiz\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quiz\n  method: post\n  operationId: createQuiz\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /session\n  method: post\n  operationId: createSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /session/{id}\n  method: get\n  operationId: getSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /session/{id}/preview-questions\n  method: get\n  operationId: previewSessionQuestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /session/{id}/questions\n  method:\
  \ post\n  operationId: markQuestionsAsUsed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/the-trivia-api-com/agentic-access/the-trivia-api-com-agentic-access.yml
summary_line: 19 operations · 5 acting
tags:
- Company
- Trivia
- JSON
- Questions
---
