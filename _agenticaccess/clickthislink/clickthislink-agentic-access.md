---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 5
api_specs:
- filename: clickthislink-badge-api-openapi.yml
  format: yaml
  label: ClickThisLink Badge API
  slug: clickthislink-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickthislink/openapi/clickthislink-badge-api-openapi.yml
- filename: clickthislink-badge-svg-api-openapi.yml
  format: yaml
  label: ClickThisLink Badge.svg API
  slug: clickthislink-badge-svg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickthislink/openapi/clickthislink-badge-svg-api-openapi.yml
- filename: clickthislink-check-api-openapi.yml
  format: yaml
  label: ClickThisLink Check API
  slug: clickthislink-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickthislink/openapi/clickthislink-check-api-openapi.yml
- filename: clickthislink-share-png-api-openapi.yml
  format: yaml
  label: ClickThisLink Share.png API
  slug: clickthislink-share-png-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickthislink/openapi/clickthislink-share-png-api-openapi.yml
- filename: clickthislink-share-svg-api-openapi.yml
  format: yaml
  label: ClickThisLink Share.svg API
  slug: clickthislink-share-svg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickthislink/openapi/clickthislink-share-svg-api-openapi.yml
- filename: clickthislink-opt-out-api-openapi.yml
  format: yaml
  label: ClickThisLink opt Out API
  slug: clickthislink-opt-out-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickthislink/openapi/clickthislink-opt-out-api-openapi.yml
consequence_counts:
  read: 5
  safety-critical: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: ClickThisLink Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/optout/token
operation_count: 7
overview: 'ClickThisLink exposes 7 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 1 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ClickThisLink
provider_slug: clickthislink
slug: clickthislink-agentic-access
source_filename: clickthislink-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/clickthislink-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 5\n    acting: 2\n  by_consequence:\n    read: 5\n    safety-critical: 1\n    write: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /badge.svg\n  method: get\n  operationId: getScoreBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /share.png\n  method: get\n  operationId: getShareImagePng\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /share.svg\n\
  \  method: get\n  operationId: getShareImageSvg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/optout/token\n  method: post\n  operationId: getOptoutToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/optout/verify\n  method: post\n  operationId: verifyOptout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /badge/{domain}.svg\n  method: get\n  operationId: getDomainBadge\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/check\n  method: get\n  operationId: checkWebsite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/clickthislink/agentic-access/clickthislink-agentic-access.yml
summary_line: 7 operations · 2 acting · 1 human-in-the-loop
tags:
- Company
- SEO
- Artificial Intelligence
- Visibility
- Generative Engine Optimization
- Answer Engine Optimization
---
