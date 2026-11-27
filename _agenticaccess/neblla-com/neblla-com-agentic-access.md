---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 7
api_specs:
- filename: neblla-com-connect-api-openapi.yml
  format: yaml
  label: Neblla Connect API
  slug: neblla-com-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neblla-com/openapi/neblla-com-connect-api-openapi.yml
- filename: neblla-com-gallery-api-openapi.yml
  format: yaml
  label: Neblla Gallery API
  slug: neblla-com-gallery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neblla-com/openapi/neblla-com-gallery-api-openapi.yml
- filename: neblla-com-llms-api-openapi.yml
  format: yaml
  label: Neblla Llms API
  slug: neblla-com-llms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neblla-com/openapi/neblla-com-llms-api-openapi.yml
- filename: neblla-com-llms-full-txt-api-openapi.yml
  format: yaml
  label: Neblla Llms Full.txt API
  slug: neblla-com-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neblla-com/openapi/neblla-com-llms-full-txt-api-openapi.yml
- filename: neblla-com-llms-txt-api-openapi.yml
  format: yaml
  label: Neblla Llms.txt API
  slug: neblla-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neblla-com/openapi/neblla-com-llms-txt-api-openapi.yml
- filename: neblla-com-mcp-api-openapi.yml
  format: yaml
  label: Neblla MCP API
  slug: neblla-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neblla-com/openapi/neblla-com-mcp-api-openapi.yml
- filename: neblla-com-stripe-api-openapi.yml
  format: yaml
  label: Neblla Stripe API
  slug: neblla-com-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neblla-com/openapi/neblla-com-stripe-api-openapi.yml
consequence_counts:
  read: 7
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Neblla Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Neblla exposes 11 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Neblla
provider_slug: neblla-com
slug: neblla-com-agentic-access
source_filename: neblla-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/neblla-com.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 7\n    acting: 4\n  by_consequence:\n    read: 7\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/gallery/items\n  method: get\n  operationId: listGalleryItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gallery/items/{id}\n  method: get\n  operationId: getGalleryItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stripe/products/public/{appId}\n\
  \  method: get\n  operationId: listPublicProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/app/{appId}\n  method: get\n  operationId: getSdk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/live\n  method: post\n  operationId: sdkLive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/handover\n  method: post\n  operationId: handoverStore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/handover/claim\n  method: post\n  operationId: handoverClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /llms.txt\n  method: get\n  operationId: llmsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms/{chapter}.txt\n\
  \  method: get\n  operationId: llmsChapter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: llmsFull\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/neblla-com/agentic-access/neblla-com-agentic-access.yml
summary_line: 11 operations · 4 acting
tags:
- Company
- Backend
- BaaS
- Gaming
- Artificial Intelligence
- Real-Time
---
