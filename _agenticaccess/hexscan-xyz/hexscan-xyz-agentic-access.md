---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: hexscan-xyz-health-api-openapi.yml
  format: yaml
  label: HexScan Health API
  slug: hexscan-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hexscan-xyz/openapi/hexscan-xyz-health-api-openapi.yml
- filename: hexscan-xyz-honeypot-api-openapi.yml
  format: yaml
  label: HexScan Honeypot API
  slug: hexscan-xyz-honeypot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hexscan-xyz/openapi/hexscan-xyz-honeypot-api-openapi.yml
- filename: hexscan-xyz-llms-txt-api-openapi.yml
  format: yaml
  label: HexScan Llms.txt API
  slug: hexscan-xyz-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hexscan-xyz/openapi/hexscan-xyz-llms-txt-api-openapi.yml
- filename: hexscan-xyz-scan-api-openapi.yml
  format: yaml
  label: HexScan Scan API
  slug: hexscan-xyz-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hexscan-xyz/openapi/hexscan-xyz-scan-api-openapi.yml
- filename: hexscan-xyz-simulate-api-openapi.yml
  format: yaml
  label: HexScan Simulate API
  slug: hexscan-xyz-simulate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hexscan-xyz/openapi/hexscan-xyz-simulate-api-openapi.yml
consequence_counts:
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HexScan Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'HexScan exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HexScan
provider_slug: hexscan-xyz
slug: hexscan-xyz-agentic-access
source_filename: hexscan-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hexscan-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 3\n    connected: 4\n  by_consequence:\n    write: 3\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /scan\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scan\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /honeypot\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /simulate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /simulate\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /llms.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hexscan-xyz/agentic-access/hexscan-xyz-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Company
- Token Security
- Cryptocurrency
- Blockchain
- Risk Assessment
---
