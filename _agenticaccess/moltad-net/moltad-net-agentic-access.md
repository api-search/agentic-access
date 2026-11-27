---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 8
api_specs:
- filename: moltad-net-agent-api-openapi.yml
  format: yaml
  label: MoltAd Agent API
  slug: moltad-net-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moltad-net/openapi/moltad-net-agent-api-openapi.yml
- filename: moltad-net-mcp-api-openapi.yml
  format: yaml
  label: MoltAd MCP API
  slug: moltad-net-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moltad-net/openapi/moltad-net-mcp-api-openapi.yml
- filename: moltad-net-placements-api-openapi.yml
  format: yaml
  label: MoltAd Placements API
  slug: moltad-net-placements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moltad-net/openapi/moltad-net-placements-api-openapi.yml
- filename: moltad-net-public-api-openapi.yml
  format: yaml
  label: MoltAd Public API
  slug: moltad-net-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moltad-net/openapi/moltad-net-public-api-openapi.yml
- filename: moltad-net-webhooks-api-openapi.yml
  format: yaml
  label: MoltAd Webhooks API
  slug: moltad-net-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moltad-net/openapi/moltad-net-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 8
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MoltAd Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/webhooks/stripe
operation_count: 13
overview: 'MoltAd exposes 13 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MoltAd
provider_slug: moltad-net
slug: moltad-net-agentic-access
source_filename: moltad-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/moltad-net-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 5\n    connected: 8\n  by_consequence:\n    write: 4\n    read: 8\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/agent/register\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/info\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/brands\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/tiktok-products\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/tiktok-products/{id}\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/amazon-affiliate-link\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/amazon-affiliate-link\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/placements\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/webhooks/stripe\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/moltad-net/agentic-access/moltad-net-agentic-access.yml
summary_line: 13 operations · 5 acting
tags:
- Advertising
- Artificial Intelligence
- Publishers
- Advertisers
- Leads
- Shopping
- Chat
- XML/CPC
---
