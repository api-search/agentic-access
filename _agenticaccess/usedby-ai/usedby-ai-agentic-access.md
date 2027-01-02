---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 8
api_specs:
- filename: usedby-ai-changes-api-openapi.yml
  format: yaml
  label: usedby.ai Changes API
  slug: usedby-ai-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-changes-api-openapi.yml
- filename: usedby-ai-companies-api-openapi.yml
  format: yaml
  label: usedby.ai Companies API
  slug: usedby-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-companies-api-openapi.yml
- filename: usedby-ai-compare-api-openapi.yml
  format: yaml
  label: usedby.ai Compare API
  slug: usedby-ai-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-compare-api-openapi.yml
- filename: usedby-ai-peers-api-openapi.yml
  format: yaml
  label: usedby.ai Peers API
  slug: usedby-ai-peers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-peers-api-openapi.yml
- filename: usedby-ai-shortlist-api-openapi.yml
  format: yaml
  label: usedby.ai Shortlist API
  slug: usedby-ai-shortlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-shortlist-api-openapi.yml
- filename: usedby-ai-tools-api-openapi.yml
  format: yaml
  label: usedby.ai Tools API
  slug: usedby-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-tools-api-openapi.yml
- filename: usedby-ai-usedby-api-api-openapi.yml
  format: yaml
  label: usedby.ai Usedby API
  slug: usedby-ai-usedby-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-usedby-api-api-openapi.yml
consequence_counts:
  read: 8
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: usedby.ai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'usedby.ai exposes 9 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: usedby.ai
provider_slug: usedby-ai
slug: usedby-ai-agentic-access
source_filename: usedby-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/usedby-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 8\n    acting: 1\n  by_consequence:\n    read: 8\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1\n  method: get\n  operationId: index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools\n  method: get\n  operationId: search_tools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/{tool}/customers\n  method: get\n  operationId:\
  \ who_uses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{company}/stack\n  method: get\n  operationId: company_stack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changes\n  method: get\n  operationId: recent_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare\n  method: get\n  operationId: compare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/peers\n  method: get\n  operationId: what_peers_use\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/v1/peers\n  method: post\n  operationId: what_peers_use_private\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/shortlist\n  method: get\n  operationId: shortlist_tools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/usedby-ai/agentic-access/usedby-ai-agentic-access.yml
summary_line: 9 operations · 1 acting
tags:
- Company
- Artificial Intelligence
- Data Platform
- Software-as-a-Service
- Analytics
---
