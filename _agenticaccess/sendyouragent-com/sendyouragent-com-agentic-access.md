---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 6
api_specs:
- filename: sendyouragent-com-agent-catalog-json-api-openapi.yml
  format: yaml
  label: Send Your Agent Agent Catalog.json API
  slug: sendyouragent-com-agent-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendyouragent-com/openapi/sendyouragent-com-agent-catalog-json-api-openapi.yml
- filename: sendyouragent-com-agentverse-api-openapi.yml
  format: yaml
  label: Send Your Agent Agentverse API
  slug: sendyouragent-com-agentverse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendyouragent-com/openapi/sendyouragent-com-agentverse-api-openapi.yml
- filename: sendyouragent-com-catalog-api-openapi.yml
  format: yaml
  label: Send Your Agent Catalog API
  slug: sendyouragent-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendyouragent-com/openapi/sendyouragent-com-catalog-api-openapi.yml
- filename: sendyouragent-com-health-api-openapi.yml
  format: yaml
  label: Send Your Agent Health API
  slug: sendyouragent-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendyouragent-com/openapi/sendyouragent-com-health-api-openapi.yml
- filename: sendyouragent-com-launch-watch-api-openapi.yml
  format: yaml
  label: Send Your Agent Launch Watch API
  slug: sendyouragent-com-launch-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendyouragent-com/openapi/sendyouragent-com-launch-watch-api-openapi.yml
- filename: sendyouragent-com-mcp-api-openapi.yml
  format: yaml
  label: Send Your Agent MCP API
  slug: sendyouragent-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendyouragent-com/openapi/sendyouragent-com-mcp-api-openapi.yml
- filename: sendyouragent-com-prompts-api-openapi.yml
  format: yaml
  label: Send Your Agent Prompts API
  slug: sendyouragent-com-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendyouragent-com/openapi/sendyouragent-com-prompts-api-openapi.yml
- filename: sendyouragent-com-sample-report-api-openapi.yml
  format: yaml
  label: Send Your Agent Sample Report API
  slug: sendyouragent-com-sample-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendyouragent-com/openapi/sendyouragent-com-sample-report-api-openapi.yml
- filename: sendyouragent-com-scan-api-openapi.yml
  format: yaml
  label: Send Your Agent Scan API
  slug: sendyouragent-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendyouragent-com/openapi/sendyouragent-com-scan-api-openapi.yml
consequence_counts:
  physical: 2
  read: 6
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Send Your Agent Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agentverse/chat
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp
operation_count: 10
overview: 'Send Your Agent exposes 10 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 2 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Send Your Agent
provider_slug: sendyouragent-com
slug: sendyouragent-com-agentic-access
source_filename: sendyouragent-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/sendyouragent-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 6\n    acting: 4\n  by_consequence:\n    read: 6\n    physical: 2\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /agentverse/status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agentverse/chat\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-catalog.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/scan\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/launch-watch\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sample-report\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prompts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sendyouragent-com/agentic-access/sendyouragent-com-agentic-access.yml
summary_line: 10 operations · 4 acting
tags:
- Artificial Intelligence
- Web
- Automation
- Software-as-a-Service
- E-Commerce
---
