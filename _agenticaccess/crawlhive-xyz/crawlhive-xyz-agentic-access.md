---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: crawlhive-xyz-dev-api-openapi.yml
  format: yaml
  label: CrawlHive Dev API
  slug: crawlhive-xyz-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlhive-xyz/openapi/crawlhive-xyz-dev-api-openapi.yml
- filename: crawlhive-xyz-operator-api-openapi.yml
  format: yaml
  label: CrawlHive Operator API
  slug: crawlhive-xyz-operator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlhive-xyz/openapi/crawlhive-xyz-operator-api-openapi.yml
- filename: crawlhive-xyz-token-api-openapi.yml
  format: yaml
  label: CrawlHive Token API
  slug: crawlhive-xyz-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlhive-xyz/openapi/crawlhive-xyz-token-api-openapi.yml
- filename: crawlhive-xyz-track-api-openapi.yml
  format: yaml
  label: CrawlHive Track API
  slug: crawlhive-xyz-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlhive-xyz/openapi/crawlhive-xyz-track-api-openapi.yml
- filename: crawlhive-xyz-wallet-api-openapi.yml
  format: yaml
  label: CrawlHive Wallet API
  slug: crawlhive-xyz-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlhive-xyz/openapi/crawlhive-xyz-wallet-api-openapi.yml
- filename: crawlhive-xyz-wallets-api-openapi.yml
  format: yaml
  label: CrawlHive Wallets API
  slug: crawlhive-xyz-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlhive-xyz/openapi/crawlhive-xyz-wallets-api-openapi.yml
consequence_counts:
  read: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CrawlHive Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'CrawlHive exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CrawlHive
provider_slug: crawlhive-xyz
slug: crawlhive-xyz-agentic-access
source_filename: crawlhive-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/crawlhive-xyz-brain-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 5\n    acting: 1\n  by_consequence:\n    read: 5\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /wallet/{address}\n  method: get\n  operationId: brainWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallets\n  method: post\n  operationId: brainWallets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/{address}\n  method: get\n  operationId: brainDev\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token/{address}\n  method: get\n  operationId: brainToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /operator/{id}\n  method: get\n  operationId: brainOperator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /track\n  method: get\n  operationId: brainTrack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/crawlhive-xyz/agentic-access/crawlhive-xyz-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Company
- Cryptocurrency
- Memecoin
- Solana
- Security Scanning
- Web3
- MCP
- x402
- Telegram Bot
- Blockchain
---
