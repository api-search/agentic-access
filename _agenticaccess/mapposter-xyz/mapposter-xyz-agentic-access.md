---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: mapposter-xyz-checkout-api-openapi.yml
  format: yaml
  label: MapPoster Checkout API
  slug: mapposter-xyz-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapposter-xyz/openapi/mapposter-xyz-checkout-api-openapi.yml
- filename: mapposter-xyz-health-api-openapi.yml
  format: yaml
  label: MapPoster Health API
  slug: mapposter-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapposter-xyz/openapi/mapposter-xyz-health-api-openapi.yml
- filename: mapposter-xyz-key-api-openapi.yml
  format: yaml
  label: MapPoster Key API
  slug: mapposter-xyz-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapposter-xyz/openapi/mapposter-xyz-key-api-openapi.yml
- filename: mapposter-xyz-keys-api-openapi.yml
  format: yaml
  label: MapPoster Keys API
  slug: mapposter-xyz-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapposter-xyz/openapi/mapposter-xyz-keys-api-openapi.yml
- filename: mapposter-xyz-me-api-openapi.yml
  format: yaml
  label: MapPoster Me API
  slug: mapposter-xyz-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapposter-xyz/openapi/mapposter-xyz-me-api-openapi.yml
- filename: mapposter-xyz-render-api-openapi.yml
  format: yaml
  label: MapPoster Render API
  slug: mapposter-xyz-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapposter-xyz/openapi/mapposter-xyz-render-api-openapi.yml
- filename: mapposter-xyz-verify-api-openapi.yml
  format: yaml
  label: MapPoster Verify API
  slug: mapposter-xyz-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapposter-xyz/openapi/mapposter-xyz-verify-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MapPoster Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checkout
operation_count: 7
overview: 'MapPoster exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MapPoster
provider_slug: mapposter-xyz
slug: mapposter-xyz-agentic-access
source_filename: mapposter-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/mapposter-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 4\n    connected: 3\n  by_consequence:\n    write: 3\n    read: 3\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/render\n  method: post\n  operationId: renderPoster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/rotate\n  method: post\n  operationId: rotateKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify\n  method: post\n  operationId: verifyProvenance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkout\n  method: post\n  operationId: startCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/key\n  method: get\n  operationId: revealKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mapposter-xyz/agentic-access/mapposter-xyz-agentic-access.yml
summary_line: 7 operations · 4 acting
tags:
- Mapping
- Design
- E-Commerce
- AI Integration
- OpenStreetMap
---
