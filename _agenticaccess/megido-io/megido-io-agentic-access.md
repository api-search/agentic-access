---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 13
api_specs:
- filename: megido-io-domains-and-profiles-api-openapi.yml
  format: yaml
  label: Megido Domains and profiles API
  slug: megido-io-domains-and-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megido-io/openapi/megido-io-domains-and-profiles-api-openapi.yml
- filename: megido-io-keys-api-openapi.yml
  format: yaml
  label: Megido Keys API
  slug: megido-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megido-io/openapi/megido-io-keys-api-openapi.yml
- filename: megido-io-niches-and-projects-api-openapi.yml
  format: yaml
  label: Megido Niches and projects API
  slug: megido-io-niches-and-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megido-io/openapi/megido-io-niches-and-projects-api-openapi.yml
- filename: megido-io-service-api-openapi.yml
  format: yaml
  label: Megido Service API
  slug: megido-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megido-io/openapi/megido-io-service-api-openapi.yml
- filename: megido-io-tasks-api-openapi.yml
  format: yaml
  label: Megido Tasks API
  slug: megido-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megido-io/openapi/megido-io-tasks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 13
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Megido Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tools/send_feedback
operation_count: 21
overview: 'Megido exposes 21 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 7 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Megido
provider_slug: megido-io
slug: megido-io-agentic-access
source_filename: megido-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: generated\nsource: openapi/megido-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 13\n    acting: 8\n  by_consequence:\n    read: 13\n    write: 7\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/tools\n  method: get\n  operationId: list_tools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/capabilities\n  method: post\n  operationId: capabilities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/usage\n  method: post\n  operationId: usage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/guide\n  method: post\n  operationId: guide\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/send_feedback\n  method: post\n  operationId: send_feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/search_cohorts\n  method: post\n  operationId: search_cohorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/get_cohort\n  method: post\n  operationId: get_cohort\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/search_projects\n  method: post\n  operationId: search_projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/get_project_card\n  method: post\n  operationId: get_project_card\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/lookup_domain\n  method: post\n  operationId: lookup_domain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/reveal_project\n  method: post\n  operationId: reveal_project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/get_audience\n  method: post\n  operationId: get_audience\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/get_channels\n  method: post\n  operationId: get_channels\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/get_keywords\n  method: post\n  operationId: get_keywords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/list_agents\n  method: post\n  operationId: list_agents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/create_task\n  method: post\n  operationId: create_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/get_task\n  method: post\n  operationId: get_task\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/list_tasks\n  method: post\n  operationId: list_tasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/update_task\n  method: post\n  operationId: update_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/request\n  method: post\n  operationId: request_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/keys/token\n  method: post\n  operationId: get_requested_key\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/megido-io/agentic-access/megido-io-agentic-access.yml
summary_line: 21 operations · 8 acting
tags:
- Market Research
- Artificial Intelligence
- Data
- Revenue
---
