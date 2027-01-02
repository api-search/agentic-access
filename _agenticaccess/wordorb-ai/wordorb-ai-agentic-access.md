---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 20
api_specs:
- filename: wordorb-ai-account-api-openapi.yml
  format: yaml
  label: Word Orb Account API
  slug: wordorb-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-account-api-openapi.yml
- filename: wordorb-ai-integrations-api-openapi.yml
  format: yaml
  label: Word Orb Integrations API
  slug: wordorb-ai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-integrations-api-openapi.yml
- filename: wordorb-ai-knowledge-graph-api-openapi.yml
  format: yaml
  label: Word Orb Knowledge Graph API
  slug: wordorb-ai-knowledge-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-knowledge-graph-api-openapi.yml
- filename: wordorb-ai-lesson-orb-api-openapi.yml
  format: yaml
  label: Word Orb Lesson Orb API
  slug: wordorb-ai-lesson-orb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-lesson-orb-api-openapi.yml
- filename: wordorb-ai-quiz-orb-api-openapi.yml
  format: yaml
  label: Word Orb Quiz Orb API
  slug: wordorb-ai-quiz-orb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-quiz-orb-api-openapi.yml
- filename: wordorb-ai-search-api-openapi.yml
  format: yaml
  label: Word Orb Search API
  slug: wordorb-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-search-api-openapi.yml
- filename: wordorb-ai-system-api-openapi.yml
  format: yaml
  label: Word Orb System API
  slug: wordorb-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-system-api-openapi.yml
- filename: wordorb-ai-text-orb-api-openapi.yml
  format: yaml
  label: Word Orb Text Orb API
  slug: wordorb-ai-text-orb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-text-orb-api-openapi.yml
- filename: wordorb-ai-word-orb-api-openapi.yml
  format: yaml
  label: Word Orb Word Orb API
  slug: wordorb-ai-word-orb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-word-orb-api-openapi.yml
consequence_counts:
  read: 20
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Word Orb Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Word Orb exposes 23 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Word Orb
provider_slug: wordorb-ai
slug: wordorb-ai-agentic-access
source_filename: wordorb-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/wordorb-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 20\n    acting: 3\n  by_consequence:\n    read: 20\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/word/{word}\n  method: get\n  operationId: getWord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/words\n  method: get\n  operationId: listWords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/words/batch\n  method: post\n  operationId:\
  \ batchWords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/search\n  method: get\n  operationId: searchWords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autocomplete\n  method: get\n  operationId: autocomplete\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/word/{word}/related\n  method: get\n  operationId: getRelatedWords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/word-of-the-day\n  method: get\n  operationId:\
  \ wordOfTheDay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lesson\n  method: get\n  operationId: getLesson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lessons\n  method: get\n  operationId: listLessons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/quiz\n  method: get\n  operationId: getQuiz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/quiz/random\n  method: get\n  operationId: randomQuiz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/graph/word\n  method: get\n  operationId: graphWord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/text\n  method: post\n  operationId: textOrb\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/signup\n  method: post\n  operationId: signup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/keys/me\n  method: get\n  operationId: getKeyStatus\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats\n  method: get\n  operationId: stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/random-word\n  method: get\n  operationId: randomWord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tracks\n  method: get\n  operationId: listTracks\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/archetypes\n  method: get\n  operationId: listArchetypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations\n  method: get\n  operationId: getIntegrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/errors\n  method: get\n  operationId: errorCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/wordorb-ai/agentic-access/wordorb-ai-agentic-access.yml
summary_line: 23 operations · 3 acting
tags:
- Vocabulary API
- Education
- Language Translation
- Knowledge Graph
- Lesson Content
- Assessment API
---
