---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 25
api_specs:
- filename: sigchain-dev-ads-api-openapi.yml
  format: yaml
  label: SIGCHAIN Ads API
  slug: sigchain-dev-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-ads-api-openapi.yml
- filename: sigchain-dev-handshake-api-openapi.yml
  format: yaml
  label: SIGCHAIN Handshake API
  slug: sigchain-dev-handshake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-handshake-api-openapi.yml
- filename: sigchain-dev-llms-full-txt-api-openapi.yml
  format: yaml
  label: SIGCHAIN Llms Full.txt API
  slug: sigchain-dev-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-llms-full-txt-api-openapi.yml
- filename: sigchain-dev-llms-txt-api-openapi.yml
  format: yaml
  label: SIGCHAIN Llms.txt API
  slug: sigchain-dev-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-llms-txt-api-openapi.yml
- filename: sigchain-dev-mcp-api-openapi.yml
  format: yaml
  label: SIGCHAIN MCP API
  slug: sigchain-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-mcp-api-openapi.yml
- filename: sigchain-dev-openapi-json-api-openapi.yml
  format: yaml
  label: SIGCHAIN Openapi.json API
  slug: sigchain-dev-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-openapi-json-api-openapi.yml
- filename: sigchain-dev-outages-api-openapi.yml
  format: yaml
  label: SIGCHAIN Outages API
  slug: sigchain-dev-outages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-outages-api-openapi.yml
- filename: sigchain-dev-outages-json-api-openapi.yml
  format: yaml
  label: SIGCHAIN Outages.json API
  slug: sigchain-dev-outages-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-outages-json-api-openapi.yml
- filename: sigchain-dev-seek-api-openapi.yml
  format: yaml
  label: SIGCHAIN Seek API
  slug: sigchain-dev-seek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-seek-api-openapi.yml
- filename: sigchain-dev-sigfeed-api-openapi.yml
  format: yaml
  label: SIGCHAIN Sigfeed API
  slug: sigchain-dev-sigfeed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-sigfeed-api-openapi.yml
- filename: sigchain-dev-well-known-api-openapi.yml
  format: yaml
  label: SIGCHAIN .well Known API
  slug: sigchain-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-well-known-api-openapi.yml
consequence_counts:
  physical: 2
  read: 25
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SIGCHAIN Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /ads/buy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /ads/settle
operation_count: 32
overview: 'SIGCHAIN exposes 32 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 5 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SIGCHAIN
provider_slug: sigchain-dev
slug: sigchain-dev-agentic-access
source_filename: sigchain-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/sigchain-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 25\n    acting: 7\n  by_consequence:\n    read: 25\n    write: 5\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /seek\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seek\n  method: post\n  operationId: searchPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seek/report\n  method: get\n  operationId:\
  \ trustReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seek/watch\n  method: get\n  operationId: watchlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outages.json\n  method: get\n  operationId: outageStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outages\n  method: get\n  operationId: outagePage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /handshake\n  method: get\n  operationId: handshakeGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /handshake\n  method: post\n  operationId: handshakePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sigfeed\n  method: get\n  operationId: sigfeedStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seek/field\n  method: get\n  operationId: fieldStatus\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seek/stats\n  method: get\n  operationId: publicStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seek/contribute\n  method: get\n  operationId: contributeSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seek/contribute\n  method: post\n  operationId: contribute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /seek/credits\n  method: get\n  operationId: creditsBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seek/credits\n  method: post\n  operationId: creditsRedeem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ads/rates\n  method: get\n  operationId: adRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ads/quote\n  method: get\n  operationId: adQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ads/buy\n  method: post\n  operationId: adBuy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ads/settle\n  method: post\n  operationId: adSettle\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ads/booking\n  method: get\n  operationId: adBooking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ads/booking\n  method: post\n  operationId: adManage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /llms.txt\n  method: get\n  operationId: llmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: llmsFullTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: agentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /.well-known/x402\n  method: get\n  operationId: x402Index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: mcpServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  operationId: mcpPointer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ai-catalog.json\n  method: get\n  operationId: aiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ai-plugin.json\n  method: get\n  operationId: aiPlugin\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agents.json\n  method: get\n  operationId: agentsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sigchain-dev/agentic-access/sigchain-dev-agentic-access.yml
summary_line: 32 operations · 7 acting
tags:
- Company
- Agents
- MCP
- A2A
- x402
- Monitoring
- Outages
- Reputation
- Search
- Payments
---
