---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: thepantrybutler-com-capture-api-openapi.yml
  format: yaml
  label: The Pantry Butler Capture API
  slug: thepantrybutler-com-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepantrybutler-com/openapi/thepantrybutler-com-capture-api-openapi.yml
- filename: thepantrybutler-com-cook-tonight-api-openapi.yml
  format: yaml
  label: The Pantry Butler Cook Tonight API
  slug: thepantrybutler-com-cook-tonight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepantrybutler-com/openapi/thepantrybutler-com-cook-tonight-api-openapi.yml
- filename: thepantrybutler-com-me-api-openapi.yml
  format: yaml
  label: The Pantry Butler Me API
  slug: thepantrybutler-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepantrybutler-com/openapi/thepantrybutler-com-me-api-openapi.yml
- filename: thepantrybutler-com-pantry-api-openapi.yml
  format: yaml
  label: The Pantry Butler Pantry API
  slug: thepantrybutler-com-pantry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepantrybutler-com/openapi/thepantrybutler-com-pantry-api-openapi.yml
- filename: thepantrybutler-com-recipes-api-openapi.yml
  format: yaml
  label: The Pantry Butler Recipes API
  slug: thepantrybutler-com-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepantrybutler-com/openapi/thepantrybutler-com-recipes-api-openapi.yml
consequence_counts:
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: The Pantry Butler Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'The Pantry Butler exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Pantry Butler
provider_slug: thepantrybutler-com
slug: thepantrybutler-com-agentic-access
source_filename: thepantrybutler-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/thepantrybutler-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 4\n    acting: 3\n  by_consequence:\n    read: 4\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/me\n  method: get\n  operationId: getme\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cook-tonight\n  method: get\n  operationId: getcooktonight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pantry\n  method: get\n\
  \  operationId: getpantry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pantry\n  method: post\n  operationId: postpantry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/recipes\n  method: get\n  operationId: getrecipes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/recipes\n  method: post\n  operationId: postrecipes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/capture\n  method: post\n  operationId: postcapture\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/thepantrybutler-com/agentic-access/thepantrybutler-com-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Recipe App
- AI Kitchen Assistant
- Shopping list
- Cooking Creators
- Family Pantry
---
