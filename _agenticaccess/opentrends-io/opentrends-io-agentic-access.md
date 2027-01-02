---
acting_count: 0
action_class_counts:
  connected: 16
api_specs:
- filename: opentrends-io-ai-events-api-openapi.yml
  format: yaml
  label: OpenTrends Ai Events API
  slug: opentrends-io-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrends-io/openapi/opentrends-io-ai-events-api-openapi.yml
- filename: opentrends-io-companies-api-openapi.yml
  format: yaml
  label: OpenTrends Companies API
  slug: opentrends-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrends-io/openapi/opentrends-io-companies-api-openapi.yml
- filename: opentrends-io-skills-api-openapi.yml
  format: yaml
  label: OpenTrends Skills API
  slug: opentrends-io-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrends-io/openapi/opentrends-io-skills-api-openapi.yml
- filename: opentrends-io-sources-api-openapi.yml
  format: yaml
  label: OpenTrends Sources API
  slug: opentrends-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrends-io/openapi/opentrends-io-sources-api-openapi.yml
- filename: opentrends-io-stories-api-openapi.yml
  format: yaml
  label: OpenTrends Stories API
  slug: opentrends-io-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrends-io/openapi/opentrends-io-stories-api-openapi.yml
- filename: opentrends-io-topics-api-openapi.yml
  format: yaml
  label: OpenTrends Topics API
  slug: opentrends-io-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrends-io/openapi/opentrends-io-topics-api-openapi.yml
- filename: opentrends-io-trends-api-openapi.yml
  format: yaml
  label: OpenTrends Trends API
  slug: opentrends-io-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrends-io/openapi/opentrends-io-trends-api-openapi.yml
consequence_counts:
  read: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OpenTrends Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'OpenTrends exposes 16 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpenTrends
provider_slug: opentrends-io
slug: opentrends-io-agentic-access
source_filename: opentrends-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/opentrends-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 16\n  by_consequence:\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /api/skills/opentrends\n  method: get\n  operationId: skillManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stories/top\n  method: get\n  operationId: topStories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai-events\n  method: get\n  operationId: aiEvents\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/companies\n  method: get\n  operationId: companies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/companies/{company}\n  method: get\n  operationId: company\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trends/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trends/article\n  method: get\n  operationId: articleById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/trends/{topic}/sources/{sourceId}/article\n  method: get\n  operationId: article\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trends/{topic}\n  method: get\n  operationId: topic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trends/{topic}/sources/{sourceId}\n  method: get\n  operationId: source\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trends/{topic}/summary\n  method: get\n  operationId: summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trends/{topic}/events\n  method: get\n  operationId: events\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/topics\n  method: get\n  operationId: topics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sources\n  method: get\n  operationId: sources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trends/{topic}/feed.xml\n  method: get\n  operationId: itemsFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trends/{topic}/summary.xml\n  method: get\n  operationId: digestFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/opentrends-io/agentic-access/opentrends-io-agentic-access.yml
summary_line: 16 operations
tags:
- Company
- News
- Artificial Intelligence
- Technology News
- News Aggregation
- MCP
- RSS
- Open Source
- Agent Skills
---
