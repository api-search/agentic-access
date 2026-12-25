---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: wular-ai-events-api-openapi.yml
  format: yaml
  label: Wular Events API
  slug: wular-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wular-ai/openapi/wular-ai-events-api-openapi.yml
- filename: wular-ai-me-api-openapi.yml
  format: yaml
  label: Wular Me API
  slug: wular-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wular-ai/openapi/wular-ai-me-api-openapi.yml
- filename: wular-ai-organizations-api-openapi.yml
  format: yaml
  label: Wular Organizations API
  slug: wular-ai-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wular-ai/openapi/wular-ai-organizations-api-openapi.yml
consequence_counts:
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Wular Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Wular exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Wular
provider_slug: wular-ai
slug: wular-ai-agentic-access
source_filename: wular-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/wular-ai-auth-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 5\n    acting: 4\n  by_consequence:\n    read: 5\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/me/organizations\n  method: get\n  operationId: listMyOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - organizations:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{orgId}/members/{userId}\n  method: get\n  operationId: getMemberRole\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{orgId}/users/{userId}\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{orgId}/users/{userId}\n  method: delete\n  operationId: removeUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/{orgId}/agents/{agentId}\n  method: get\n  operationId: getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events\n  method: post\n  operationId: addEvent\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/{orgId}/users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{orgId}/users/{userId}/block\n  method: post\n  operationId: blockUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/{orgId}/users/{userId}/unblock\n  method: post\n  operationId: unblockUser\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/wular-ai/agentic-access/wular-ai-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Company
- Authentication
- OpenID Connect
- Identity
- AI Agents
- MCP
- Data Platform
- Self-Hosted
---
