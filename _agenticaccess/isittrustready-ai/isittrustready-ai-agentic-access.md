---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 5
api_specs:
- filename: isittrustready-ai-badge-api-openapi.yml
  format: yaml
  label: Is It Trust-Ready Badge API
  slug: isittrustready-ai-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isittrustready-ai/openapi/isittrustready-ai-badge-api-openapi.yml
- filename: isittrustready-ai-jwk-api-openapi.yml
  format: yaml
  label: Is It Trust-Ready Jwk API
  slug: isittrustready-ai-jwk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isittrustready-ai/openapi/isittrustready-ai-jwk-api-openapi.yml
- filename: isittrustready-ai-mcp-api-openapi.yml
  format: yaml
  label: Is It Trust-Ready MCP API
  slug: isittrustready-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isittrustready-ai/openapi/isittrustready-ai-mcp-api-openapi.yml
- filename: isittrustready-ai-og-api-openapi.yml
  format: yaml
  label: Is It Trust-Ready Og API
  slug: isittrustready-ai-og-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isittrustready-ai/openapi/isittrustready-ai-og-api-openapi.yml
- filename: isittrustready-ai-r-api-openapi.yml
  format: yaml
  label: Is It Trust-Ready R API
  slug: isittrustready-ai-r-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isittrustready-ai/openapi/isittrustready-ai-r-api-openapi.yml
- filename: isittrustready-ai-rubric-json-api-openapi.yml
  format: yaml
  label: Is It Trust-Ready Rubric.json API
  slug: isittrustready-ai-rubric-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isittrustready-ai/openapi/isittrustready-ai-rubric-json-api-openapi.yml
- filename: isittrustready-ai-scan-api-openapi.yml
  format: yaml
  label: Is It Trust-Ready Scan API
  slug: isittrustready-ai-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isittrustready-ai/openapi/isittrustready-ai-scan-api-openapi.yml
consequence_counts:
  read: 5
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Is It Trust-Ready Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Is It Trust-Ready exposes 7 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Is It Trust-Ready
provider_slug: isittrustready-ai
slug: isittrustready-ai-agentic-access
source_filename: isittrustready-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/isittrustready-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 2\n    connected: 5\n  by_consequence:\n    write: 2\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /scan\n  method: post\n  operationId: scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /r/{domain}\n  method: get\n  operationId: getResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge\n  method: get\n  operationId: getBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /og\n  method: get\n  operationId: getOgImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jwk\n  method: get\n  operationId: getJwk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /rubric.json\n  method: get\n  operationId: getRubric\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/isittrustready-ai/agentic-access/isittrustready-ai-agentic-access.yml
summary_line: 7 operations · 2 acting
tags:
- Trust Score
- Agentic Web
- AI Agents
---
