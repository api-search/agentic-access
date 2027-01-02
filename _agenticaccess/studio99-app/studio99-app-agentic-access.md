---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 7
api_specs:
- filename: studio99-app-fonts-api-openapi.yml
  format: yaml
  label: Studio99 Fonts API
  slug: studio99-app-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studio99-app/openapi/studio99-app-fonts-api-openapi.yml
- filename: studio99-app-generate-api-openapi.yml
  format: yaml
  label: Studio99 Generate API
  slug: studio99-app-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studio99-app/openapi/studio99-app-generate-api-openapi.yml
- filename: studio99-app-library-api-openapi.yml
  format: yaml
  label: Studio99 Library API
  slug: studio99-app-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studio99-app/openapi/studio99-app-library-api-openapi.yml
- filename: studio99-app-meta-api-openapi.yml
  format: yaml
  label: Studio99 Meta API
  slug: studio99-app-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studio99-app/openapi/studio99-app-meta-api-openapi.yml
- filename: studio99-app-render-api-openapi.yml
  format: yaml
  label: Studio99 Render API
  slug: studio99-app-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studio99-app/openapi/studio99-app-render-api-openapi.yml
consequence_counts:
  read: 7
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Studio99 Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Studio99 exposes 9 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Studio99
provider_slug: studio99-app
slug: studio99-app-agentic-access
source_filename: studio99-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/studio99-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 2\n    connected: 7\n  by_consequence:\n    write: 2\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /generate\n  method: post\n  operationId: generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /render\n  method: post\n  operationId: render\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fonts\n  method: get\n  operationId: listFonts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/search\n  method: get\n  operationId: searchLibrary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/{id}\n  method: get\n  operationId: getLibraryItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/{id}/download\n  method: get\n  operationId: downloadLibraryItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/{id}/render-svg\n  method: get\n  operationId: renderLibraryItemSvg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capabilities\n  method: get\n  operationId: capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/studio99-app/agentic-access/studio99-app-agentic-access.yml
summary_line: 9 operations · 2 acting
tags:
- Typography
- Calligraphy
- Design Editor
- Indian Scripts
- Templates
---
