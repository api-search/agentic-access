---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 7
api_specs:
- filename: ownerspec-com-a2a-api-openapi.yml
  format: yaml
  label: OwnerSpec A2a API
  slug: ownerspec-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-a2a-api-openapi.yml
- filename: ownerspec-com-agent-api-openapi.yml
  format: yaml
  label: OwnerSpec Agent API
  slug: ownerspec-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-agent-api-openapi.yml
- filename: ownerspec-com-index-json-api-openapi.yml
  format: yaml
  label: OwnerSpec Index.json API
  slug: ownerspec-com-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-index-json-api-openapi.yml
- filename: ownerspec-com-index-md-api-openapi.yml
  format: yaml
  label: OwnerSpec Index.md API
  slug: ownerspec-com-index-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-index-md-api-openapi.yml
- filename: ownerspec-com-index-xml-api-openapi.yml
  format: yaml
  label: OwnerSpec Index.xml API
  slug: ownerspec-com-index-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-index-xml-api-openapi.yml
- filename: ownerspec-com-llms-full-txt-api-openapi.yml
  format: yaml
  label: OwnerSpec Llms Full.txt API
  slug: ownerspec-com-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-llms-full-txt-api-openapi.yml
- filename: ownerspec-com-llms-txt-api-openapi.yml
  format: yaml
  label: OwnerSpec Llms.txt API
  slug: ownerspec-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-llms-txt-api-openapi.yml
- filename: ownerspec-com-mcp-api-openapi.yml
  format: yaml
  label: OwnerSpec MCP API
  slug: ownerspec-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-mcp-api-openapi.yml
- filename: ownerspec-com-ownerspec-read-only-content-api-api-openapi.yml
  format: yaml
  label: OwnerSpec OwnerSpec Read Only Content API
  slug: ownerspec-com-ownerspec-read-only-content-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-ownerspec-read-only-content-api-api-openapi.yml
- filename: ownerspec-com-sitemap-xml-api-openapi.yml
  format: yaml
  label: OwnerSpec Sitemap.xml API
  slug: ownerspec-com-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-sitemap-xml-api-openapi.yml
consequence_counts:
  physical: 1
  read: 7
  safety-critical: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: OwnerSpec Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /agent/auth
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a
operation_count: 10
overview: 'OwnerSpec exposes 10 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 1 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OwnerSpec
provider_slug: ownerspec-com
slug: ownerspec-com-agentic-access
source_filename: ownerspec-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/ownerspec-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 7\n    acting: 3\n  by_consequence:\n    read: 7\n    write: 1\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /llms.txt\n  method: get\n  operationId: getSiteIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: getFullText\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /sitemap.xml\n  method: get\n  operationId: getSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /index.xml\n  method: get\n  operationId: getFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{path}/\n  method: get\n  operationId: getPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{path}/index.md\n  method: get\n  operationId: getPageMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /index.json\n  method: get\n  operationId: getSearchIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a\n  method: post\n  operationId: a2a\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/auth\n  method: post\n  operationId: agentAuth\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ownerspec-com/agentic-access/ownerspec-com-agentic-access.yml
summary_line: 10 operations · 3 acting · 1 human-in-the-loop
tags:
- Homes
- Plumbing
- Water
- Air
- Guides
---
