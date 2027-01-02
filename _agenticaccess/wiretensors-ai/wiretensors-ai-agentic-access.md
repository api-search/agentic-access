---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 9
api_specs:
- filename: wiretensors-ai-categories-api-openapi.yml
  format: yaml
  label: WireTensors Categories API
  slug: wiretensors-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiretensors-ai/openapi/wiretensors-ai-categories-api-openapi.yml
- filename: wiretensors-ai-changes-api-openapi.yml
  format: yaml
  label: WireTensors Changes API
  slug: wiretensors-ai-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiretensors-ai/openapi/wiretensors-ai-changes-api-openapi.yml
- filename: wiretensors-ai-compare-api-openapi.yml
  format: yaml
  label: WireTensors Compare API
  slug: wiretensors-ai-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiretensors-ai/openapi/wiretensors-ai-compare-api-openapi.yml
- filename: wiretensors-ai-estimate-api-openapi.yml
  format: yaml
  label: WireTensors Estimate API
  slug: wiretensors-ai-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiretensors-ai/openapi/wiretensors-ai-estimate-api-openapi.yml
- filename: wiretensors-ai-newsletter-api-openapi.yml
  format: yaml
  label: WireTensors Newsletter API
  slug: wiretensors-ai-newsletter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiretensors-ai/openapi/wiretensors-ai-newsletter-api-openapi.yml
- filename: wiretensors-ai-recommend-api-openapi.yml
  format: yaml
  label: WireTensors Recommend API
  slug: wiretensors-ai-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiretensors-ai/openapi/wiretensors-ai-recommend-api-openapi.yml
- filename: wiretensors-ai-regional-fit-api-openapi.yml
  format: yaml
  label: WireTensors Regional Fit API
  slug: wiretensors-ai-regional-fit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiretensors-ai/openapi/wiretensors-ai-regional-fit-api-openapi.yml
- filename: wiretensors-ai-reviews-api-openapi.yml
  format: yaml
  label: WireTensors Reviews API
  slug: wiretensors-ai-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiretensors-ai/openapi/wiretensors-ai-reviews-api-openapi.yml
- filename: wiretensors-ai-submit-tool-api-openapi.yml
  format: yaml
  label: WireTensors Submit Tool API
  slug: wiretensors-ai-submit-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiretensors-ai/openapi/wiretensors-ai-submit-tool-api-openapi.yml
- filename: wiretensors-ai-tools-api-openapi.yml
  format: yaml
  label: WireTensors Tools API
  slug: wiretensors-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiretensors-ai/openapi/wiretensors-ai-tools-api-openapi.yml
consequence_counts:
  physical: 1
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WireTensors Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/newsletter
operation_count: 12
overview: 'WireTensors exposes 12 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WireTensors
provider_slug: wiretensors-ai
slug: wiretensors-ai-agentic-access
source_filename: wiretensors-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/wiretensors-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 9\n    acting: 3\n  by_consequence:\n    read: 9\n    write: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/tools\n  method: get\n  operationId: searchTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/{slug}\n  method: get\n  operationId: getTool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/compare\n  method:\
  \ get\n  operationId: compareTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/estimate\n  method: get\n  operationId: estimateCost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/regional-fit\n  method: get\n  operationId: regionalFit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/changes\n  method: get\n  operationId: whatChanged\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/recommend\n  method: get\n  operationId: recommendTool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reviews\n  method: get\n  operationId: listReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reviews\n  method: post\n  operationId: submitReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/submit-tool\n  method: post\n  operationId: submitTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/newsletter\n  method: post\n  operationId: subscribeNewsletter\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/wiretensors-ai/agentic-access/wiretensors-ai-agentic-access.yml
summary_line: 12 operations · 3 acting
tags:
- AI Tools
- Tool Reviews
- Productivity
- Coding
- Image Generation
- Video Generation
- SEO
- Meeting Assistants
---
