---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: favicongenerator-io-icons-api-openapi.yml
  format: yaml
  label: Favicon Generator Icons API
  slug: favicongenerator-io-icons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/favicongenerator-io/openapi/favicongenerator-io-icons-api-openapi.yml
- filename: favicongenerator-io-install-code-api-openapi.yml
  format: yaml
  label: Favicon Generator Install Code API
  slug: favicongenerator-io-install-code-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/favicongenerator-io/openapi/favicongenerator-io-install-code-api-openapi.yml
- filename: favicongenerator-io-platforms-api-openapi.yml
  format: yaml
  label: Favicon Generator Platforms API
  slug: favicongenerator-io-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/favicongenerator-io/openapi/favicongenerator-io-platforms-api-openapi.yml
- filename: favicongenerator-io-text-favicon-api-openapi.yml
  format: yaml
  label: Favicon Generator Text Favicon API
  slug: favicongenerator-io-text-favicon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/favicongenerator-io/openapi/favicongenerator-io-text-favicon-api-openapi.yml
- filename: favicongenerator-io-text-favicon-svg-api-openapi.yml
  format: yaml
  label: Favicon Generator Text Favicon.svg API
  slug: favicongenerator-io-text-favicon-svg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/favicongenerator-io/openapi/favicongenerator-io-text-favicon-svg-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Favicon Generator Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Favicon Generator exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Favicon Generator
provider_slug: favicongenerator-io
slug: favicongenerator-io-agentic-access
source_filename: favicongenerator-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/favicongenerator-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/text-favicon\n  method: get\n  operationId: generate_text_favicon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/text-favicon.svg\n  method: get\n  operationId: generate_text_favicon_svg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/icons\n  method: get\n\
  \  operationId: search_icons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/icons/{id}\n  method: get\n  operationId: get_icon_svg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/icons/{id}.svg\n  method: get\n  operationId: get_icon_svg_svg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/install-code\n  method: get\n  operationId: get_install_code\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/platforms/{platform}\n  method: get\n  operationId: get_platform_guide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/favicongenerator-io/agentic-access/favicongenerator-io-agentic-access.yml
summary_line: 7 operations
tags:
- Company
- Favicons
- Icons
- SVG
- Web Development
- MCP
- Developer Tools
- Free APIs
---
