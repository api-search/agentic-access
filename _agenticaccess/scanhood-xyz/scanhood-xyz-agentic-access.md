---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 8
api_specs:
- filename: scanhood-xyz-bots-api-openapi.yml
  format: yaml
  label: ScanHood Bots API
  slug: scanhood-xyz-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-bots-api-openapi.yml
- filename: scanhood-xyz-bridge-quote-api-openapi.yml
  format: yaml
  label: ScanHood Bridge Quote API
  slug: scanhood-xyz-bridge-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-bridge-quote-api-openapi.yml
- filename: scanhood-xyz-launch-api-openapi.yml
  format: yaml
  label: ScanHood Launch API
  slug: scanhood-xyz-launch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-launch-api-openapi.yml
- filename: scanhood-xyz-mcp-api-openapi.yml
  format: yaml
  label: ScanHood MCP API
  slug: scanhood-xyz-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-mcp-api-openapi.yml
- filename: scanhood-xyz-ohlcv-api-openapi.yml
  format: yaml
  label: ScanHood Ohlcv API
  slug: scanhood-xyz-ohlcv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-ohlcv-api-openapi.yml
- filename: scanhood-xyz-quote-api-openapi.yml
  format: yaml
  label: ScanHood Quote API
  slug: scanhood-xyz-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-quote-api-openapi.yml
- filename: scanhood-xyz-scan-api-openapi.yml
  format: yaml
  label: ScanHood Scan API
  slug: scanhood-xyz-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-scan-api-openapi.yml
- filename: scanhood-xyz-search-api-openapi.yml
  format: yaml
  label: ScanHood Search API
  slug: scanhood-xyz-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-search-api-openapi.yml
- filename: scanhood-xyz-stockback-api-openapi.yml
  format: yaml
  label: ScanHood Stockback API
  slug: scanhood-xyz-stockback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-stockback-api-openapi.yml
consequence_counts:
  read: 8
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ScanHood Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'ScanHood exposes 10 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ScanHood
provider_slug: scanhood-xyz
slug: scanhood-xyz-agentic-access
source_filename: scanhood-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/scanhood-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 8\n    acting: 2\n  by_consequence:\n    read: 8\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/scan\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/quote\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ohlcv\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/launch\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/bots/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/bridge-quote\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stockback/deck\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stockback/vault\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/scanhood-xyz/agentic-access/scanhood-xyz-agentic-access.yml
summary_line: 10 operations · 2 acting
tags:
- Honeypot Checker
- Rug Scanner
- Token Screener
- Launchpad
---
