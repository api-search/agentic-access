---
acting_count: 0
action_class_counts:
  connected: 17
api_specs:
- filename: ingilizce-io-ask-api-openapi.yml
  format: yaml
  label: ingilizce.io Ask API
  slug: ingilizce-io-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-ask-api-openapi.yml
- filename: ingilizce-io-atlas-json-api-openapi.yml
  format: yaml
  label: ingilizce.io Atlas.json API
  slug: ingilizce-io-atlas-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-atlas-json-api-openapi.yml
- filename: ingilizce-io-captains-api-openapi.yml
  format: yaml
  label: ingilizce.io Captains API
  slug: ingilizce-io-captains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-captains-api-openapi.yml
- filename: ingilizce-io-catalog-json-api-openapi.yml
  format: yaml
  label: ingilizce.io Catalog.json API
  slug: ingilizce-io-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-catalog-json-api-openapi.yml
- filename: ingilizce-io-collocations-json-api-openapi.yml
  format: yaml
  label: ingilizce.io Collocations.json API
  slug: ingilizce-io-collocations-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-collocations-json-api-openapi.yml
- filename: ingilizce-io-comparisons-api-openapi.yml
  format: yaml
  label: ingilizce.io Comparisons API
  slug: ingilizce-io-comparisons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-comparisons-api-openapi.yml
- filename: ingilizce-io-daily-5-stars-json-api-openapi.yml
  format: yaml
  label: ingilizce.io Daily 5 Stars.json API
  slug: ingilizce-io-daily-5-stars-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-daily-5-stars-json-api-openapi.yml
- filename: ingilizce-io-graph-json-api-openapi.yml
  format: yaml
  label: ingilizce.io Graph.json API
  slug: ingilizce-io-graph-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-graph-json-api-openapi.yml
- filename: ingilizce-io-levels-api-openapi.yml
  format: yaml
  label: ingilizce.io Levels API
  slug: ingilizce-io-levels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-levels-api-openapi.yml
- filename: ingilizce-io-lighthouse-exam-a1-json-api-openapi.yml
  format: yaml
  label: ingilizce.io Lighthouse Exam A1.json API
  slug: ingilizce-io-lighthouse-exam-a1-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-lighthouse-exam-a1-json-api-openapi.yml
- filename: ingilizce-io-search-index-json-api-openapi.yml
  format: yaml
  label: ingilizce.io Search Index.json API
  slug: ingilizce-io-search-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-search-index-json-api-openapi.yml
- filename: ingilizce-io-topics-api-openapi.yml
  format: yaml
  label: ingilizce.io Topics API
  slug: ingilizce-io-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-topics-api-openapi.yml
- filename: ingilizce-io-word-api-openapi.yml
  format: yaml
  label: ingilizce.io Word API
  slug: ingilizce-io-word-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-word-api-openapi.yml
- filename: ingilizce-io-words-api-openapi.yml
  format: yaml
  label: ingilizce.io Words API
  slug: ingilizce-io-words-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-words-api-openapi.yml
consequence_counts:
  read: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ingilizce.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'ingilizce.io exposes 17 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ingilizce.io
provider_slug: ingilizce-io
slug: ingilizce-io-agentic-access
source_filename: ingilizce-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/ingilizce-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 17\n  by_consequence:\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /api/search-index.json\n  method: get\n  operationId: getSearchIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/graph.json\n  method: get\n  operationId: getVocabularyGraph\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/collocations.json\n  method: get\n  operationId:\
  \ getCollocationsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/topics/index.json\n  method: get\n  operationId: listTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/topics/{topic}.json\n  method: get\n  operationId: getTopicVocabulary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/captains/index.json\n  method: get\n  operationId: listCaptains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/captains/{captain}.json\n  method: get\n  operationId: getCaptainCurriculum\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/comparisons/index.json\n  method: get\n  operationId: listComparisons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/comparisons/{pair}.json\n  method: get\n  operationId: getComparisonGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{lang}/word/{slug}.md\n  method: get\n  operationId: getWordMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/catalog.json\n  method: get\n  operationId: getVocabularyCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/words/{slug}.json\n  method: get\n  operationId: getWordLesson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/levels/{level}.json\n  method: get\n  operationId: getLevelWords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/daily-5-stars.json\n  method: get\n  operationId: getDailyFiveStars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/atlas.json\n  method: get\n  operationId: getSeaAtlas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lighthouse-exam-a1.json\n  method: get\n  operationId: getLighthouseExamA1\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: get\n  operationId: nlwebAsk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ingilizce-io/agentic-access/ingilizce-io-agentic-access.yml
summary_line: 17 operations
tags:
- Company
- Education
- Language Learning
- Vocabulary
- English
- Turkish
- MCP
- Video
---
