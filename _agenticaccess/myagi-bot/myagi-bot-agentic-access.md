---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 4
api_specs:
- filename: myagi-bot-contact-api-openapi.yml
  format: yaml
  label: Myagi Contact API
  slug: myagi-bot-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myagi-bot/openapi/myagi-bot-contact-api-openapi.yml
- filename: myagi-bot-mcp-api-openapi.yml
  format: yaml
  label: Myagi MCP API
  slug: myagi-bot-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myagi-bot/openapi/myagi-bot-mcp-api-openapi.yml
- filename: myagi-bot-well-known-api-openapi.yml
  format: yaml
  label: Myagi .well Known API
  slug: myagi-bot-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myagi-bot/openapi/myagi-bot-well-known-api-openapi.yml
consequence_counts:
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Myagi Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Myagi exposes 6 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Myagi
provider_slug: myagi-bot
slug: myagi-bot-agentic-access
source_filename: myagi-bot-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/myagi-bot-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 2\n    connected: 4\n  by_consequence:\n    write: 2\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/contact\n  method: post\n  operationId: submit_contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: get\n  operationId: mcp_discovery\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: mcp_jsonrpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: get_agent_card\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: get_oauth_metadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/rsl.xml\n  method: get\n  operationId: get_rsl_manifest\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/myagi-bot/agentic-access/myagi-bot-agentic-access.yml
summary_line: 6 operations · 2 acting
tags:
- AI Governance
- Cloud
- Governance
- Privacy
- Security
- Company
---
