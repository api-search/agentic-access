---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 7
api_specs:
- filename: qomvia-com-badge-api-openapi.yml
  format: yaml
  label: Qomvia Badge API
  slug: qomvia-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-badge-api-openapi.yml
- filename: qomvia-com-feed-xml-api-openapi.yml
  format: yaml
  label: Qomvia Feed.xml API
  slug: qomvia-com-feed-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-feed-xml-api-openapi.yml
- filename: qomvia-com-llms-txt-api-openapi.yml
  format: yaml
  label: Qomvia Llms.txt API
  slug: qomvia-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-llms-txt-api-openapi.yml
- filename: qomvia-com-market-api-openapi.yml
  format: yaml
  label: Qomvia Market API
  slug: qomvia-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-market-api-openapi.yml
- filename: qomvia-com-oembed-api-openapi.yml
  format: yaml
  label: Qomvia Oembed API
  slug: qomvia-com-oembed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-oembed-api-openapi.yml
- filename: qomvia-com-scan-api-openapi.yml
  format: yaml
  label: Qomvia Scan API
  slug: qomvia-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-scan-api-openapi.yml
- filename: qomvia-com-score-api-openapi.yml
  format: yaml
  label: Qomvia Score API
  slug: qomvia-com-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-score-api-openapi.yml
consequence_counts:
  physical: 3
  read: 7
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Qomvia Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/market/checkout_sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/market/checkout_sessions/{sessionId}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/market/checkout_sessions/{sessionId}/complete
operation_count: 13
overview: 'Qomvia exposes 13 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 3 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Qomvia
provider_slug: qomvia-com
slug: qomvia-com-agentic-access
source_filename: qomvia-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/qomvia-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 6\n    connected: 7\n  by_consequence:\n    write: 3\n    read: 7\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/scan\n  method: post\n  operationId: scanWebsite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/score/{slug}\n  method: get\n  operationId: getScore\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/badge/{slug}\n  method: get\n  operationId: getBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/oembed\n  method: get\n  operationId: getOembed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed.xml\n  method: get\n  operationId: getFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market/search\n  method: post\n  operationId: marketSearch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/market/offers/{offerId}\n  method: get\n  operationId: getMarketOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market/offers/{offerId}/extend\n  method: post\n  operationId: extendMarketOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/market/checkout_sessions\n  method: post\n  operationId: createMarketCheckoutSession\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/market/checkout_sessions/{sessionId}\n  method: get\n  operationId: getMarketCheckoutSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market/checkout_sessions/{sessionId}/complete\n  method: post\n  operationId: completeMarketCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/market/checkout_sessions/{sessionId}/cancel\n  method: post\n  operationId: cancelMarketCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/qomvia-com/agentic-access/qomvia-com-agentic-access.yml
summary_line: 13 operations · 6 acting
tags:
- Artificial Intelligence
- Commerce
- Agent Platform
- Monitoring
- Marketplace
---
