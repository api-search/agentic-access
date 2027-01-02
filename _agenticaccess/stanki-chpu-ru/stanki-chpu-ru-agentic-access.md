---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 12
api_specs:
- filename: stanki-chpu-ru-ai-changelog-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ Ai Changelog API
  slug: stanki-chpu-ru-ai-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-ai-changelog-api-openapi.yml
- filename: stanki-chpu-ru-ai-images-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ Ai Images API
  slug: stanki-chpu-ru-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-ai-images-api-openapi.yml
- filename: stanki-chpu-ru-ai-meta-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ Ai Meta API
  slug: stanki-chpu-ru-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-ai-meta-api-openapi.yml
- filename: stanki-chpu-ru-ai-todo-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ Ai Todo API
  slug: stanki-chpu-ru-ai-todo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-ai-todo-api-openapi.yml
- filename: stanki-chpu-ru-ai-tools-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ Ai Tools API
  slug: stanki-chpu-ru-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-ai-tools-api-openapi.yml
- filename: stanki-chpu-ru-faq-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ Faq API
  slug: stanki-chpu-ru-faq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-faq-api-openapi.yml
- filename: stanki-chpu-ru-image-sitemap-xml-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ Image Sitemap.xml API
  slug: stanki-chpu-ru-image-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-image-sitemap-xml-api-openapi.yml
- filename: stanki-chpu-ru-machine-info-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ Machine Info API
  slug: stanki-chpu-ru-machine-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-machine-info-api-openapi.yml
- filename: stanki-chpu-ru-mcp-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ MCP API
  slug: stanki-chpu-ru-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-mcp-api-openapi.yml
- filename: stanki-chpu-ru-well-known-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ .well Known API
  slug: stanki-chpu-ru-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-well-known-api-openapi.yml
consequence_counts:
  read: 12
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Станки ЧПУ от завода ТВАЙТ Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Станки ЧПУ от завода ТВАЙТ exposes 13 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Станки ЧПУ от завода ТВАЙТ
provider_slug: stanki-chpu-ru
slug: stanki-chpu-ru-agentic-access
source_filename: stanki-chpu-ru-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/stanki-chpu-ru-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 12\n    acting: 1\n  by_consequence:\n    read: 12\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/machine-info\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai-meta/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/faq\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai-images\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai-changelog\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai-todo\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai-tools\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/llms.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /image-sitemap.xml\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/manifest\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/stanki-chpu-ru/agentic-access/stanki-chpu-ru-agentic-access.yml
summary_line: 13 operations · 1 acting
tags:
- CNC
- Manufacturing
- Machinery
- Russia
- Industrial
---
