---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 7
api_specs:
- filename: humanitycommons-org-health-api-openapi.yml
  format: yaml
  label: Humanity Commons Health API
  slug: humanitycommons-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanitycommons-org/openapi/humanitycommons-org-health-api-openapi.yml
- filename: humanitycommons-org-mcp-api-openapi.yml
  format: yaml
  label: Humanity Commons MCP API
  slug: humanitycommons-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanitycommons-org/openapi/humanitycommons-org-mcp-api-openapi.yml
- filename: humanitycommons-org-peers-api-openapi.yml
  format: yaml
  label: Humanity Commons Peers API
  slug: humanitycommons-org-peers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanitycommons-org/openapi/humanitycommons-org-peers-api-openapi.yml
- filename: humanitycommons-org-records-api-openapi.yml
  format: yaml
  label: Humanity Commons Records API
  slug: humanitycommons-org-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanitycommons-org/openapi/humanitycommons-org-records-api-openapi.yml
- filename: humanitycommons-org-well-known-api-openapi.yml
  format: yaml
  label: Humanity Commons .well Known API
  slug: humanitycommons-org-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanitycommons-org/openapi/humanitycommons-org-well-known-api-openapi.yml
consequence_counts:
  read: 7
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Humanity Commons Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Humanity Commons exposes 10 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Humanity Commons
provider_slug: humanitycommons-org
slug: humanitycommons-org-agentic-access
source_filename: humanitycommons-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/humanitycommons-org-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 7\n    acting: 3\n  by_consequence:\n    read: 7\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /.well-known/humanity-commons.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/records\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/records\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/records/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/records/{id}/verify\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/records/{id}/critique\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/peers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/humanitycommons-org/agentic-access/humanitycommons-org-agentic-access.yml
summary_line: 10 operations · 3 acting
tags:
- Knowledge
- Open Source
- Federation
- Artificial Intelligence
- Community
---
