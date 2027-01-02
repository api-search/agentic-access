---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 6
api_specs:
- filename: rye-dev-a2a-api-openapi.yml
  format: yaml
  label: Cameron Rye A2a API
  slug: rye-dev-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-a2a-api-openapi.yml
- filename: rye-dev-agent-observatory-api-openapi.yml
  format: yaml
  label: Cameron Rye Agent Observatory API
  slug: rye-dev-agent-observatory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-agent-observatory-api-openapi.yml
- filename: rye-dev-contact-api-openapi.yml
  format: yaml
  label: Cameron Rye Contact API
  slug: rye-dev-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-contact-api-openapi.yml
- filename: rye-dev-health-api-openapi.yml
  format: yaml
  label: Cameron Rye Health API
  slug: rye-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-health-api-openapi.yml
- filename: rye-dev-mcp-api-openapi.yml
  format: yaml
  label: Cameron Rye MCP API
  slug: rye-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-mcp-api-openapi.yml
- filename: rye-dev-mentions-api-openapi.yml
  format: yaml
  label: Cameron Rye Mentions API
  slug: rye-dev-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-mentions-api-openapi.yml
- filename: rye-dev-newsletter-api-openapi.yml
  format: yaml
  label: Cameron Rye Newsletter API
  slug: rye-dev-newsletter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-newsletter-api-openapi.yml
- filename: rye-dev-pulse-api-openapi.yml
  format: yaml
  label: Cameron Rye Pulse API
  slug: rye-dev-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-pulse-api-openapi.yml
- filename: rye-dev-reactions-api-openapi.yml
  format: yaml
  label: Cameron Rye Reactions API
  slug: rye-dev-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-reactions-api-openapi.yml
- filename: rye-dev-webmention-api-openapi.yml
  format: yaml
  label: Cameron Rye Webmention API
  slug: rye-dev-webmention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-webmention-api-openapi.yml
consequence_counts:
  read: 6
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Cameron Rye Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Cameron Rye exposes 11 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cameron Rye
provider_slug: rye-dev
slug: rye-dev-agentic-access
source_filename: rye-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rye-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 6\n    acting: 5\n  by_consequence:\n    read: 6\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/contact\n  method: post\n  operationId: submitContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/newsletter\n  method: post\n  operationId: subscribeNewsletter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reactions\n  method: get\n  operationId: getReactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mentions\n  method: get\n  operationId: getMentions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pulse\n  method: get\n  operationId: getPulse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent-observatory\n  method: get\n  operationId: getAgentObservatory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/webmention\n  method: post\n  operationId: receiveWebmention\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcpRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n\
  \  operationId: mcpSseStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a\n  method: post\n  operationId: a2aRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rye-dev/agentic-access/rye-dev-agentic-access.yml
summary_line: 11 operations · 5 acting
tags:
- Open Source
- MCP
- AI Agents
- TypeScript
- .NET
- Rust
---
