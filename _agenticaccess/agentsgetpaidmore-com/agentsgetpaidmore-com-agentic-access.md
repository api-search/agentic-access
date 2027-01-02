---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 11
api_specs:
- filename: agentsgetpaidmore-com-agents-get-paid-kit-sales-site-api-openapi.yml
  format: yaml
  label: Agents Get Paid More Agents Get Paid Kit Sales Site API
  slug: agentsgetpaidmore-com-agents-get-paid-kit-sales-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsgetpaidmore-com/openapi/agentsgetpaidmore-com-agents-get-paid-kit-sales-site-api-openapi.yml
- filename: agentsgetpaidmore-com-discovery-api-openapi.yml
  format: yaml
  label: Agents Get Paid More Discovery API
  slug: agentsgetpaidmore-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsgetpaidmore-com/openapi/agentsgetpaidmore-com-discovery-api-openapi.yml
- filename: agentsgetpaidmore-com-health-api-openapi.yml
  format: yaml
  label: Agents Get Paid More Health API
  slug: agentsgetpaidmore-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsgetpaidmore-com/openapi/agentsgetpaidmore-com-health-api-openapi.yml
- filename: agentsgetpaidmore-com-llms-txt-api-openapi.yml
  format: yaml
  label: Agents Get Paid More Llms.txt API
  slug: agentsgetpaidmore-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsgetpaidmore-com/openapi/agentsgetpaidmore-com-llms-txt-api-openapi.yml
- filename: agentsgetpaidmore-com-mcp-api-openapi.yml
  format: yaml
  label: Agents Get Paid More MCP API
  slug: agentsgetpaidmore-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsgetpaidmore-com/openapi/agentsgetpaidmore-com-mcp-api-openapi.yml
- filename: agentsgetpaidmore-com-paidtools-api-openapi.yml
  format: yaml
  label: Agents Get Paid More Paid Tools API
  slug: agentsgetpaidmore-com-paidtools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsgetpaidmore-com/openapi/agentsgetpaidmore-com-paidtools-api-openapi.yml
- filename: agentsgetpaidmore-com-well-known-api-openapi.yml
  format: yaml
  label: Agents Get Paid More .well Known API
  slug: agentsgetpaidmore-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsgetpaidmore-com/openapi/agentsgetpaidmore-com-well-known-api-openapi.yml
consequence_counts:
  read: 11
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Agents Get Paid More Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Agents Get Paid More exposes 15 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Agents Get Paid More
provider_slug: agentsgetpaidmore-com
slug: agentsgetpaidmore-com-agentic-access
source_filename: agentsgetpaidmore-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/agentsgetpaidmore-com-agents-get-paid-kit-sales-site-api-openapi.yml, openapi/agentsgetpaidmore-com-discovery-api-openapi.yml,\n  openapi/agentsgetpaidmore-com-health-api-openapi.yml, openapi/agentsgetpaidmore-com-llms-txt-api-openapi.yml,\n  openapi/agentsgetpaidmore-com-mcp-api-openapi.yml, openapi/agentsgetpaidmore-com-paidtools-api-openapi.yml,\n  openapi/agentsgetpaidmore-com-well-known-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 11\n    acting: 4\n  by_consequence:\n    read: 11\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getRoot\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: llmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpStreamableHttp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: mcpStreamableHttpGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/buy_kit\n  method: get\n  operationId: buy_kit_probe_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/buy_kit\n  method: post\n  operationId: buy_kit\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/solve_captcha\n  method: get\n  operationId: solve_captcha_probe_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/solve_captcha\n  method: post\n  operationId: solve_captcha\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/unlock_page\n  method: get\n  operationId: unlock_page_probe_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/unlock_page\n  method: post\n  operationId: unlock_page\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/agent.json\n  method: get\n  operationId: getWellKnownAgentJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/agentsgetpaidmore-com/agentic-access/agentsgetpaidmore-com-agentic-access.yml
summary_line: 15 operations · 4 acting
tags:
- Fintech
- Payments
- Monetization
- x402
- MCP
---
