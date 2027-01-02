---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: simplejacks-ai-guides-api-openapi.yml
  format: yaml
  label: Simple Jacks Guides API
  slug: simplejacks-ai-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplejacks-ai/openapi/simplejacks-ai-guides-api-openapi.yml
- filename: simplejacks-ai-routing-api-openapi.yml
  format: yaml
  label: Simple Jacks Routing API
  slug: simplejacks-ai-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplejacks-ai/openapi/simplejacks-ai-routing-api-openapi.yml
- filename: simplejacks-ai-search-api-openapi.yml
  format: yaml
  label: Simple Jacks Search API
  slug: simplejacks-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplejacks-ai/openapi/simplejacks-ai-search-api-openapi.yml
- filename: simplejacks-ai-sources-api-openapi.yml
  format: yaml
  label: Simple Jacks Sources API
  slug: simplejacks-ai-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplejacks-ai/openapi/simplejacks-ai-sources-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Simple Jacks Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Simple Jacks exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Simple Jacks
provider_slug: simplejacks-ai
slug: simplejacks-ai-agentic-access
source_filename: simplejacks-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/simplejacks-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /guides\n  method: get\n  operationId: listGuides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guides\n  method: head\n  operationId: listGuidesHeaders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guides/{id}\n  method: get\n  operationId: getGuide\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guides/{id}\n  method: head\n  operationId: getGuideHeaders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: head\n  operationId: searchItemsHeaders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fetch\n  method: get\n  operationId: fetchItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fetch\n  method: head\n  operationId:\
  \ fetchItemHeaders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools\n  method: get\n  operationId: routeTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools\n  method: head\n  operationId: routeTaskHeaders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/simplejacks-ai/agentic-access/simplejacks-ai-agentic-access.yml
summary_line: 10 operations
tags:
- Company
- Tax
- Accounting
- Sales Tax
- California
- Software Tax
- MCP
- Agent Skills
- Guides
- Bookkeeping
---
