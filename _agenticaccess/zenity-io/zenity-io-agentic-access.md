---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: zenity-io-well-known-api-openapi.yml
  format: yaml
  label: Zenity .well Known API
  slug: zenity-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenity-io/openapi/zenity-io-well-known-api-openapi.yml
- filename: zenity-io-health-api-openapi.yml
  format: yaml
  label: Zenity Health API
  slug: zenity-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenity-io/openapi/zenity-io-health-api-openapi.yml
- filename: zenity-io-markdown-api-openapi.yml
  format: yaml
  label: Zenity Markdown API
  slug: zenity-io-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenity-io/openapi/zenity-io-markdown-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Zenity Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Zenity exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Zenity
provider_slug: zenity-io
slug: zenity-io-agentic-access
source_filename: zenity-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/zenity-io-labs-openapi.yml, openapi/zenity-io-web-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/markdown\n  method: get\n  operationId: getHomepageMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/markdown/{path}\n  method: get\n  operationId: getPathMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n\
  \  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markdown\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/api-catalog\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/zenity-io/agentic-access/zenity-io-agentic-access.yml
summary_line: 6 operations
tags:
- Company
- AI Security
- AI Agents
- Governance
- Security
- Low-Code
- Copilot
---
