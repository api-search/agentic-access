---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 8
api_specs:
- filename: durate-contact-api-openapi.yml
  format: yaml
  label: Durate Contact API
  slug: durate-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/durate/openapi/durate-contact-api-openapi.yml
- filename: durate-discord-webhook-api-openapi.yml
  format: yaml
  label: Durate Discord Webhook API
  slug: durate-discord-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/durate/openapi/durate-discord-webhook-api-openapi.yml
- filename: durate-durate-website-api-api-openapi.yml
  format: yaml
  label: Durate Durate Website API
  slug: durate-durate-website-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/durate/openapi/durate-durate-website-api-api-openapi.yml
- filename: durate-llms-full-txt-api-openapi.yml
  format: yaml
  label: Durate Llms Full.txt API
  slug: durate-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/durate/openapi/durate-llms-full-txt-api-openapi.yml
- filename: durate-llms-txt-api-openapi.yml
  format: yaml
  label: Durate Llms.txt API
  slug: durate-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/durate/openapi/durate-llms-txt-api-openapi.yml
- filename: durate-mcp-api-openapi.yml
  format: yaml
  label: Durate MCP API
  slug: durate-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/durate/openapi/durate-mcp-api-openapi.yml
- filename: durate-openapi-json-api-openapi.yml
  format: yaml
  label: Durate Openapi.json API
  slug: durate-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/durate/openapi/durate-openapi-json-api-openapi.yml
- filename: durate-page-markdown-api-openapi.yml
  format: yaml
  label: Durate Page Markdown API
  slug: durate-page-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/durate/openapi/durate-page-markdown-api-openapi.yml
- filename: durate-sitemap-xml-api-openapi.yml
  format: yaml
  label: Durate Sitemap.xml API
  slug: durate-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/durate/openapi/durate-sitemap-xml-api-openapi.yml
- filename: durate-well-known-api-openapi.yml
  format: yaml
  label: Durate .well Known API
  slug: durate-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/durate/openapi/durate-well-known-api-openapi.yml
consequence_counts:
  physical: 1
  read: 8
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Durate Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/contact
operation_count: 10
overview: 'Durate exposes 10 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Durate
provider_slug: durate
slug: durate-agentic-access
source_filename: durate-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/durate-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 8\n    acting: 2\n  by_consequence:\n    read: 8\n    physical: 1\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/contact\n  method: post\n  operationId: sendContactMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/discord-webhook\n  method: post\n  operationId: sendGetStartedSignup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/page-markdown\n  method: get\n  operationId: getPageMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  operationId: getMcpServerCard\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: getLlmsFullTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId: getSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/durate/agentic-access/durate-agentic-access.yml
summary_line: 10 operations · 2 acting
tags:
- Company
- Healthcare
- Physician Scheduling
- Scheduling
- Workforce Management
- Artificial Intelligence
- Y Combinator
---
