---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 3
api_specs:
- filename: fauna-event-streaming-asyncapi.yml
  format: yaml
  label: Fauna Event Streaming API
  slug: event-streaming-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/fauna/asyncapi/fauna-event-streaming-asyncapi.yml
- filename: fauna-eventfeeds-api-openapi.yml
  format: yaml
  label: fauna EventFeeds API
  slug: fauna-eventfeeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fauna/openapi/fauna-eventfeeds-api-openapi.yml
- filename: fauna-query-api-openapi.yml
  format: yaml
  label: fauna Query API
  slug: fauna-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fauna/openapi/fauna-query-api-openapi.yml
- filename: fauna-schema-api-openapi.yml
  format: yaml
  label: fauna Schema API
  slug: fauna-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fauna/openapi/fauna-schema-api-openapi.yml
- filename: fauna-graph-ql-api-openapi.yml
  format: yaml
  label: Fauna Graph QL API
  slug: fauna-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fauna/openapi/fauna-graph-ql-api-openapi.yml
consequence_counts:
  read: 3
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fauna Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Fauna exposes 10 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fauna
provider_slug: fauna
slug: fauna-agentic-access
source_filename: fauna-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/fauna-eventfeeds-api-openapi.yml, openapi/fauna-graph-ql-api-openapi.yml, openapi/fauna-query-api-openapi.yml,\n  openapi/fauna-schema-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 7\n    connected: 3\n  by_consequence:\n    write: 7\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /feed/1\n  method: post\n  operationId: pollEventFeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /graphql\n  method: post\n  operationId: executeGraphQLQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /query/1\n  method: post\n  operationId: executeQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schema/1/files\n  method: get\n  operationId: getSchemaFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schema/1/update\n  method: post\n  operationId: updateSchemaFiles\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schema/1/validate\n  method: post\n  operationId: validateSchemaFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schema/1/status\n  method: get\n  operationId: getStagedSchemaStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schema/1/staged/commit\n  method: post\n  operationId: commitStagedSchema\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /schema/1/staged/abandon\n  method: post\n  operationId: abandonStagedSchema\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /import\n  method: post\n  operationId: importGraphQLSchema\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fauna/agentic-access/fauna-agentic-access.yml
summary_line: 10 operations · 7 acting
tags:
- Database
- Document Database
- Serverless
- Distributed Systems
- Change Data Capture
- GraphQL
- Cloud
- Developer Tools
- Defunct
---
