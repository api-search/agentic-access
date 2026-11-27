---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 12
api_specs:
- filename: measuredsize-com-brand-size-api-openapi.yml
  format: yaml
  label: Measured Size Brand Size API
  slug: measuredsize-com-brand-size-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measuredsize-com/openapi/measuredsize-com-brand-size-api-openapi.yml
- filename: measuredsize-com-brands-api-openapi.yml
  format: yaml
  label: Measured Size Brands API
  slug: measuredsize-com-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measuredsize-com/openapi/measuredsize-com-brands-api-openapi.yml
- filename: measuredsize-com-size-api-openapi.yml
  format: yaml
  label: Measured Size Size API
  slug: measuredsize-com-size-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measuredsize-com/openapi/measuredsize-com-size-api-openapi.yml
- filename: measuredsize-com-translate-api-openapi.yml
  format: yaml
  label: Measured Size Translate API
  slug: measuredsize-com-translate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measuredsize-com/openapi/measuredsize-com-translate-api-openapi.yml
consequence_counts:
  read: 12
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Measured Size Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Measured Size exposes 14 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Measured Size
provider_slug: measuredsize-com
slug: measuredsize-com-agentic-access
source_filename: measuredsize-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/api.measuredsize-com-openapi.json, openapi/measuredsize-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 12\n    acting: 2\n  by_consequence:\n    read: 12\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/size\n  method: get\n  operationId: getSize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/size\n  method: post\n  operationId: getSizePost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/brand-size\n  method: get\n  operationId: getBrandSize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brand-size\n  method: post\n  operationId: getBrandSizePost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/translate\n  method: get\n  operationId: translateSize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/translate\n  method: post\n  operationId: translateSizePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brands\n\
  \  method: get\n  operationId: listBrands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/size\n  method: get\n  operationId: getSize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/size\n  method: post\n  operationId: getSizePost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brand-size\n  method: get\n  operationId: getBrandSize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brand-size\n  method: post\n  operationId: getBrandSizePost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /v1/translate\n  method: get\n  operationId: translateSize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/translate\n  method: post\n  operationId: translateSizePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brands\n  method: get\n  operationId: listBrands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/measuredsize-com/agentic-access/measuredsize-com-agentic-access.yml
summary_line: 14 operations · 2 acting
tags:
- Bra Size
- E-Commerce
- Privacy
- Chrome Extension
- iOS App
---
