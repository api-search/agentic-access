---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 11
api_specs:
- filename: hangingcontext-com-ask-api-openapi.yml
  format: yaml
  label: Hanging Context Ask API
  slug: hangingcontext-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hangingcontext-com/openapi/hangingcontext-com-ask-api-openapi.yml
- filename: hangingcontext-com-feeds-api-openapi.yml
  format: yaml
  label: Hanging Context Feeds API
  slug: hangingcontext-com-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hangingcontext-com/openapi/hangingcontext-com-feeds-api-openapi.yml
- filename: hangingcontext-com-mcp-api-openapi.yml
  format: yaml
  label: Hanging Context MCP API
  slug: hangingcontext-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hangingcontext-com/openapi/hangingcontext-com-mcp-api-openapi.yml
- filename: hangingcontext-com-policy-api-openapi.yml
  format: yaml
  label: Hanging Context Policy API
  slug: hangingcontext-com-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hangingcontext-com/openapi/hangingcontext-com-policy-api-openapi.yml
- filename: hangingcontext-com-stories-api-openapi.yml
  format: yaml
  label: Hanging Context Stories API
  slug: hangingcontext-com-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hangingcontext-com/openapi/hangingcontext-com-stories-api-openapi.yml
consequence_counts:
  physical: 1
  read: 11
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hanging Context Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp
operation_count: 13
overview: 'Hanging Context exposes 13 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hanging Context
provider_slug: hangingcontext-com
slug: hangingcontext-com-agentic-access
source_filename: hangingcontext-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hangingcontext-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 11\n    acting: 2\n  by_consequence:\n    read: 11\n    write: 1\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /editions/latest.json\n  method: get\n  operationId: getLatestStories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /n/{topic}/index.json\n  method: get\n  operationId: getTopicStories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /stories/{date}/{slug}/index.json\n  method: get\n  operationId: getStory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stories/{date}/{slug}/index.md\n  method: get\n  operationId: getStoryMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /roundups/index.json\n  method: get\n  operationId: listRoundups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: get\n  operationId: askQuestionGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: post\n  operationId: askQuestionPost\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /editions/feed.json\n  method: get\n  operationId: getJsonFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /editions/feed.xml\n  method: get\n  operationId: getRssFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /editions/atom.xml\n  method: get\n  operationId: getAtomFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/reuse.json\n  method: get\n  operationId: getReuseTerms\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: get\n  operationId: getMcpInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: callMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hangingcontext-com/agentic-access/hangingcontext-com-agentic-access.yml
summary_line: 13 operations · 2 acting
tags:
- Artificial Intelligence
- News
- Stories
- Synorb
- Data
---
