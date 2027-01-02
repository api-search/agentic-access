---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 14
api_specs:
- filename: identityforge-io-auth-api-openapi.yml
  format: yaml
  label: Identity Forge Auth API
  slug: identityforge-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-auth-api-openapi.yml
- filename: identityforge-io-brand-projects-api-openapi.yml
  format: yaml
  label: Identity Forge Brand Projects API
  slug: identityforge-io-brand-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-brand-projects-api-openapi.yml
- filename: identityforge-io-collections-api-openapi.yml
  format: yaml
  label: Identity Forge Collections API
  slug: identityforge-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-collections-api-openapi.yml
- filename: identityforge-io-design-kits-api-openapi.yml
  format: yaml
  label: Identity Forge Design Kits API
  slug: identityforge-io-design-kits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-design-kits-api-openapi.yml
- filename: identityforge-io-discovery-api-openapi.yml
  format: yaml
  label: Identity Forge Discovery API
  slug: identityforge-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-discovery-api-openapi.yml
- filename: identityforge-io-naming-api-openapi.yml
  format: yaml
  label: Identity Forge Naming API
  slug: identityforge-io-naming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-naming-api-openapi.yml
- filename: identityforge-io-versioning-api-openapi.yml
  format: yaml
  label: Identity Forge Versioning API
  slug: identityforge-io-versioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-versioning-api-openapi.yml
consequence_counts:
  read: 14
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Identity Forge Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'Identity Forge exposes 22 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Identity Forge
provider_slug: identityforge-io
slug: identityforge-io-agentic-access
source_filename: identityforge-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/identityforge-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 14\n    acting: 8\n  by_consequence:\n    read: 14\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1\n  method: get\n  operationId: getManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: get\n  operationId:\
  \ getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changelog\n  method: get\n  operationId: getChangelog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/kits\n  method: get\n  operationId: listKits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/kits\n  method: post\n  operationId: createKit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/kits/resolve\n  method: post\n  operationId: resolveKits\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/kits/match\n  method: post\n  operationId: matchKits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/kits/{slug}\n  method: get\n  operationId: getKit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/kits/{slug}\n  method: patch\n  operationId: updateKit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/kits/{slug}\n  method: delete\n  operationId: deleteKit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/kits/{slug}/export\n  method: get\n  operationId: exportKit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/kits/{slug}/similar\n  method: get\n  operationId: getSimilarKits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/kits/{slug}/remix\n\
  \  method: post\n  operationId: remixKit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/kits/{slug}/versions\n  method: get\n  operationId: listKitVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/kits/{slug}/versions/diff\n  method: get\n  operationId: diffKitVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/image-directions\n  method: get\n  operationId: listImageDirections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/interface-styles\n  method: get\n  operationId: listInterfaceStyles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/page-recipes\n  method: get\n  operationId: listPageRecipes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/brand-projects\n  method: get\n  operationId: listBrandProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/brand-projects\n  method: post\n  operationId: createBrandProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/domains/check\n  method: post\n  operationId: checkDomains\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/identityforge-io/agentic-access/identityforge-io-agentic-access.yml
summary_line: 22 operations · 8 acting
tags:
- Company
- Design Systems
- Design Tokens
- Branding
- AI Agents
- MCP
- Developer Tools
- Domain Names
---
