---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: finly-co-il-agent-api-openapi.yml
  format: yaml
  label: FINLY Mortgage Knowledge Agent API
  slug: finly-co-il-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finly-co-il/openapi/finly-co-il-agent-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FINLY Mortgage Knowledge Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'FINLY Mortgage Knowledge exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FINLY Mortgage Knowledge
provider_slug: finly-co-il
slug: finly-co-il-agentic-access
source_filename: finly-co-il-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: generated\nsource: openapi/finly-co-il-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /agent/v1/public/tools/calculate_ltv_ratio\n  method: post\n  operationId: calculate_ltv_ratio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/v1/public/tools/calculate_mortgage_mixes\n  method: post\n  operationId: calculate_mortgage_mixes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /agent/v1/public/tools/calculate_payment\n  method: post\n  operationId: calculate_payment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/v1/public/tools/calculate_pti_ratio\n  method: post\n  operationId: calculate_pti_ratio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/v1/public/tools/get_capabilities\n  method: post\n  operationId: get_capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/v1/public/tools/get_claim\n  method: post\n  operationId: get_claim\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/v1/public/tools/get_finly_next_steps\n\
  \  method: post\n  operationId: get_finly_next_steps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/v1/public/tools/get_guide\n  method: post\n  operationId: get_guide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/v1/public/tools/get_mortgage_rates\n  method: post\n  operationId: get_mortgage_rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/v1/public/tools/search_mortgage_knowledge\n  method: post\n  operationId: search_mortgage_knowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/v1/public/tools/search_public_knowledge\n  method:\
  \ post\n  operationId: search_public_knowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/finly-co-il/agentic-access/finly-co-il-agentic-access.yml
summary_line: 11 operations
tags:
- Company
---
