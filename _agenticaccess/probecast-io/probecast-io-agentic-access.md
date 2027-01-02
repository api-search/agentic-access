---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 6
api_specs:
- filename: probecast-io-catalog-api-openapi.yml
  format: yaml
  label: Probecast Catalog API
  slug: probecast-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-catalog-api-openapi.yml
- filename: probecast-io-clients-api-openapi.yml
  format: yaml
  label: Probecast Clients API
  slug: probecast-io-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-clients-api-openapi.yml
- filename: probecast-io-heartbeats-api-openapi.yml
  format: yaml
  label: Probecast Heartbeats API
  slug: probecast-io-heartbeats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-heartbeats-api-openapi.yml
- filename: probecast-io-incidents-api-openapi.yml
  format: yaml
  label: Probecast Incidents API
  slug: probecast-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-incidents-api-openapi.yml
- filename: probecast-io-me-api-openapi.yml
  format: yaml
  label: Probecast Me API
  slug: probecast-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-me-api-openapi.yml
- filename: probecast-io-monitors-api-openapi.yml
  format: yaml
  label: Probecast Monitors API
  slug: probecast-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-monitors-api-openapi.yml
- filename: probecast-io-signup-api-openapi.yml
  format: yaml
  label: Probecast Signup API
  slug: probecast-io-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-signup-api-openapi.yml
- filename: probecast-io-status-api-openapi.yml
  format: yaml
  label: Probecast Status API
  slug: probecast-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-status-api-openapi.yml
consequence_counts:
  read: 6
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Probecast Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Probecast exposes 11 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Probecast
provider_slug: probecast-io
slug: probecast-io-agentic-access
source_filename: probecast-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/probecast-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 5\n    connected: 6\n  by_consequence:\n    write: 5\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /signup\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signup/status\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /catalog\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /incidents\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /heartbeats/{id}/ping\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/probecast-io/agentic-access/probecast-io-agentic-access.yml
summary_line: 11 operations · 5 acting
tags:
- Company
- Monitoring
- Uptime Monitoring
- Status Pages
- Heartbeats
- MCP
- Incident Management
- Agencies
---
