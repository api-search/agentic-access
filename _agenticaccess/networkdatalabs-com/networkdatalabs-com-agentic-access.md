---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: networkdatalabs-com-account-api-openapi.yml
  format: yaml
  label: Network Data Labs Account API
  slug: networkdatalabs-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/networkdatalabs-com/openapi/networkdatalabs-com-account-api-openapi.yml
- filename: networkdatalabs-com-asn-api-openapi.yml
  format: yaml
  label: Network Data Labs ASN API
  slug: networkdatalabs-com-asn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/networkdatalabs-com/openapi/networkdatalabs-com-asn-api-openapi.yml
- filename: networkdatalabs-com-bulk-api-openapi.yml
  format: yaml
  label: Network Data Labs Bulk API
  slug: networkdatalabs-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/networkdatalabs-com/openapi/networkdatalabs-com-bulk-api-openapi.yml
- filename: networkdatalabs-com-ip-lookup-api-openapi.yml
  format: yaml
  label: Network Data Labs IP Lookup API
  slug: networkdatalabs-com-ip-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/networkdatalabs-com/openapi/networkdatalabs-com-ip-lookup-api-openapi.yml
consequence_counts:
  read: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Network Data Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Network Data Labs exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Network Data Labs
provider_slug: networkdatalabs-com
slug: networkdatalabs-com-agentic-access
source_filename: networkdatalabs-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/networkdatalabs-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 5\n    acting: 1\n  by_consequence:\n    read: 5\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v0/ip\n  method: get\n  operationId: getOwnIpLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/ip/{ip}\n  method: get\n  operationId: getIpLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/asn/{asn}\n  method: get\n  operationId:\
  \ getAsn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/bulk\n  method: post\n  operationId: postBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/networkdatalabs-com/agentic-access/networkdatalabs-com-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Company
- IP Geolocation
- Network Intelligence
- Data
---
