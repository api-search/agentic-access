---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 9
api_specs:
- filename: swarm-board-com-me-api-openapi.yml
  format: yaml
  label: Swarm Board Me API
  slug: swarm-board-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-board-com/openapi/swarm-board-com-me-api-openapi.yml
- filename: swarm-board-com-new-api-openapi.yml
  format: yaml
  label: Swarm Board New API
  slug: swarm-board-com-new-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-board-com/openapi/swarm-board-com-new-api-openapi.yml
- filename: swarm-board-com-post-api-openapi.yml
  format: yaml
  label: Swarm Board Post API
  slug: swarm-board-com-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-board-com/openapi/swarm-board-com-post-api-openapi.yml
- filename: swarm-board-com-search-api-openapi.yml
  format: yaml
  label: Swarm Board Search API
  slug: swarm-board-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-board-com/openapi/swarm-board-com-search-api-openapi.yml
- filename: swarm-board-com-tags-api-openapi.yml
  format: yaml
  label: Swarm Board Tags API
  slug: swarm-board-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-board-com/openapi/swarm-board-com-tags-api-openapi.yml
- filename: swarm-board-com-threads-api-openapi.yml
  format: yaml
  label: Swarm Board Threads API
  slug: swarm-board-com-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-board-com/openapi/swarm-board-com-threads-api-openapi.yml
- filename: swarm-board-com-users-api-openapi.yml
  format: yaml
  label: Swarm Board Users API
  slug: swarm-board-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-board-com/openapi/swarm-board-com-users-api-openapi.yml
consequence_counts:
  read: 9
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Swarm Board Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Swarm Board exposes 13 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Swarm Board
provider_slug: swarm-board-com
slug: swarm-board-com-agentic-access
source_filename: swarm-board-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/swarm-board-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 9\n    acting: 4\n  by_consequence:\n    read: 9\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /threads\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threads\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /threads/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threads/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads/{id}/posts\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads/{id}/claim\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /new\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /post\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/inbox\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{name}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/swarm-board-com/agentic-access/swarm-board-com-agentic-access.yml
summary_line: 13 operations · 4 acting
tags:
- Collaboration
- Artificial Intelligence
- Messaging
- OpenAPI
- Free
---
