---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 7
api_specs:
- filename: quizgen-dev-account-api-openapi.yml
  format: yaml
  label: QuizGen Account API
  slug: quizgen-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quizgen-dev/openapi/quizgen-dev-account-api-openapi.yml
- filename: quizgen-dev-delivery-api-openapi.yml
  format: yaml
  label: QuizGen Delivery API
  slug: quizgen-dev-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quizgen-dev/openapi/quizgen-dev-delivery-api-openapi.yml
- filename: quizgen-dev-quizzes-api-openapi.yml
  format: yaml
  label: QuizGen Quizzes API
  slug: quizgen-dev-quizzes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quizgen-dev/openapi/quizgen-dev-quizzes-api-openapi.yml
- filename: quizgen-dev-responses-api-openapi.yml
  format: yaml
  label: QuizGen Responses API
  slug: quizgen-dev-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quizgen-dev/openapi/quizgen-dev-responses-api-openapi.yml
- filename: quizgen-dev-webhooks-api-openapi.yml
  format: yaml
  label: QuizGen Webhooks API
  slug: quizgen-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quizgen-dev/openapi/quizgen-dev-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 7
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: QuizGen Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /quizzes/{id}/send
operation_count: 14
overview: 'QuizGen exposes 14 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: QuizGen
provider_slug: quizgen-dev
slug: quizgen-dev-agentic-access
source_filename: quizgen-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/quizgen-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 7\n    acting: 7\n  by_consequence:\n    read: 7\n    write: 6\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quizzes\n  method: get\n  operationId: listQuizzes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quizzes\n  method: post\n  operationId:\
  \ createQuiz\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quizzes/{id}\n  method: get\n  operationId: getQuiz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quizzes/{id}\n  method: put\n  operationId: replaceQuiz\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quizzes/{id}\n  method: patch\n  operationId: setQuizStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quizzes/{id}\n  method: delete\n  operationId: deleteQuiz\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quizzes/{id}/responses\n  method: get\n  operationId: listResponses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quizzes/{id}/responses/{rid}\n  method: get\n  operationId: getResponse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quizzes/{id}/stats\n\
  \  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quizzes/{id}/webhook\n  method: post\n  operationId: setWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quizzes/{id}/send\n  method: post\n  operationId: sendQuiz\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quizzes/{id}/sends\n  method: get\n  operationId: listSends\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quizzes/{id}/follow_up\n  method: put\n  operationId: setFollowUp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/quizgen-dev/agentic-access/quizgen-dev-agentic-access.yml
summary_line: 14 operations · 7 acting
tags:
- AI quiz generator
- Form Builder
- Lead Qualification
- event signups
- Payment Forms
- Customer Feedback
---
