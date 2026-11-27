---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 19
api_specs:
- filename: insidercable-com-feeds-api-openapi.yml
  format: yaml
  label: Insidercable Feeds API
  slug: insidercable-com-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insidercable-com/openapi/insidercable-com-feeds-api-openapi.yml
- filename: insidercable-com-mcp-api-openapi.yml
  format: yaml
  label: Insidercable MCP API
  slug: insidercable-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insidercable-com/openapi/insidercable-com-mcp-api-openapi.yml
- filename: insidercable-com-meta-api-openapi.yml
  format: yaml
  label: Insidercable Meta API
  slug: insidercable-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insidercable-com/openapi/insidercable-com-meta-api-openapi.yml
- filename: insidercable-com-x402-api-openapi.yml
  format: yaml
  label: Insidercable X402 API
  slug: insidercable-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insidercable-com/openapi/insidercable-com-x402-api-openapi.yml
consequence_counts:
  physical: 1
  read: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Insidercable Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp
operation_count: 20
overview: 'Insidercable exposes 20 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Insidercable
provider_slug: insidercable-com
slug: insidercable-com-agentic-access
source_filename: insidercable-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/insidercable-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 19\n    acting: 1\n  by_consequence:\n    read: 19\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /feed/congress_trades\n  method: get\n  operationId: free_congress_trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paid/feed/congress_trades\n  method: get\n  operationId: paid_congress_trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /feed/etf_flows\n  method: get\n  operationId: free_etf_flows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paid/feed/etf_flows\n  method: get\n  operationId: paid_etf_flows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed/insider_buys\n  method: get\n  operationId: free_insider_buys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paid/feed/insider_buys\n  method: get\n  operationId: paid_insider_buys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed/insider_sells\n  method: get\n  operationId: free_insider_sells\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paid/feed/insider_sells\n  method: get\n  operationId: paid_insider_sells\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed/launch_ledger\n  method: get\n  operationId: free_launch_ledger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paid/feed/launch_ledger\n  method: get\n  operationId: paid_launch_ledger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed/launch_wallets\n  method: get\n  operationId: free_launch_wallets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /paid/feed/launch_wallets\n  method: get\n  operationId: paid_launch_wallets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed/options_iv\n  method: get\n  operationId: free_options_iv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paid/feed/options_iv\n  method: get\n  operationId: paid_options_iv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feeds\n  method: get\n  operationId: feeds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /anchors\n  method: get\n  operationId: anchors\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402.json\n  method: get\n  operationId: x402_manifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: llms\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/insidercable-com/agentic-access/insidercable-com-agentic-access.yml
summary_line: 20 operations · 1 acting
tags:
- Company
- Finance
- Data Feed
- Artificial Intelligence
- Blockchain
---
