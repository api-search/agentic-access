---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 5
api_specs:
- filename: proxmint-customer-api-api-openapi.yml
  format: yaml
  label: Proxmint Customer API
  slug: proxmint-customer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxmint/openapi/proxmint-customer-api-api-openapi.yml
- filename: proxmint-free-proxies-api-openapi.yml
  format: yaml
  label: Proxmint Free proxies API
  slug: proxmint-free-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxmint/openapi/proxmint-free-proxies-api-openapi.yml
- filename: proxmint-geolocation-api-openapi.yml
  format: yaml
  label: Proxmint Geolocation API
  slug: proxmint-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxmint/openapi/proxmint-geolocation-api-openapi.yml
consequence_counts:
  read: 5
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Proxmint Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Proxmint exposes 7 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Proxmint
provider_slug: proxmint
slug: proxmint-agentic-access
source_filename: proxmint-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/proxmint-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 5\n    acting: 2\n  by_consequence:\n    read: 5\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/free-proxies\n  method: get\n  operationId: listFreeProxies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/geoip\n  method: get\n  operationId: lookupIp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account\n  method: get\n  operationId:\
  \ getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/proxies\n  method: post\n  operationId: generateProxies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/check\n  method: post\n  operationId: checkConnection\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/proxmint/agentic-access/proxmint-agentic-access.yml
summary_line: 7 operations · 2 acting
tags:
- Company
- Proxy
- Web Scraping
- Billing
- Geo-Targeting
---
