---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 11
api_specs:
- filename: gmaps-dev-attributions-api-openapi.yml
  format: yaml
  label: gmaps.dev Attributions API
  slug: gmaps-dev-attributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmaps-dev/openapi/gmaps-dev-attributions-api-openapi.yml
- filename: gmaps-dev-collections-api-openapi.yml
  format: yaml
  label: gmaps.dev Collections API
  slug: gmaps-dev-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmaps-dev/openapi/gmaps-dev-collections-api-openapi.yml
- filename: gmaps-dev-coverage-api-openapi.yml
  format: yaml
  label: gmaps.dev Coverage API
  slug: gmaps-dev-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmaps-dev/openapi/gmaps-dev-coverage-api-openapi.yml
- filename: gmaps-dev-exports-api-openapi.yml
  format: yaml
  label: gmaps.dev Exports API
  slug: gmaps-dev-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmaps-dev/openapi/gmaps-dev-exports-api-openapi.yml
- filename: gmaps-dev-places-api-openapi.yml
  format: yaml
  label: gmaps.dev Places API
  slug: gmaps-dev-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmaps-dev/openapi/gmaps-dev-places-api-openapi.yml
- filename: gmaps-dev-usage-api-openapi.yml
  format: yaml
  label: gmaps.dev Usage API
  slug: gmaps-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmaps-dev/openapi/gmaps-dev-usage-api-openapi.yml
- filename: gmaps-dev-webhooks-api-openapi.yml
  format: yaml
  label: gmaps.dev Webhooks API
  slug: gmaps-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmaps-dev/openapi/gmaps-dev-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 11
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: gmaps.dev Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/{id}/test
operation_count: 19
overview: 'gmaps.dev exposes 19 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 7 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: gmaps.dev
provider_slug: gmaps-dev
slug: gmaps-dev-agentic-access
source_filename: gmaps-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/gmaps-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 11\n    acting: 8\n  by_consequence:\n    read: 11\n    write: 7\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /attributions\n  method: get\n  operationId: get_attributions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /places/search\n  method: post\n  operationId: search_places\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /places/{place}\n\
  \  method: get\n  operationId: get_place\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections\n  method: post\n  operationId: create_collection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collections\n  method: get\n  operationId: list_collections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{id}\n  method: get\n  operationId: get_collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{id}\n\
  \  method: delete\n  operationId: cancel_collection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collections/{id}/places\n  method: get\n  operationId: list_collection_places\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/quote\n  method: post\n  operationId: quote_collection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exports\n  method: post\n  operationId: create_export\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exports/{id}\n  method: get\n  operationId: get_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coverage\n  method: post\n  operationId: get_coverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: get_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: create_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  operationId: list_webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}\n  method: post\n  operationId: update_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  operationId: delete_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/test\n  method: post\n  operationId: test_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/deliveries\n  method: get\n  operationId: list_webhook_deliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gmaps-dev/agentic-access/gmaps-dev-agentic-access.yml
summary_line: 19 operations · 8 acting
tags:
- Leads
- Location Data
- Business-API
- Google-Maps-Data
- AI Agents
---
