---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 8
api_specs:
- filename: movekit-com-account-api-openapi.yml
  format: yaml
  label: MoveKit Account API
  slug: movekit-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movekit-com/openapi/movekit-com-account-api-openapi.yml
- filename: movekit-com-deliveries-api-openapi.yml
  format: yaml
  label: MoveKit Deliveries API
  slug: movekit-com-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movekit-com/openapi/movekit-com-deliveries-api-openapi.yml
- filename: movekit-com-exercises-api-openapi.yml
  format: yaml
  label: MoveKit Exercises API
  slug: movekit-com-exercises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movekit-com/openapi/movekit-com-exercises-api-openapi.yml
- filename: movekit-com-taxonomies-api-openapi.yml
  format: yaml
  label: MoveKit Taxonomies API
  slug: movekit-com-taxonomies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movekit-com/openapi/movekit-com-taxonomies-api-openapi.yml
consequence_counts:
  read: 8
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MoveKit Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'MoveKit exposes 10 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MoveKit
provider_slug: movekit-com
slug: movekit-com-agentic-access
source_filename: movekit-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/movekit-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 8\n    acting: 2\n  by_consequence:\n    read: 8\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /exercises\n  method: get\n  operationId: listExercises\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exercises/{id}\n  method: get\n  operationId: getExercise\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /taxonomies\n  method: get\n  operationId:\
  \ getTaxonomies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entitlements\n  method: get\n  operationId: getEntitlements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deliveries\n  method: post\n  operationId: createDeliveries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{grantId}\n  method: get\n  operationId: getMedia\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{grantId}\n  method: head\n  operationId: headMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embeds\n  method: get\n  operationId: listEmbeds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embeds/rotate\n  method: post\n  operationId: rotateEmbeds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/movekit-com/agentic-access/movekit-com-agentic-access.yml
summary_line: 10 operations · 2 acting
tags:
- Company
- Fitness
- Animation
- 3D
---
