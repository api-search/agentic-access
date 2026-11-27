---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 5
api_specs:
- filename: warner-bros-discovery-assets-api-openapi.yml
  format: yaml
  label: Warner Bros. Discovery Assets API
  slug: warner-bros-discovery-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warner-bros-discovery/openapi/warner-bros-discovery-assets-api-openapi.yml
- filename: warner-bros-discovery-deliveries-api-openapi.yml
  format: yaml
  label: Warner Bros. Discovery Deliveries API
  slug: warner-bros-discovery-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warner-bros-discovery/openapi/warner-bros-discovery-deliveries-api-openapi.yml
- filename: warner-bros-discovery-metadata-api-openapi.yml
  format: yaml
  label: Warner Bros. Discovery Metadata API
  slug: warner-bros-discovery-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warner-bros-discovery/openapi/warner-bros-discovery-metadata-api-openapi.yml
- filename: warner-bros-discovery-status-api-openapi.yml
  format: yaml
  label: Warner Bros. Discovery Status API
  slug: warner-bros-discovery-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warner-bros-discovery/openapi/warner-bros-discovery-status-api-openapi.yml
consequence_counts:
  read: 5
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Warner Bros. Discovery Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Warner Bros. Discovery exposes 7 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Warner Bros. Discovery
provider_slug: warner-bros-discovery
slug: warner-bros-discovery-agentic-access
source_filename: warner-bros-discovery-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/warner-bros-discovery-assets-api-openapi.yml, openapi/warner-bros-discovery-deliveries-api-openapi.yml,\n  openapi/warner-bros-discovery-metadata-api-openapi.yml, openapi/warner-bros-discovery-status-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 5\n    acting: 2\n  by_consequence:\n    read: 5\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/assets\n  method: get\n  operationId: listAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - content:read\n- path: /v1/deliveries\n  method: get\n\
  \  operationId: listDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - content:read\n- path: /v1/deliveries\n  method: post\n  operationId: createDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - content:read\n- path: /v1/deliveries/{deliveryId}\n  method: get\n  operationId: getDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - content:read\n- path: /v1/metadata\n  method: post\n  operationId: submitMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - content:read\n- path: /v1/metadata/validate\n  method: post\n  operationId: validateMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - content:read\n- path: /v1/deliveries/{deliveryId}/status\n  method: get\n  operationId: getDeliveryStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - content:read\n"
source_yaml_url: https://artifacts.apis.io/warner-bros-discovery/agentic-access/warner-bros-discovery-agentic-access.yml
summary_line: 7 operations · 2 acting
tags:
- Entertainment
- Media
- Streaming
- Content
- Television
- Film
---
