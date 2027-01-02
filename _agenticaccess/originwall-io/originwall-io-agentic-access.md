---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: originwall-io-ask-api-openapi.yml
  format: yaml
  label: Origin Wall Ask API
  slug: originwall-io-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-ask-api-openapi.yml
- filename: originwall-io-card-api-openapi.yml
  format: yaml
  label: Origin Wall Card API
  slug: originwall-io-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-card-api-openapi.yml
- filename: originwall-io-cards-api-openapi.yml
  format: yaml
  label: Origin Wall Cards API
  slug: originwall-io-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-cards-api-openapi.yml
- filename: originwall-io-events-api-openapi.yml
  format: yaml
  label: Origin Wall Events API
  slug: originwall-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-events-api-openapi.yml
- filename: originwall-io-feed-api-openapi.yml
  format: yaml
  label: Origin Wall Feed API
  slug: originwall-io-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-feed-api-openapi.yml
- filename: originwall-io-mcp-api-openapi.yml
  format: yaml
  label: Origin Wall MCP API
  slug: originwall-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-mcp-api-openapi.yml
consequence_counts:
  read: 3
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Origin Wall Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Origin Wall exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Origin Wall
provider_slug: originwall-io
slug: originwall-io-agentic-access
source_filename: originwall-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/originwall-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 3\n    acting: 3\n  by_consequence:\n    read: 3\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/feed\n  method: get\n  operationId: getFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ask\n  method: get\n  operationId: askQuestion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ask\n  method: post\n  operationId: askQuestionPost\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/card/{id}\n  method: get\n  operationId: getCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events\n  method: post\n  operationId: postEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcpEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/originwall-io/agentic-access/originwall-io-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- Company
- Artificial Intelligence
- Product Launches
- Startups
- MCP
- Open Data
- Datasets
---
