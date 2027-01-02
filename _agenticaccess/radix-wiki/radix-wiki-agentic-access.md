---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 8
api_specs:
- filename: radix-wiki-auth-api-openapi.yml
  format: yaml
  label: Radix Wiki Auth API
  slug: radix-wiki-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radix-wiki/openapi/radix-wiki-auth-api-openapi.yml
- filename: radix-wiki-comments-api-openapi.yml
  format: yaml
  label: Radix Wiki Comments API
  slug: radix-wiki-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radix-wiki/openapi/radix-wiki-comments-api-openapi.yml
- filename: radix-wiki-leaderboard-api-openapi.yml
  format: yaml
  label: Radix Wiki Leaderboard API
  slug: radix-wiki-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radix-wiki/openapi/radix-wiki-leaderboard-api-openapi.yml
- filename: radix-wiki-llms-txt-api-openapi.yml
  format: yaml
  label: Radix Wiki Llms.txt API
  slug: radix-wiki-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radix-wiki/openapi/radix-wiki-llms-txt-api-openapi.yml
- filename: radix-wiki-mcp-api-openapi.yml
  format: yaml
  label: Radix Wiki MCP API
  slug: radix-wiki-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radix-wiki/openapi/radix-wiki-mcp-api-openapi.yml
- filename: radix-wiki-upload-api-openapi.yml
  format: yaml
  label: Radix Wiki Upload API
  slug: radix-wiki-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radix-wiki/openapi/radix-wiki-upload-api-openapi.yml
- filename: radix-wiki-users-api-openapi.yml
  format: yaml
  label: Radix Wiki Users API
  slug: radix-wiki-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radix-wiki/openapi/radix-wiki-users-api-openapi.yml
- filename: radix-wiki-wiki-api-openapi.yml
  format: yaml
  label: Radix Wiki Wiki API
  slug: radix-wiki-wiki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radix-wiki/openapi/radix-wiki-wiki-api-openapi.yml
consequence_counts:
  read: 8
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Radix Wiki Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Radix Wiki exposes 16 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Radix Wiki
provider_slug: radix-wiki
slug: radix-wiki-agentic-access
source_filename: radix-wiki-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/radix-wiki-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 8\n    acting: 8\n  by_consequence:\n    read: 8\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/auth/challenge\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/wiki\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/wiki\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/wiki/{path}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/wiki/{path}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /api/wiki/{path}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/wiki/{path}/history\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/wiki/{path}/history\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/upload\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/comments\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/comments\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/leaderboard\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/users/{id}/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/radix-wiki/agentic-access/radix-wiki-agentic-access.yml
summary_line: 16 operations · 8 acting
tags:
- Blockchain
- Decentralized Finance
- Developer Documentation
- Community
- Radix
---
