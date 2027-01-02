---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 16
api_specs:
- filename: theusedcarindex-com-compare-vehicles-api-openapi.yml
  format: yaml
  label: The Used Car Index Compare Vehicles API
  slug: theusedcarindex-com-compare-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theusedcarindex-com/openapi/theusedcarindex-com-compare-vehicles-api-openapi.yml
- filename: theusedcarindex-com-demo-api-openapi.yml
  format: yaml
  label: The Used Car Index Demo API
  slug: theusedcarindex-com-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theusedcarindex-com/openapi/theusedcarindex-com-demo-api-openapi.yml
- filename: theusedcarindex-com-healthz-api-openapi.yml
  format: yaml
  label: The Used Car Index Healthz API
  slug: theusedcarindex-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theusedcarindex-com/openapi/theusedcarindex-com-healthz-api-openapi.yml
- filename: theusedcarindex-com-index-api-openapi.yml
  format: yaml
  label: The Used Car Index Index API
  slug: theusedcarindex-com-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theusedcarindex-com/openapi/theusedcarindex-com-index-api-openapi.yml
- filename: theusedcarindex-com-listing-changes-api-openapi.yml
  format: yaml
  label: The Used Car Index Listing Changes API
  slug: theusedcarindex-com-listing-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theusedcarindex-com/openapi/theusedcarindex-com-listing-changes-api-openapi.yml
- filename: theusedcarindex-com-llms-txt-api-openapi.yml
  format: yaml
  label: The Used Car Index Llms.txt API
  slug: theusedcarindex-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theusedcarindex-com/openapi/theusedcarindex-com-llms-txt-api-openapi.yml
- filename: theusedcarindex-com-mcp-api-openapi.yml
  format: yaml
  label: The Used Car Index MCP API
  slug: theusedcarindex-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theusedcarindex-com/openapi/theusedcarindex-com-mcp-api-openapi.yml
- filename: theusedcarindex-com-openapi-json-api-openapi.yml
  format: yaml
  label: The Used Car Index Openapi.json API
  slug: theusedcarindex-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theusedcarindex-com/openapi/theusedcarindex-com-openapi-json-api-openapi.yml
- filename: theusedcarindex-com-recall-changes-api-openapi.yml
  format: yaml
  label: The Used Car Index Recall Changes API
  slug: theusedcarindex-com-recall-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theusedcarindex-com/openapi/theusedcarindex-com-recall-changes-api-openapi.yml
- filename: theusedcarindex-com-the-used-car-index-api-openapi.yml
  format: yaml
  label: The Used Car Index The Used Car Index API
  slug: theusedcarindex-com-the-used-car-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theusedcarindex-com/openapi/theusedcarindex-com-the-used-car-index-api-openapi.yml
- filename: theusedcarindex-com-usage-api-openapi.yml
  format: yaml
  label: The Used Car Index Usage API
  slug: theusedcarindex-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theusedcarindex-com/openapi/theusedcarindex-com-usage-api-openapi.yml
- filename: theusedcarindex-com-vehicle-risk-api-openapi.yml
  format: yaml
  label: The Used Car Index Vehicle Risk API
  slug: theusedcarindex-com-vehicle-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theusedcarindex-com/openapi/theusedcarindex-com-vehicle-risk-api-openapi.yml
- filename: theusedcarindex-com-watchlist-api-openapi.yml
  format: yaml
  label: The Used Car Index Watchlist API
  slug: theusedcarindex-com-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theusedcarindex-com/openapi/theusedcarindex-com-watchlist-api-openapi.yml
- filename: theusedcarindex-com-well-known-api-openapi.yml
  format: yaml
  label: The Used Car Index .well Known API
  slug: theusedcarindex-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theusedcarindex-com/openapi/theusedcarindex-com-well-known-api-openapi.yml
consequence_counts:
  physical: 1
  read: 16
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: The Used Car Index Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/watchlist
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/watchlist
operation_count: 21
overview: 'The Used Car Index exposes 21 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 3 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Used Car Index
provider_slug: theusedcarindex-com
slug: theusedcarindex-com-agentic-access
source_filename: theusedcarindex-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/theusedcarindex-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 16\n    acting: 5\n  by_consequence:\n    read: 16\n    write: 3\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/server-card.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/security.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vehicle_risk\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/demo/vehicle_risk\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compare_vehicles\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compare_vehicles\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/listing_changes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recall_changes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watchlist\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watchlist\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watchlist\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/watchlist/alerts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/index\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/theusedcarindex-com/agentic-access/theusedcarindex-com-agentic-access.yml
summary_line: 21 operations · 5 acting · 1 human-in-the-loop
tags:
- Automotive
- Data
- Vehicles
- Public
---
