---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 9
api_specs:
- filename: unbabel-account-api-openapi.yml
  format: yaml
  label: Unbabel Account API
  slug: unbabel-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbabel/openapi/unbabel-account-api-openapi.yml
- filename: unbabel-language-pairs-api-openapi.yml
  format: yaml
  label: Unbabel Language Pairs API
  slug: unbabel-language-pairs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbabel/openapi/unbabel-language-pairs-api-openapi.yml
- filename: unbabel-machine-translation-api-openapi.yml
  format: yaml
  label: Unbabel Machine Translation API
  slug: unbabel-machine-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbabel/openapi/unbabel-machine-translation-api-openapi.yml
- filename: unbabel-tone-and-topic-api-openapi.yml
  format: yaml
  label: Unbabel Tone and Topic API
  slug: unbabel-tone-and-topic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbabel/openapi/unbabel-tone-and-topic-api-openapi.yml
- filename: unbabel-translation-api-openapi.yml
  format: yaml
  label: Unbabel Translation API
  slug: unbabel-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbabel/openapi/unbabel-translation-api-openapi.yml
- filename: unbabel-word-count-api-openapi.yml
  format: yaml
  label: Unbabel Word Count API
  slug: unbabel-word-count-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbabel/openapi/unbabel-word-count-api-openapi.yml
consequence_counts:
  read: 9
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Unbabel Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Unbabel exposes 13 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Unbabel
provider_slug: unbabel
slug: unbabel-agentic-access
source_filename: unbabel-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/unbabel-account-api-openapi.yml, openapi/unbabel-language-pairs-api-openapi.yml,\n  openapi/unbabel-machine-translation-api-openapi.yml, openapi/unbabel-tone-and-topic-api-openapi.yml,\n  openapi/unbabel-translation-api-openapi.yml, openapi/unbabel-word-count-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 9\n    acting: 4\n  by_consequence:\n    read: 9\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /account/\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /language_pair/\n\
  \  method: get\n  operationId: listLanguagePairs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mt_translation/\n  method: get\n  operationId: listMachineTranslations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mt_translation/\n  method: post\n  operationId: createMachineTranslation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mt_translation/{uid}/\n  method: get\n  operationId: getMachineTranslation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /mt_translation/{uid}/\n  method: patch\n  operationId: upgradeMachineTranslation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tone/\n  method: get\n  operationId: listTones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topic/\n  method: get\n  operationId: listTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /translation/\n  method: get\n  operationId: listTranslations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /translation/\n  method: post\n  operationId: createTranslation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /translation/\n  method: patch\n  operationId: bulkUpdateTranslations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /translation/{uid}/\n  method: get\n  operationId: getTranslation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wordcount/\n  method: post\n  operationId: calculateWordCount\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/unbabel/agentic-access/unbabel-agentic-access.yml
summary_line: 13 operations · 4 acting
tags:
- Translation
- Localization
- Language Operations
- Lang Ops
- Machine Translation
- Human-in-the-loop
- Artificial Intelligence
---
