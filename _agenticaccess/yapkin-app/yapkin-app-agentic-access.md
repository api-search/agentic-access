---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: yapkin-app-account-api-openapi.yml
  format: yaml
  label: Yapkin Account API
  slug: yapkin-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yapkin-app/openapi/yapkin-app-account-api-openapi.yml
- filename: yapkin-app-flashcards-api-openapi.yml
  format: yaml
  label: Yapkin Flashcards API
  slug: yapkin-app-flashcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yapkin-app/openapi/yapkin-app-flashcards-api-openapi.yml
- filename: yapkin-app-meanings-api-openapi.yml
  format: yaml
  label: Yapkin Meanings API
  slug: yapkin-app-meanings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yapkin-app/openapi/yapkin-app-meanings-api-openapi.yml
- filename: yapkin-app-practice-api-openapi.yml
  format: yaml
  label: Yapkin Practice API
  slug: yapkin-app-practice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yapkin-app/openapi/yapkin-app-practice-api-openapi.yml
consequence_counts:
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Yapkin Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Yapkin exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Yapkin
provider_slug: yapkin-app
slug: yapkin-app-agentic-access
source_filename: yapkin-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/yapkin-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 4\n    acting: 3\n  by_consequence:\n    read: 4\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flashcards\n  method: get\n  operationId: listFlashcards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flashcards\n  method: post\n  operationId: addFlashcard\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flashcards/due\n  method: get\n  operationId: getDueFlashcards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meanings\n  method: post\n  operationId: suggestMeaning\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /practice\n  method: get\n  operationId: getPracticeRound\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /flashcards/review\n  method: post\n  operationId: reviewFlashcard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/yapkin-app/agentic-access/yapkin-app-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Education
- Artificial Intelligence
- Language Learning
- Flashcards
- Mobile App
---
