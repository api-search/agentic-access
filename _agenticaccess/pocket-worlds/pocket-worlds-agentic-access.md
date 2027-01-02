---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 10
api_specs:
- filename: pocket-worlds-conversations-api-openapi.yml
  format: yaml
  label: Pocket Worlds Conversations API
  slug: pocket-worlds-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-conversations-api-openapi.yml
- filename: pocket-worlds-grabs-api-openapi.yml
  format: yaml
  label: Pocket Worlds Grabs API
  slug: pocket-worlds-grabs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-grabs-api-openapi.yml
- filename: pocket-worlds-items-api-openapi.yml
  format: yaml
  label: Pocket Worlds Items API
  slug: pocket-worlds-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-items-api-openapi.yml
- filename: pocket-worlds-posts-api-openapi.yml
  format: yaml
  label: Pocket Worlds Posts API
  slug: pocket-worlds-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-posts-api-openapi.yml
- filename: pocket-worlds-rooms-api-openapi.yml
  format: yaml
  label: Pocket Worlds Rooms API
  slug: pocket-worlds-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-rooms-api-openapi.yml
- filename: pocket-worlds-users-api-openapi.yml
  format: yaml
  label: Pocket Worlds Users API
  slug: pocket-worlds-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-users-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pocket Worlds Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /conversations/{conversation_id}/messages
operation_count: 11
overview: 'Pocket Worlds exposes 11 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pocket Worlds
provider_slug: pocket-worlds
slug: pocket-worlds-agentic-access
source_filename: pocket-worlds-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/pocket-worlds-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 10\n    acting: 1\n  by_consequence:\n    read: 10\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /users/{user_id}\n  method: get\n  operationId: invoke_get_user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rooms/{room_id}\n  method: get\n  operationId: invoke_get_room\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rooms\n  method:\
  \ get\n  operationId: invoke_get_rooms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{post_id}\n  method: get\n  operationId: invoke_get_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts\n  method: get\n  operationId: invoke_get_posts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items/search\n  method: get\n  operationId: invoke_search_items\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items/{item_id}\n  method: get\n  operationId: invoke_get_item\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /items\n  method: get\n  operationId: invoke_get_items\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grabs/{grab_id}\n  method: get\n  operationId: invoke_get_grab\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grabs\n  method: get\n  operationId: invoke_get_grabs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/{conversation_id}/messages\n  method: post\n  operationId: send_message\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pocket-worlds/agentic-access/pocket-worlds-agentic-access.yml
summary_line: 11 operations · 1 acting
tags:
- Company
- Gaming
- Virtual Worlds
- Social
- Avatars
- Metaverse
- Creator Economy
- Bots
---
