---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 6
api_specs:
- filename: angelscohq-com-aether-api-openapi.yml
  format: yaml
  label: ANGELS Aether API
  slug: angelscohq-com-aether-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-aether-api-openapi.yml
- filename: angelscohq-com-check-api-openapi.yml
  format: yaml
  label: ANGELS Check API
  slug: angelscohq-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-check-api-openapi.yml
- filename: angelscohq-com-find-api-openapi.yml
  format: yaml
  label: ANGELS Find API
  slug: angelscohq-com-find-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-find-api-openapi.yml
- filename: angelscohq-com-get-api-openapi.yml
  format: yaml
  label: ANGELS Get API
  slug: angelscohq-com-get-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-get-api-openapi.yml
- filename: angelscohq-com-mcp-api-openapi.yml
  format: yaml
  label: ANGELS MCP API
  slug: angelscohq-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-mcp-api-openapi.yml
- filename: angelscohq-com-negotiate-api-openapi.yml
  format: yaml
  label: ANGELS Negotiate API
  slug: angelscohq-com-negotiate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-negotiate-api-openapi.yml
- filename: angelscohq-com-offers-api-openapi.yml
  format: yaml
  label: ANGELS Offers API
  slug: angelscohq-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-offers-api-openapi.yml
- filename: angelscohq-com-quote-api-openapi.yml
  format: yaml
  label: ANGELS Quote API
  slug: angelscohq-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-quote-api-openapi.yml
- filename: angelscohq-com-search-api-openapi.yml
  format: yaml
  label: ANGELS Search API
  slug: angelscohq-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-search-api-openapi.yml
- filename: angelscohq-com-stats-api-openapi.yml
  format: yaml
  label: ANGELS Stats API
  slug: angelscohq-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-stats-api-openapi.yml
- filename: angelscohq-com-talk-api-openapi.yml
  format: yaml
  label: ANGELS Talk API
  slug: angelscohq-com-talk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-talk-api-openapi.yml
- filename: angelscohq-com-web-api-openapi.yml
  format: yaml
  label: ANGELS Web API
  slug: angelscohq-com-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-web-api-openapi.yml
- filename: angelscohq-com-x402-api-openapi.yml
  format: yaml
  label: ANGELS X402 API
  slug: angelscohq-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-x402-api-openapi.yml
consequence_counts:
  physical: 3
  read: 6
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ANGELS Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402/run/live-find
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402/run/machine-check
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402/run/verified-find
operation_count: 19
overview: 'ANGELS exposes 19 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 10 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ANGELS
provider_slug: angelscohq-com
slug: angelscohq-com-agentic-access
source_filename: angelscohq-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/angelscohq-com-aether-openapi.yml, openapi/angelscohq-com-agentify-openapi.yml,\n  openapi/angelscohq-com-services-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 6\n    acting: 13\n  by_consequence:\n    read: 6\n    write: 10\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/find\n  method: get\n  operationId: find\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/quote\n  method: post\n  operationId: quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/negotiate\n  method: post\n  operationId: negotiate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/talk\n  method: post\n  operationId: talk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/offers\n  method: get\n  operationId: offers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/run/live-find\n  method: post\n  operationId: run_live_find\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/run/machine-check\n  method: post\n  operationId: run_machine_check\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/run/verified-find\n  method: post\n  operationId: run_verified_find\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/get\n  method: get\n  operationId: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats\n  method: get\n  operationId: stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cleanpage/api/clean\n  method: get\n  operationId: cleanPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check\n  method: post\n  operationId: checkExact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /check/evaluate\n  method: post\n  operationId: evaluateDeliverable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /check/extract\n  method: post\n  operationId: extractStructure\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /aether/x402/run/live-find\n  method: post\n  operationId: aetherLiveFind\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /aether/x402/run/verified-find\n  method: post\n  operationId: aetherVerifiedFind\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /aether/x402/run/machine-check\n  method: post\n  operationId: aetherMachineCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/angelscohq-com/agentic-access/angelscohq-com-agentic-access.yml
summary_line: 19 operations · 13 acting
tags:
- Company
- AI Agents
- MCP
- A2A
- x402
- Agent Discovery
- Agentic Commerce
- Search
- Web Scraping
- Data Extraction
---
