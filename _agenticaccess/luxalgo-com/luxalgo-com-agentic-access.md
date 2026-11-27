---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 15
api_specs:
- filename: luxalgo-com-library-api-openapi.yml
  format: yaml
  label: LuxAlgo Library API
  slug: luxalgo-com-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxalgo-com/openapi/luxalgo-com-library-api-openapi.yml
- filename: luxalgo-com-marketing-api-openapi.yml
  format: yaml
  label: LuxAlgo Marketing API
  slug: luxalgo-com-marketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxalgo-com/openapi/luxalgo-com-marketing-api-openapi.yml
- filename: luxalgo-com-payments-api-openapi.yml
  format: yaml
  label: LuxAlgo Payments API
  slug: luxalgo-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxalgo-com/openapi/luxalgo-com-payments-api-openapi.yml
- filename: luxalgo-com-propfirms-api-openapi.yml
  format: yaml
  label: LuxAlgo Propfirms API
  slug: luxalgo-com-propfirms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxalgo-com/openapi/luxalgo-com-propfirms-api-openapi.yml
- filename: luxalgo-com-vela-api-openapi.yml
  format: yaml
  label: LuxAlgo Vela API
  slug: luxalgo-com-vela-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxalgo-com/openapi/luxalgo-com-vela-api-openapi.yml
consequence_counts:
  read: 15
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LuxAlgo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'LuxAlgo exposes 16 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LuxAlgo
provider_slug: luxalgo-com
slug: luxalgo-com-agentic-access
source_filename: luxalgo-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/luxalgo-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 15\n    acting: 1\n  by_consequence:\n    read: 15\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/payments/plans\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/propfirms/list\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/propfirms/query\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/propfirms/challenges/query\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/propfirms/offers/query\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/propfirms/suggested-strategies\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/library/indicators/query\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/library/indicators/slugs\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/library/indicators/by-slug/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/marketing/sales/applicable\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/marketing/sales/upcoming\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/marketing/sales/coupon\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/marketing/banners/applicable\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/marketing/popups/applicable\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/marketing/notify\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/vela/desktop-release\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/luxalgo-com/agentic-access/luxalgo-com-agentic-access.yml
summary_line: 16 operations · 1 acting
tags:
- Trading
- Charting
- Finance
- Platform
- Vela
---
