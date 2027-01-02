---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: ballotwatch-io-bills-api-openapi.yml
  format: yaml
  label: BallotWatch Bills API
  slug: ballotwatch-io-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballotwatch-io/openapi/ballotwatch-io-bills-api-openapi.yml
- filename: ballotwatch-io-datasets-api-openapi.yml
  format: yaml
  label: BallotWatch Datasets API
  slug: ballotwatch-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballotwatch-io/openapi/ballotwatch-io-datasets-api-openapi.yml
- filename: ballotwatch-io-floor-api-openapi.yml
  format: yaml
  label: BallotWatch Floor API
  slug: ballotwatch-io-floor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballotwatch-io/openapi/ballotwatch-io-floor-api-openapi.yml
- filename: ballotwatch-io-members-api-openapi.yml
  format: yaml
  label: BallotWatch Members API
  slug: ballotwatch-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballotwatch-io/openapi/ballotwatch-io-members-api-openapi.yml
- filename: ballotwatch-io-search-api-openapi.yml
  format: yaml
  label: BallotWatch Search API
  slug: ballotwatch-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballotwatch-io/openapi/ballotwatch-io-search-api-openapi.yml
- filename: ballotwatch-io-stats-api-openapi.yml
  format: yaml
  label: BallotWatch Stats API
  slug: ballotwatch-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballotwatch-io/openapi/ballotwatch-io-stats-api-openapi.yml
- filename: ballotwatch-io-votes-api-openapi.yml
  format: yaml
  label: BallotWatch Votes API
  slug: ballotwatch-io-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballotwatch-io/openapi/ballotwatch-io-votes-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: BallotWatch Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'BallotWatch exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BallotWatch
provider_slug: ballotwatch-io
slug: ballotwatch-io-agentic-access
source_filename: ballotwatch-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/ballotwatch-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/members\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/members/{bioguideId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/members/{bioguideId}/votes\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/members/{bioguideId}/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bills\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bills/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/votes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/votes/{rollCallId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/floor/schedule\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ballotwatch-io/agentic-access/ballotwatch-io-agentic-access.yml
summary_line: 12 operations
tags:
- Company
- Civic Tech
- Government
- Congress
- Elections
- Open Data
- Legislation
- MCP
---
