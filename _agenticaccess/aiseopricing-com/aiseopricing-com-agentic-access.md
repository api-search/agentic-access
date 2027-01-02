---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 2
api_specs:
- filename: aiseopricing-com-a2a-api-openapi.yml
  format: yaml
  label: AI SEO Pricing A2a API
  slug: aiseopricing-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiseopricing-com/openapi/aiseopricing-com-a2a-api-openapi.yml
- filename: aiseopricing-com-calculate-api-openapi.yml
  format: yaml
  label: AI SEO Pricing Calculate API
  slug: aiseopricing-com-calculate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiseopricing-com/openapi/aiseopricing-com-calculate-api-openapi.yml
- filename: aiseopricing-com-mcp-api-openapi.yml
  format: yaml
  label: AI SEO Pricing MCP API
  slug: aiseopricing-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiseopricing-com/openapi/aiseopricing-com-mcp-api-openapi.yml
consequence_counts:
  read: 2
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AI SEO Pricing Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'AI SEO Pricing exposes 4 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AI SEO Pricing
provider_slug: aiseopricing-com
slug: aiseopricing-com-agentic-access
source_filename: aiseopricing-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/aiseopricing-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 2\n    acting: 2\n  by_consequence:\n    read: 2\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/calculate\n  method: get\n  operationId: estimate_ai_seo_pricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calculate\n  method: post\n  operationId: estimate_ai_seo_pricing_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/mcp\n  method: post\n  operationId: mcp_jsonrpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/a2a\n  method: post\n  operationId: a2a_jsonrpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/aiseopricing-com/agentic-access/aiseopricing-com-agentic-access.yml
summary_line: 4 operations · 2 acting
tags:
- Company
- SEO
- Generative Engine Optimization
- Pricing
- Calculators
- Marketing
- MCP
- A2A
---
