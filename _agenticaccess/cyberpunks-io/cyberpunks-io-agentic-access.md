---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 8
api_specs:
- filename: cyberpunks-io-about-api-openapi.yml
  format: yaml
  label: cyberpunks.io About API
  slug: cyberpunks-io-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberpunks-io/openapi/cyberpunks-io-about-api-openapi.yml
- filename: cyberpunks-io-catalog-api-openapi.yml
  format: yaml
  label: cyberpunks.io Catalog API
  slug: cyberpunks-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberpunks-io/openapi/cyberpunks-io-catalog-api-openapi.yml
- filename: cyberpunks-io-find-api-openapi.yml
  format: yaml
  label: cyberpunks.io Find API
  slug: cyberpunks-io-find-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberpunks-io/openapi/cyberpunks-io-find-api-openapi.yml
- filename: cyberpunks-io-mcp-api-openapi.yml
  format: yaml
  label: cyberpunks.io MCP API
  slug: cyberpunks-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberpunks-io/openapi/cyberpunks-io-mcp-api-openapi.yml
- filename: cyberpunks-io-privacy-api-openapi.yml
  format: yaml
  label: cyberpunks.io Privacy API
  slug: cyberpunks-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberpunks-io/openapi/cyberpunks-io-privacy-api-openapi.yml
- filename: cyberpunks-io-requests-api-openapi.yml
  format: yaml
  label: cyberpunks.io Requests API
  slug: cyberpunks-io-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberpunks-io/openapi/cyberpunks-io-requests-api-openapi.yml
- filename: cyberpunks-io-resolve-api-openapi.yml
  format: yaml
  label: cyberpunks.io Resolve API
  slug: cyberpunks-io-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberpunks-io/openapi/cyberpunks-io-resolve-api-openapi.yml
- filename: cyberpunks-io-terms-api-openapi.yml
  format: yaml
  label: cyberpunks.io Terms API
  slug: cyberpunks-io-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberpunks-io/openapi/cyberpunks-io-terms-api-openapi.yml
consequence_counts:
  read: 8
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: cyberpunks.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'cyberpunks.io exposes 11 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: cyberpunks.io
provider_slug: cyberpunks-io
slug: cyberpunks-io-agentic-access
source_filename: cyberpunks-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/cyberpunks-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 8\n    acting: 3\n  by_consequence:\n    read: 8\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /find\n  method: post\n  operationId: find\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /find\n  method: get\n  operationId: findGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog\n  method: get\n  operationId: catalog\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /requests/{request_id}\n  method: get\n  operationId: requestStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /requests/{request_id}/elaborate\n  method: post\n  operationId: elaborate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /resolve\n  method: post\n  operationId: resolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /resolve\n  method: get\n  operationId: resolveGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /about\n  method: get\n  operationId: about\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terms\n  method: get\n  operationId: terms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /privacy\n  method:\
  \ get\n  operationId: privacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/cyberpunks-io/agentic-access/cyberpunks-io-agentic-access.yml
summary_line: 11 operations · 3 acting
tags:
- AI Agents
- Service Point
- Machine-Readable
---
