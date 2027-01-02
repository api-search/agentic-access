---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 5
api_specs:
- filename: localselections-com-bracket-api-openapi.yml
  format: yaml
  label: Local Selections Bracket API
  slug: localselections-com-bracket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localselections-com/openapi/localselections-com-bracket-api-openapi.yml
- filename: localselections-com-events-api-openapi.yml
  format: yaml
  label: Local Selections Events API
  slug: localselections-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localselections-com/openapi/localselections-com-events-api-openapi.yml
- filename: localselections-com-groups-api-openapi.yml
  format: yaml
  label: Local Selections Groups API
  slug: localselections-com-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localselections-com/openapi/localselections-com-groups-api-openapi.yml
- filename: localselections-com-introspect-api-openapi.yml
  format: yaml
  label: Local Selections Introspect API
  slug: localselections-com-introspect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localselections-com/openapi/localselections-com-introspect-api-openapi.yml
- filename: localselections-com-movies-api-openapi.yml
  format: yaml
  label: Local Selections Movies API
  slug: localselections-com-movies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localselections-com/openapi/localselections-com-movies-api-openapi.yml
- filename: localselections-com-places-api-openapi.yml
  format: yaml
  label: Local Selections Places API
  slug: localselections-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localselections-com/openapi/localselections-com-places-api-openapi.yml
- filename: localselections-com-search-api-openapi.yml
  format: yaml
  label: Local Selections Search API
  slug: localselections-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localselections-com/openapi/localselections-com-search-api-openapi.yml
- filename: localselections-com-spin-api-openapi.yml
  format: yaml
  label: Local Selections Spin API
  slug: localselections-com-spin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localselections-com/openapi/localselections-com-spin-api-openapi.yml
- filename: localselections-com-surprise-me-api-openapi.yml
  format: yaml
  label: Local Selections Surprise Me API
  slug: localselections-com-surprise-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localselections-com/openapi/localselections-com-surprise-me-api-openapi.yml
consequence_counts:
  read: 5
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Local Selections Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Local Selections exposes 10 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Local Selections
provider_slug: localselections-com
slug: localselections-com-agentic-access
source_filename: localselections-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/localselections-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 5\n    connected: 5\n  by_consequence:\n    write: 5\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /spin\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bracket\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surprise-me\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/join\n  method: post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /introspect\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /places\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /movies\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/localselections-com/agentic-access/localselections-com-agentic-access.yml
summary_line: 10 operations · 5 acting
tags:
- Company
- Decision Games
- Location-based
- Entertainment
- Food
---
