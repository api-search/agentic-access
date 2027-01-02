---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 16
api_specs:
- filename: blitzscout-io-callability-api-openapi.yml
  format: yaml
  label: Blitzscout Callability API
  slug: blitzscout-io-callability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitzscout-io/openapi/blitzscout-io-callability-api-openapi.yml
- filename: blitzscout-io-changes-api-openapi.yml
  format: yaml
  label: Blitzscout Changes API
  slug: blitzscout-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitzscout-io/openapi/blitzscout-io-changes-api-openapi.yml
- filename: blitzscout-io-demand-api-openapi.yml
  format: yaml
  label: Blitzscout Demand API
  slug: blitzscout-io-demand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitzscout-io/openapi/blitzscout-io-demand-api-openapi.yml
- filename: blitzscout-io-live-api-openapi.yml
  format: yaml
  label: Blitzscout Live API
  slug: blitzscout-io-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitzscout-io/openapi/blitzscout-io-live-api-openapi.yml
- filename: blitzscout-io-offers-api-openapi.yml
  format: yaml
  label: Blitzscout Offers API
  slug: blitzscout-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitzscout-io/openapi/blitzscout-io-offers-api-openapi.yml
- filename: blitzscout-io-platforms-api-openapi.yml
  format: yaml
  label: Blitzscout Platforms API
  slug: blitzscout-io-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitzscout-io/openapi/blitzscout-io-platforms-api-openapi.yml
- filename: blitzscout-io-servers-api-openapi.yml
  format: yaml
  label: Blitzscout Servers API
  slug: blitzscout-io-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitzscout-io/openapi/blitzscout-io-servers-api-openapi.yml
- filename: blitzscout-io-status-api-openapi.yml
  format: yaml
  label: Blitzscout Status API
  slug: blitzscout-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitzscout-io/openapi/blitzscout-io-status-api-openapi.yml
consequence_counts:
  read: 16
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Blitzscout Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Blitzscout exposes 17 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Blitzscout
provider_slug: blitzscout-io
slug: blitzscout-io-agentic-access
source_filename: blitzscout-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/blitzscout-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 16\n    acting: 1\n  by_consequence:\n    read: 16\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /servers\n  method: get\n  operationId: getServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{slug}\n  method: get\n  operationId: getServersBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{slug}/tools\n  method:\
  \ get\n  operationId: getServersBySlugTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{slug}/checks\n  method: get\n  operationId: getServersBySlugChecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{slug}/health\n  method: get\n  operationId: getServersBySlugHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{slug}/status\n  method: get\n  operationId: getServersBySlugStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live\n  method: get\n  operationId: getLive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{slug}/call\n  method: post\n  operationId: postServersBySlugCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{slug}/stats\n  method: get\n  operationId: getServersBySlugStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /offers\n  method: get\n  operationId: getOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /demand\n  method: get\n  operationId: getDemand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes\n  method: get\n  operationId: getChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{slug}/callability\n  method: get\n  operationId: getServersBySlugCallability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{slug}/callability/history\n  method: get\n  operationId: getServersBySlugCallabilityHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /callability\n\
  \  method: get\n  operationId: getCallability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platforms\n  method: get\n  operationId: getPlatforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/blitzscout-io/agentic-access/blitzscout-io-agentic-access.yml
summary_line: 17 operations · 1 acting
tags:
- Company
- MCP
- E-Commerce
- Agentic Commerce
- Directory
- Monitoring
- Availability
- AI Agents
---
