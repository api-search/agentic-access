---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 9
api_specs:
- filename: justautomate-ai-agents-api-openapi.yml
  format: yaml
  label: JustAutomate Agents API
  slug: justautomate-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justautomate-ai/openapi/justautomate-ai-agents-api-openapi.yml
- filename: justautomate-ai-contact-api-openapi.yml
  format: yaml
  label: JustAutomate Contact API
  slug: justautomate-ai-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justautomate-ai/openapi/justautomate-ai-contact-api-openapi.yml
- filename: justautomate-ai-content-api-openapi.yml
  format: yaml
  label: JustAutomate Content API
  slug: justautomate-ai-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justautomate-ai/openapi/justautomate-ai-content-api-openapi.yml
- filename: justautomate-ai-meta-api-openapi.yml
  format: yaml
  label: JustAutomate Meta API
  slug: justautomate-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justautomate-ai/openapi/justautomate-ai-meta-api-openapi.yml
- filename: justautomate-ai-offer-api-openapi.yml
  format: yaml
  label: JustAutomate Offer API
  slug: justautomate-ai-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justautomate-ai/openapi/justautomate-ai-offer-api-openapi.yml
consequence_counts:
  read: 9
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: JustAutomate Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'JustAutomate exposes 10 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: JustAutomate
provider_slug: justautomate-ai
slug: justautomate-ai-agentic-access
source_filename: justautomate-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/justautomate-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 9\n    acting: 1\n  by_consequence:\n    read: 9\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1\n  method: get\n  operationId: getApiRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp:read\n- path: /api/v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp:read\n\
  - path: /api/v1/search\n  method: get\n  operationId: searchSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp:read\n- path: /api/v1/pages\n  method: get\n  operationId: listPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp:read\n- path: /api/v1/page\n  method: get\n  operationId: getPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp:read\n- path: /api/v1/workshop\n  method: get\n  operationId: getWorkshopOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp:read\n- path: /api/v1/contact\n  method: get\n\
  \  operationId: getContactOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp:read\n- path: /api/v1/identity\n  method: get\n  operationId: getAgentIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/identity\n  method: get\n  operationId: getAgentIdentityWellKnown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/batch\n  method: post\n  operationId: batchRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mcp:read\n"
source_yaml_url: https://artifacts.apis.io/justautomate-ai/agentic-access/justautomate-ai-agentic-access.yml
summary_line: 10 operations · 1 acting
tags:
- Artificial Intelligence
- Automation
- B2B
- Process Optimization
- Software-as-a-Service
- Company
---
