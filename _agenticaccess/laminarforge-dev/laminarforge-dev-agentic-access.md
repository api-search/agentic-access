---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 3
api_specs:
- filename: laminarforge-dev-format-utils-api-openapi.yml
  format: yaml
  label: LaminarForge API Format Utils API
  slug: laminarforge-dev-format-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-format-utils-api-openapi.yml
- filename: laminarforge-dev-platform-api-openapi.yml
  format: yaml
  label: LaminarForge API Platform API
  slug: laminarforge-dev-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-platform-api-openapi.yml
- filename: laminarforge-dev-agent-tools-api-openapi.yml
  format: yaml
  label: LaminarForge API Agent Tools API
  slug: laminarforge-dev-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-agent-tools-api-openapi.yml
- filename: laminarforge-dev-business-utils-api-openapi.yml
  format: yaml
  label: LaminarForge API Business Utils API
  slug: laminarforge-dev-business-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-business-utils-api-openapi.yml
- filename: laminarforge-dev-image-utils-api-openapi.yml
  format: yaml
  label: LaminarForge API Image Utils API
  slug: laminarforge-dev-image-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-image-utils-api-openapi.yml
- filename: laminarforge-dev-pricing-api-openapi.yml
  format: yaml
  label: LaminarForge API Pricing API
  slug: laminarforge-dev-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-pricing-api-openapi.yml
- filename: laminarforge-dev-security-utils-api-openapi.yml
  format: yaml
  label: LaminarForge API Security Utils API
  slug: laminarforge-dev-security-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-security-utils-api-openapi.yml
- filename: laminarforge-dev-text-utils-api-openapi.yml
  format: yaml
  label: LaminarForge API Text Utils API
  slug: laminarforge-dev-text-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-text-utils-api-openapi.yml
- filename: laminarforge-dev-validation-utils-api-openapi.yml
  format: yaml
  label: LaminarForge API Validation Utils API
  slug: laminarforge-dev-validation-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-validation-utils-api-openapi.yml
- filename: laminarforge-dev-vps-browser-api-openapi.yml
  format: yaml
  label: LaminarForge API VPS Browser API
  slug: laminarforge-dev-vps-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-vps-browser-api-openapi.yml
- filename: laminarforge-dev-web-intel-api-openapi.yml
  format: yaml
  label: LaminarForge API Web Intel API
  slug: laminarforge-dev-web-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-web-intel-api-openapi.yml
consequence_counts:
  read: 3
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LaminarForge API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'LaminarForge API exposes 4 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LaminarForge API
provider_slug: laminarforge-dev
slug: laminarforge-dev-agentic-access
source_filename: laminarforge-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-05'\nmethod: generated\nsource: openapi/laminarforge-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 3\n    acting: 1\n  by_consequence:\n    read: 3\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: serviceInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: createApiKey\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/laminarforge-dev/agentic-access/laminarforge-dev-agentic-access.yml
summary_line: 4 operations · 1 acting
tags:
- API Marketplace
- Utilities
- Developer Tools
- Integration
- Cloud Services
---
