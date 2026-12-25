---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 3
api_specs:
- filename: ip2location-io-bulk-ip-geolocation-api-openapi.yml
  format: yaml
  label: IP2Location.io Bulk IP Geolocation API
  slug: ip2location-io-bulk-ip-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location-io/openapi/ip2location-io-bulk-ip-geolocation-api-openapi.yml
- filename: ip2location-io-domain-whois-api-openapi.yml
  format: yaml
  label: IP2Location.io Domain WHOIS API
  slug: ip2location-io-domain-whois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location-io/openapi/ip2location-io-domain-whois-api-openapi.yml
- filename: ip2location-io-hosted-domain-api-openapi.yml
  format: yaml
  label: IP2Location.io Hosted Domain API
  slug: ip2location-io-hosted-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location-io/openapi/ip2location-io-hosted-domain-api-openapi.yml
- filename: ip2location-io-ip-geolocation-api-openapi.yml
  format: yaml
  label: IP2Location.io IP Geolocation API
  slug: ip2location-io-ip-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location-io/openapi/ip2location-io-ip-geolocation-api-openapi.yml
consequence_counts:
  read: 3
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: IP2Location.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'IP2Location.io exposes 4 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: IP2Location.io
provider_slug: ip2location-io
slug: ip2location-io-agentic-access
source_filename: ip2location-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/ip2location-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 3\n    acting: 1\n  by_consequence:\n    read: 3\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: ipGeolocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: post\n  operationId: bulkIpGeolocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2\n  method: get\n  operationId: domainWHOIS\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains\n  method: get\n  operationId: hostedDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ip2location-io/agentic-access/ip2location-io-agentic-access.yml
summary_line: 4 operations · 1 acting
tags:
- Company
- IP Geolocation
- IP Intelligence
- Proxy Detection
- Fraud Prevention
- WHOIS
- Domains
- Cybersecurity
---
