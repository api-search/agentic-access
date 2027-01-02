---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: reporters-io-account-api-openapi.yml
  format: yaml
  label: Reporters.io Account API
  slug: reporters-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reporters-io/openapi/reporters-io-account-api-openapi.yml
- filename: reporters-io-metadata-api-openapi.yml
  format: yaml
  label: Reporters.io Metadata API
  slug: reporters-io-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reporters-io/openapi/reporters-io-metadata-api-openapi.yml
- filename: reporters-io-outlets-api-openapi.yml
  format: yaml
  label: Reporters.io Outlets API
  slug: reporters-io-outlets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reporters-io/openapi/reporters-io-outlets-api-openapi.yml
- filename: reporters-io-reporters-api-openapi.yml
  format: yaml
  label: Reporters.io Reporters API
  slug: reporters-io-reporters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reporters-io/openapi/reporters-io-reporters-api-openapi.yml
consequence_counts:
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Reporters.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Reporters.io exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Reporters.io
provider_slug: reporters-io
slug: reporters-io-agentic-access
source_filename: reporters-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/reporters-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 9\n    acting: 2\n  by_consequence:\n    read: 9\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /account\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reporters/search\n  method: post\n  operationId: search_reporters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reporters/{reporter_id}\n  method:\
  \ get\n  operationId: get_reporter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reporters/{reporter_id}/articles\n  method: get\n  operationId: list_reporter_articles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reporters/{reporter_id}/contacts/reveal\n  method: post\n  operationId: reveal_reporter_contacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outlets/search\n  method: post\n  operationId: search_outlets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /outlets/{outlet_id}\n  method: get\n  operationId: get_outlet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outlets/{outlet_id}/reporters\n  method: get\n  operationId: list_outlet_reporters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outlets/{outlet_id}/articles\n  method: get\n  operationId: list_outlet_articles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outlets/{outlet_id}/contacts/reveal\n  method: post\n  operationId: reveal_outlet_contacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /metadata/search-filters\n  method: get\n  operationId: get_search_filters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/reporters-io/agentic-access/reporters-io-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Company
- Journalism
- Database
- MCP
---
