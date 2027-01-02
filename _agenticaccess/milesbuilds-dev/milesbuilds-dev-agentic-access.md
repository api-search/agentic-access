---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 3
api_specs:
- filename: milesbuilds-dev-search-api-openapi.yml
  format: yaml
  label: Miles builds Search API
  slug: milesbuilds-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milesbuilds-dev/openapi/milesbuilds-dev-search-api-openapi.yml
- filename: milesbuilds-dev-wall-api-openapi.yml
  format: yaml
  label: Miles builds Wall API
  slug: milesbuilds-dev-wall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milesbuilds-dev/openapi/milesbuilds-dev-wall-api-openapi.yml
consequence_counts:
  read: 3
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Miles builds Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Miles builds exposes 5 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Miles builds
provider_slug: milesbuilds-dev
slug: milesbuilds-dev-agentic-access
source_filename: milesbuilds-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/milesbuilds-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 3\n    acting: 2\n  by_consequence:\n    read: 3\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/wall\n  method: get\n  operationId: listWallRepos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wall/{owner}/{name}\n  method: get\n  operationId: getWallRepo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ask\n  method: post\n  operationId:\
  \ askV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ask\n  method: post\n  operationId: ask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ask\n  method: get\n  operationId: askGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/milesbuilds-dev/agentic-access/milesbuilds-dev-agentic-access.yml
summary_line: 5 operations · 2 acting
tags:
- Company
- Security
- GitHub Actions
- Supply Chain Security
- CI/CD
- Developer Tools
- MCP
---
