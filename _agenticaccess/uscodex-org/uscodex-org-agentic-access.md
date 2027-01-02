---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: uscodex-org-llms-txt-api-openapi.yml
  format: yaml
  label: US Codex Llms.txt API
  slug: uscodex-org-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uscodex-org/openapi/uscodex-org-llms-txt-api-openapi.yml
- filename: uscodex-org-mcp-api-openapi.yml
  format: yaml
  label: US Codex MCP API
  slug: uscodex-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uscodex-org/openapi/uscodex-org-mcp-api-openapi.yml
- filename: uscodex-org-search-api-openapi.yml
  format: yaml
  label: US Codex Search API
  slug: uscodex-org-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uscodex-org/openapi/uscodex-org-search-api-openapi.yml
- filename: uscodex-org-up-api-openapi.yml
  format: yaml
  label: US Codex Up API
  slug: uscodex-org-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uscodex-org/openapi/uscodex-org-up-api-openapi.yml
- filename: uscodex-org-usc-api-openapi.yml
  format: yaml
  label: US Codex Usc API
  slug: uscodex-org-usc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uscodex-org/openapi/uscodex-org-usc-api-openapi.yml
- filename: uscodex-org-well-known-api-openapi.yml
  format: yaml
  label: US Codex .well Known API
  slug: uscodex-org-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uscodex-org/openapi/uscodex-org-well-known-api-openapi.yml
consequence_counts:
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: US Codex Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'US Codex exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: US Codex
provider_slug: uscodex-org
slug: uscodex-org-agentic-access
source_filename: uscodex-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/uscodex-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 9\n    acting: 2\n  by_consequence:\n    read: 9\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /.well-known/api-catalog\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usc/{title}/{key}\n  method: get\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usc/d/{from}/{to}/{title}/{number}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usc/releases\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/sse\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/messages\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /llms.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /up\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/uscodex-org/agentic-access/uscodex-org-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Legal
- Data
- Government
- Open Data
---
