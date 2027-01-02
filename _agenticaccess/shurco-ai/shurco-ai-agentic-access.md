---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: shurco-ai-llms-txt-api-openapi.yml
  format: yaml
  label: Alexey Shurov Llms.txt API
  slug: shurco-ai-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shurco-ai/openapi/shurco-ai-llms-txt-api-openapi.yml
- filename: shurco-ai-site-index-json-api-openapi.yml
  format: yaml
  label: Alexey Shurov Site Index.json API
  slug: shurco-ai-site-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shurco-ai/openapi/shurco-ai-site-index-json-api-openapi.yml
- filename: shurco-ai-tools-api-openapi.yml
  format: yaml
  label: Alexey Shurov Tools API
  slug: shurco-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shurco-ai/openapi/shurco-ai-tools-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Alexey Shurov Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Alexey Shurov exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Alexey Shurov
provider_slug: shurco-ai
slug: shurco-ai-agentic-access
source_filename: shurco-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/shurco-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /tools/llm-api-pricing/prices.json\n  method: get\n  operationId: getLlmPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/llm-api-pricing/statistics/stats.json\n  method: get\n  operationId: getLlmPricingStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /site-index.json\n\
  \  method: get\n  operationId: getSiteIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getBriefing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/shurco-ai/agentic-access/shurco-ai-agentic-access.yml
summary_line: 4 operations
tags:
- Artificial Intelligence
- Automation
- Consulting
- Production
- London
---
