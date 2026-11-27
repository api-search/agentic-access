---
acting_count: 0
action_class_counts:
  connected: 16
api_specs:
- filename: ki-alternativen-com-agents-md-api-openapi.yml
  format: yaml
  label: KI Alternativen AGENTS.md API
  slug: ki-alternativen-com-agents-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-alternativen-com/openapi/ki-alternativen-com-agents-md-api-openapi.yml
- filename: ki-alternativen-com-auth-md-api-openapi.yml
  format: yaml
  label: KI Alternativen Auth.md API
  slug: ki-alternativen-com-auth-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-alternativen-com/openapi/ki-alternativen-com-auth-md-api-openapi.yml
- filename: ki-alternativen-com-llms-full-txt-api-openapi.yml
  format: yaml
  label: KI Alternativen Llms Full.txt API
  slug: ki-alternativen-com-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-alternativen-com/openapi/ki-alternativen-com-llms-full-txt-api-openapi.yml
- filename: ki-alternativen-com-llms-txt-api-openapi.yml
  format: yaml
  label: KI Alternativen Llms.txt API
  slug: ki-alternativen-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-alternativen-com/openapi/ki-alternativen-com-llms-txt-api-openapi.yml
- filename: ki-alternativen-com-openapi-json-api-openapi.yml
  format: yaml
  label: KI Alternativen Openapi.json API
  slug: ki-alternativen-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-alternativen-com/openapi/ki-alternativen-com-openapi-json-api-openapi.yml
- filename: ki-alternativen-com-pricing-md-api-openapi.yml
  format: yaml
  label: KI Alternativen Pricing.md API
  slug: ki-alternativen-com-pricing-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-alternativen-com/openapi/ki-alternativen-com-pricing-md-api-openapi.yml
- filename: ki-alternativen-com-robots-txt-api-openapi.yml
  format: yaml
  label: KI Alternativen Robots.txt API
  slug: ki-alternativen-com-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-alternativen-com/openapi/ki-alternativen-com-robots-txt-api-openapi.yml
- filename: ki-alternativen-com-server-json-api-openapi.yml
  format: yaml
  label: KI Alternativen Server.json API
  slug: ki-alternativen-com-server-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-alternativen-com/openapi/ki-alternativen-com-server-json-api-openapi.yml
- filename: ki-alternativen-com-sitemap-md-api-openapi.yml
  format: yaml
  label: KI Alternativen Sitemap.md API
  slug: ki-alternativen-com-sitemap-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-alternativen-com/openapi/ki-alternativen-com-sitemap-md-api-openapi.yml
- filename: ki-alternativen-com-sitemap-xml-api-openapi.yml
  format: yaml
  label: KI Alternativen Sitemap.xml API
  slug: ki-alternativen-com-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-alternativen-com/openapi/ki-alternativen-com-sitemap-xml-api-openapi.yml
- filename: ki-alternativen-com-well-known-api-openapi.yml
  format: yaml
  label: KI Alternativen .well Known API
  slug: ki-alternativen-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-alternativen-com/openapi/ki-alternativen-com-well-known-api-openapi.yml
consequence_counts:
  read: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: KI Alternativen Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'KI Alternativen exposes 16 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: KI Alternativen
provider_slug: ki-alternativen-com
slug: ki-alternativen-com-agentic-access
source_filename: ki-alternativen-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/ki-alternativen-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 16\n  by_consequence:\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: getLlmsFull\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /AGENTS.md\n  method: get\n  operationId: getAgentsMd\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing.md\n  method: get\n  operationId: getPricingMd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth.md\n  method: get\n  operationId: getAuthMd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.md\n  method: get\n  operationId: getSitemapMd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agents.json\n  method: get\n  operationId: getAgentsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/api-catalog\n\
  \  method: get\n  operationId: getApiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ai-catalog.json\n  method: get\n  operationId: getAiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp\n  method: get\n  operationId: getMcpWellKnown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: getMcpServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-permissions.json\n  method: get\n  operationId: getAgentPermissions\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /server.json\n  method: get\n  operationId: getServerJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /robots.txt\n  method: get\n  operationId: getRobots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId: getSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ki-alternativen-com/agentic-access/ki-alternativen-com-agentic-access.yml
summary_line: 16 operations
tags:
- Artificial Intelligence
- Tools
- Directory
- Marketplace
- Community
- Platform
---
