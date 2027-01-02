---
acting_count: 0
action_class_counts:
  connected: 26
api_specs:
- filename: swisswhaleintelligence-com-btc-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence BTC API
  slug: swisswhaleintelligence-com-btc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-btc-api-openapi.yml
- filename: swisswhaleintelligence-com-cross-chain-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence Cross Chain API
  slug: swisswhaleintelligence-com-cross-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-cross-chain-api-openapi.yml
- filename: swisswhaleintelligence-com-eth-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence ETH API
  slug: swisswhaleintelligence-com-eth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-eth-api-openapi.yml
- filename: swisswhaleintelligence-com-gold-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence Gold API
  slug: swisswhaleintelligence-com-gold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-gold-api-openapi.yml
- filename: swisswhaleintelligence-com-meta-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence Meta API
  slug: swisswhaleintelligence-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-meta-api-openapi.yml
- filename: swisswhaleintelligence-com-sol-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence SOL API
  slug: swisswhaleintelligence-com-sol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-sol-api-openapi.yml
- filename: swisswhaleintelligence-com-usdt-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence USDT API
  slug: swisswhaleintelligence-com-usdt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-usdt-api-openapi.yml
consequence_counts:
  read: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Swiss Whale Intelligence Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'Swiss Whale Intelligence exposes 26 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Swiss Whale Intelligence
provider_slug: swisswhaleintelligence-com
slug: swisswhaleintelligence-com-agentic-access
source_filename: swisswhaleintelligence-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/swisswhaleintelligence-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 26\n  by_consequence:\n    read: 26\n  human_in_the_loop_required: 0\noperations:\n- path: /address/{addr}\n  method: get\n  operationId: whaleAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /address/{addr}/lookup\n  method: get\n  operationId: whaleAddressLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entity/{chain}/{address}\n  method:\
  \ get\n  operationId: entityProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eth/address/{addr}\n  method: get\n  operationId: whaleEthAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eth/cluster/{cluster_id}\n  method: get\n  operationId: whaleEthCluster\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eth/whale/{txid}\n  method: get\n  operationId: whaleEthTx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eth/whales/recent\n  method: get\n  operationId: whaleEthRecent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gold/address/{addr}\n  method: get\n  operationId: whaleGoldAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gold/holders/top\n  method: get\n  operationId: whaleGoldHoldersTop\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gold/supply/events\n  method: get\n  operationId: whaleGoldSupply\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gold/whale/{txid}\n  method: get\n  operationId: whaleGoldTx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gold/whales/recent\n  method: get\n  operationId:\
  \ whaleGoldRecent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ping\n  method: get\n  operationId: ping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sentiment\n  method: get\n  operationId: sentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sol/address/{addr}\n  method: get\n  operationId: whaleSolAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sol/labels\n  method: get\n  operationId: whaleSolLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /sol/whale/{signature}\n  method: get\n  operationId: whaleSolTx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sol/whales/recent\n  method: get\n  operationId: whaleSolRecent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: platformStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usdt/address/{addr}\n  method: get\n  operationId: whaleUsdtAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usdt/treasury/events\n  method: get\n  operationId: whaleUsdtTreasury\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usdt/whale/{txid}\n  method: get\n  operationId: whaleUsdtTx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usdt/whales/recent\n  method: get\n  operationId: whaleUsdtRecent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /whale/{txid}\n  method: get\n  operationId: whaleTx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /whales/export.csv\n  method: get\n  operationId: whaleExportCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /whales/recent\n  method: get\n\
  \  operationId: whaleRecent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/swisswhaleintelligence-com/agentic-access/swisswhaleintelligence-com-agentic-access.yml
summary_line: 26 operations
tags:
- Company
- Cryptocurrency
- Analytics
- Onchain
- Dashboards
---
