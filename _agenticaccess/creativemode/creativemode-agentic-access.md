---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 1
api_specs:
- filename: creativemode-openapi.json
  format: json
  label: CreativeMode API
  slug: creativemode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativemode/openapi/creativemode-openapi.json
consequence_counts:
  read: 1
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CreativeMode Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'CreativeMode exposes 9 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CreativeMode
provider_slug: creativemode
slug: creativemode-agentic-access
source_filename: creativemode-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: generated\nsource: openapi/creativemode-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 1\n    acting: 8\n  by_consequence:\n    read: 1\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_handler_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /generate/mob\n  method: post\n  operationId: generate_mob_handler_generate_mob_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate/item\n  method: post\n  operationId: generate_item_handler_generate_item_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate/structure\n  method: post\n  operationId: generate_structure_handler_generate_structure_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate/full-mod\n  method: post\n  operationId: generate_full_mod_handler_generate_full_mod_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate/bedrock/structure\n  method: post\n  operationId: generate_bedrock_structure_handler_generate_bedrock_structure_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate/bedrock/mob\n  method: post\n  operationId: generate_bedrock_mob_handler_generate_bedrock_mob_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /generate/bedrock/item\n  method: post\n  operationId: generate_bedrock_item_handler_generate_bedrock_item_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate/bedrock/full-mod\n  method: post\n  operationId: generate_bedrock_full_mod_handler_generate_bedrock_full_mod_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/creativemode/agentic-access/creativemode-agentic-access.yml
summary_line: 9 operations · 8 acting
tags:
- Company
- Minecraft
- Modding
- No-Code
- Community
---
