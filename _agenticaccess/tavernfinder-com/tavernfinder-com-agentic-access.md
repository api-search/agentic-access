---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 6
api_specs:
- filename: tavernfinder-com-activities-api-openapi.yml
  format: yaml
  label: Tavern Finder Activities API
  slug: tavernfinder-com-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-activities-api-openapi.yml
- filename: tavernfinder-com-auth-api-openapi.yml
  format: yaml
  label: Tavern Finder Auth API
  slug: tavernfinder-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-auth-api-openapi.yml
- filename: tavernfinder-com-games-bgg-api-openapi.yml
  format: yaml
  label: Tavern Finder Games Bgg API
  slug: tavernfinder-com-games-bgg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-games-bgg-api-openapi.yml
- filename: tavernfinder-com-geo-api-openapi.yml
  format: yaml
  label: Tavern Finder Geo API
  slug: tavernfinder-com-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-geo-api-openapi.yml
- filename: tavernfinder-com-users-api-openapi.yml
  format: yaml
  label: Tavern Finder Users API
  slug: tavernfinder-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-users-api-openapi.yml
- filename: tavernfinder-com-venues-api-openapi.yml
  format: yaml
  label: Tavern Finder Venues API
  slug: tavernfinder-com-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-venues-api-openapi.yml
consequence_counts:
  read: 6
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Tavern Finder Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /users/me/tokens/{id}
operation_count: 12
overview: 'Tavern Finder exposes 12 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 5 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tavern Finder
provider_slug: tavernfinder-com
slug: tavernfinder-com-agentic-access
source_filename: tavernfinder-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/tavernfinder-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 6\n    acting: 6\n  by_consequence:\n    read: 6\n    write: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /activities/discover\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /venues\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /venues/{venueId}\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /geo/me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /games-bgg\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/register\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/login\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/me/tokens\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/me/tokens\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/me/tokens/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /venues/{venueId}/activities/{activityId}/join\n\
  \  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /venues/{venueId}/activities\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tavernfinder-com/agentic-access/tavernfinder-com-agentic-access.yml
summary_line: 12 operations · 6 acting · 1 human-in-the-loop
tags:
- Gaming Events
- Tabletop Games
- Local Community
- Card Games
---
