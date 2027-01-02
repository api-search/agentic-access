---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 1
api_specs:
- filename: whichagent-ai-registry-api-openapi.yml
  format: yaml
  label: WhichAgent Registry API
  slug: registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichagent-ai/openapi/whichagent-ai-registry-api-openapi.yml
- filename: whichagent-ai-agents-api-openapi.yml
  format: yaml
  label: WhichAgent Agents API
  slug: whichagent-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichagent-ai/openapi/whichagent-ai-agents-api-openapi.yml
- filename: whichagent-ai-categories-api-openapi.yml
  format: yaml
  label: WhichAgent Categories API
  slug: whichagent-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichagent-ai/openapi/whichagent-ai-categories-api-openapi.yml
consequence_counts:
  read: 1
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WhichAgent Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'WhichAgent exposes 12 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WhichAgent
provider_slug: whichagent-ai
slug: whichagent-ai-agentic-access
source_filename: whichagent-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/whichagent-ai-auto-services-api-openapi.yml, openapi/whichagent-ai-beauty-api-openapi.yml,\n  openapi/whichagent-ai-car-rental-api-openapi.yml, openapi/whichagent-ai-fitness-api-openapi.yml,\n  openapi/whichagent-ai-home-cleaning-api-openapi.yml, openapi/whichagent-ai-longevity-api-openapi.yml,\n  openapi/whichagent-ai-pet-services-api-openapi.yml, openapi/whichagent-ai-registry-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 11\n    connected: 1\n  by_consequence:\n    write: 11\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/categories/auto-services/{verb}\n  method: post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/categories/beauty/{verb}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/categories/car-rental/{verb}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/categories/fitness/{verb}\n  method: post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/categories/home-cleaning/{verb}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/categories/longevity/{verb}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/categories/pet-services/{verb}\n  method: post\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/register\n  method: post\n  operationId: register_agent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/registry/status\n  method: get\n  operationId: registry_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/registry/monitor\n  method: post\n  operationId: set_monitoring\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/registry/verify\n  method: post\n  operationId: verify_agent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/registry/sync\n  method: post\n  operationId: sync_agent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/whichagent-ai/agentic-access/whichagent-ai-agentic-access.yml
summary_line: 12 operations · 11 acting
tags:
- Company
- AI Agents
- Agent Registry
- MCP
- Local Business
- Directories
- Automotive
- Booking
---
