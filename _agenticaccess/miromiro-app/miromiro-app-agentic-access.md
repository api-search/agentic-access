---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: miromiro-app-account-api-openapi.yml
  format: yaml
  label: MiroMiro Account API
  slug: miromiro-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-account-api-openapi.yml
- filename: miromiro-app-audio-api-openapi.yml
  format: yaml
  label: MiroMiro Audio API
  slug: miromiro-app-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-audio-api-openapi.yml
- filename: miromiro-app-brand-api-openapi.yml
  format: yaml
  label: MiroMiro Brand API
  slug: miromiro-app-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-brand-api-openapi.yml
- filename: miromiro-app-code-api-openapi.yml
  format: yaml
  label: MiroMiro Code API
  slug: miromiro-app-code-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-code-api-openapi.yml
- filename: miromiro-app-extract-api-openapi.yml
  format: yaml
  label: MiroMiro Extract API
  slug: miromiro-app-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-extract-api-openapi.yml
- filename: miromiro-app-fonts-api-openapi.yml
  format: yaml
  label: MiroMiro Fonts API
  slug: miromiro-app-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-fonts-api-openapi.yml
- filename: miromiro-app-images-api-openapi.yml
  format: yaml
  label: MiroMiro Images API
  slug: miromiro-app-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-images-api-openapi.yml
- filename: miromiro-app-lottie-api-openapi.yml
  format: yaml
  label: MiroMiro Lottie API
  slug: miromiro-app-lottie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-lottie-api-openapi.yml
- filename: miromiro-app-site-api-openapi.yml
  format: yaml
  label: MiroMiro Site API
  slug: miromiro-app-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-site-api-openapi.yml
- filename: miromiro-app-svg-api-openapi.yml
  format: yaml
  label: MiroMiro Svg API
  slug: miromiro-app-svg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-svg-api-openapi.yml
- filename: miromiro-app-videos-api-openapi.yml
  format: yaml
  label: MiroMiro Videos API
  slug: miromiro-app-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-videos-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MiroMiro Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'MiroMiro exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MiroMiro
provider_slug: miromiro-app
slug: miromiro-app-agentic-access
source_filename: miromiro-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/miromiro-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /code\n  method: get\n  operationId: extractCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brand\n  method: get\n  operationId: extractBrand\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extract\n  method: get\n  operationId: extractDesignTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images\n  method: get\n  operationId: extractImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /svg\n  method: get\n  operationId: extractSvgs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fonts\n  method: get\n  operationId: extractFonts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos\n  method: get\n  operationId:\
  \ extractVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audio\n  method: get\n  operationId: extractAudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lottie\n  method: get\n  operationId: extractLottie\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /site/pages\n  method: get\n  operationId: listSitePages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /site/page\n  method: get\n  operationId: extractSitePage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/miromiro-app/agentic-access/miromiro-app-agentic-access.yml
summary_line: 12 operations
tags:
- Artificial Intelligence
- Design
- Code Generation
- No-Code
- Platform
---
