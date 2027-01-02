---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: gstars-dev-categories-api-openapi.yml
  format: yaml
  label: GStars Categories API
  slug: gstars-dev-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gstars-dev/openapi/gstars-dev-categories-api-openapi.yml
- filename: gstars-dev-repo-api-openapi.yml
  format: yaml
  label: GStars Repo API
  slug: gstars-dev-repo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gstars-dev/openapi/gstars-dev-repo-api-openapi.yml
- filename: gstars-dev-repositories-api-openapi.yml
  format: yaml
  label: GStars Repositories API
  slug: gstars-dev-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gstars-dev/openapi/gstars-dev-repositories-api-openapi.yml
- filename: gstars-dev-trending-api-openapi.yml
  format: yaml
  label: GStars Trending API
  slug: gstars-dev-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gstars-dev/openapi/gstars-dev-trending-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GStars Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'GStars exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GStars
provider_slug: gstars-dev
slug: gstars-dev-agentic-access
source_filename: gstars-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/gstars-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/repositories\n  method: get\n  operationId: search_repos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/repo\n  method: get\n  operationId: get_repo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trending\n  method: get\n  operationId: get_trending\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/categories\n  method: get\n  operationId: list_categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gstars-dev/agentic-access/gstars-dev-agentic-access.yml
summary_line: 4 operations
tags:
- Company
- GitHub
- Analytics
- Open Source
- Trends
---
