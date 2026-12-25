---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 19
api_specs:
- filename: hunterkiller-io-public-api-openapi.yml
  format: yaml
  label: Hunter Killer Public API
  slug: public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-public-api-openapi.yml
- filename: hunterkiller-io-levels-api-openapi.yml
  format: yaml
  label: Hunter Killer Liquidation Levels API
  slug: levels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-levels-api-openapi.yml
- filename: hunterkiller-io-agents-api-openapi.yml
  format: yaml
  label: Hunter Killer Agents API
  slug: hunterkiller-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-agents-api-openapi.yml
- filename: hunterkiller-io-desk-read-api-openapi.yml
  format: yaml
  label: Hunter Killer Desk Read API
  slug: hunterkiller-io-desk-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-desk-read-api-openapi.yml
- filename: hunterkiller-io-feeds-api-openapi.yml
  format: yaml
  label: Hunter Killer Feeds API
  slug: hunterkiller-io-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-feeds-api-openapi.yml
- filename: hunterkiller-io-healthz-api-openapi.yml
  format: yaml
  label: Hunter Killer Healthz API
  slug: hunterkiller-io-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-healthz-api-openapi.yml
- filename: hunterkiller-io-proof-api-openapi.yml
  format: yaml
  label: Hunter Killer Proof API
  slug: hunterkiller-io-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-proof-api-openapi.yml
- filename: hunterkiller-io-receipts-json-api-openapi.yml
  format: yaml
  label: Hunter Killer Receipts.json API
  slug: hunterkiller-io-receipts-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-receipts-json-api-openapi.yml
- filename: hunterkiller-io-well-known-api-openapi.yml
  format: yaml
  label: Hunter Killer .well Known API
  slug: hunterkiller-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-well-known-api-openapi.yml
consequence_counts:
  read: 19
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hunter Killer Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'Hunter Killer exposes 22 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hunter Killer
provider_slug: hunterkiller-io
slug: hunterkiller-io-agentic-access
source_filename: hunterkiller-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/hunterkiller-io-levels-api-openapi.yml, openapi/hunterkiller-io-public-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 19\n    acting: 3\n  by_consequence:\n    read: 19\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/levels/{symbol}\n  method: get\n  operationId: getLevels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/levels\n  method: get\n  operationId: getLevelsBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/levels/symbols\n  method: get\n  operationId: getLevelsSymbols\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/levels/usage\n  method: get\n  operationId: getLevelsUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/liq_teaser\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/coin_teaser/{symbol}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/desk_read\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/desk_read/symbols\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proof/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proof/evidence\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proof/ledger.csv\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proof/anchors\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proof/feed_trust\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feeds/trust\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receipts.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/desk_read/watch\n  method: get\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/desk_read/webhooks\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/desk_read/webhooks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/desk_read/webhooks/{webhook_id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/keys/free\n  method: post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hunterkiller-io/agentic-access/hunterkiller-io-agentic-access.yml
summary_line: 22 operations · 3 acting
tags:
- Company
- Crypto
- Cryptocurrency
- Derivatives
- Liquidations
- Market Data
- Trading
- Analytics
- MCP
---
