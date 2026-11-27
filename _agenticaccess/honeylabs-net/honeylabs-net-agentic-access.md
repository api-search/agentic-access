---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 17
api_specs:
- filename: honeylabs-net-bulk-api-openapi.yml
  format: yaml
  label: HoneyLabs Bulk API
  slug: honeylabs-net-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeylabs-net/openapi/honeylabs-net-bulk-api-openapi.yml
- filename: honeylabs-net-lists-api-openapi.yml
  format: yaml
  label: HoneyLabs Lists API
  slug: honeylabs-net-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeylabs-net/openapi/honeylabs-net-lists-api-openapi.yml
- filename: honeylabs-net-reports-api-openapi.yml
  format: yaml
  label: HoneyLabs Reports API
  slug: honeylabs-net-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeylabs-net/openapi/honeylabs-net-reports-api-openapi.yml
- filename: honeylabs-net-service-api-openapi.yml
  format: yaml
  label: HoneyLabs Service API
  slug: honeylabs-net-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeylabs-net/openapi/honeylabs-net-service-api-openapi.yml
consequence_counts:
  read: 17
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HoneyLabs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'HoneyLabs exposes 18 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HoneyLabs
provider_slug: honeylabs-net
slug: honeylabs-net-agentic-access
source_filename: honeylabs-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/honeylabs-net-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 17\n    acting: 1\n  by_consequence:\n    read: 17\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /lookup/{ip}\n  method: get\n  operationId: getIpReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cves\n  method: get\n  operationId: listCves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cves/{id}\n  method: get\n  operationId:\
  \ getCve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/asns\n  method: get\n  operationId: listAsns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/asn/{asn}\n  method: get\n  operationId: getAsn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ports\n  method: get\n  operationId: listPorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/port/{port}\n  method: get\n  operationId: getPort\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/udp/port/{port}\n\
  \  method: get\n  operationId: getUdpPort\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/top-actors\n  method: get\n  operationId: listTopActors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/user-agents\n  method: get\n  operationId: listUserAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/enrich/preview\n  method: post\n  operationId: previewEnrich\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/enrich\n  method: post\n  operationId: enrich\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/enrich/{job_id}/results\n  method: get\n  operationId: enrichResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/enrich/{job_id}/report\n  method: get\n  operationId: enrichReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing.json\n  method: get\n  operationId: getPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed/{name}.{format}\n  method: get\n  operationId: getPublicFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed/{token}\n  method: get\n  operationId: getWatchFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/honeylabs-net/agentic-access/honeylabs-net-agentic-access.yml
summary_line: 18 operations · 1 acting
tags:
- Honeypot
- Threat Intelligence
- MCP
- Open Source
---
