---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 9
api_specs:
- filename: promptfrenzy-com-directory-api-openapi.yml
  format: yaml
  label: Prompt Frenzy Directory API
  slug: promptfrenzy-com-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptfrenzy-com/openapi/promptfrenzy-com-directory-api-openapi.yml
- filename: promptfrenzy-com-discovery-api-openapi.yml
  format: yaml
  label: Prompt Frenzy Discovery API
  slug: promptfrenzy-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptfrenzy-com/openapi/promptfrenzy-com-discovery-api-openapi.yml
consequence_counts:
  read: 9
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Prompt Frenzy Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Prompt Frenzy exposes 10 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Prompt Frenzy
provider_slug: promptfrenzy-com
slug: promptfrenzy-com-agentic-access
source_filename: promptfrenzy-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/promptfrenzy-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 9\n    acting: 1\n  by_consequence:\n    read: 9\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /.well-known/ai-tools.json\n  method: get\n  operationId: listDirectoryTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ai-tools.schema.json\n  method: get\n  operationId: getToolFeedSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /state-of-ai-tools\n  method: get\n  operationId: getStateOfAiToolsPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llm-directory-recommendations\n  method: get\n  operationId: getLlmDirectoryRecommendationsPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/llm-eval-latest.json\n  method: get\n  operationId: getLlmEvalLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId: getSitemap\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/directory/submit\n  method: post\n  operationId: submitDirectoryTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /directory\n  method: get\n  operationId: getDirectoryPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /directory/{slug}\n  method: get\n  operationId: getDirectoryToolPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/promptfrenzy-com/agentic-access/promptfrenzy-com-agentic-access.yml
summary_line: 10 operations · 1 acting
tags:
- Artificial Intelligence
- Image Generation
- Prompt Library
- Creative
---
