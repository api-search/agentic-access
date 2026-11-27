---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 3
api_specs:
- filename: crayonz-ai-design-pipeline-api-openapi.yml
  format: yaml
  label: Crayonz Design Pipeline API
  slug: crayonz-ai-design-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crayonz-ai/openapi/crayonz-ai-design-pipeline-api-openapi.yml
- filename: crayonz-ai-designs-api-openapi.yml
  format: yaml
  label: Crayonz Designs API
  slug: crayonz-ai-designs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crayonz-ai/openapi/crayonz-ai-designs-api-openapi.yml
- filename: crayonz-ai-photoshoot-api-openapi.yml
  format: yaml
  label: Crayonz Photoshoot API
  slug: crayonz-ai-photoshoot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crayonz-ai/openapi/crayonz-ai-photoshoot-api-openapi.yml
- filename: crayonz-ai-virtual-try-on-api-openapi.yml
  format: yaml
  label: Crayonz Virtual Try-On API
  slug: crayonz-ai-virtual-try-on-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crayonz-ai/openapi/crayonz-ai-virtual-try-on-api-openapi.yml
consequence_counts:
  read: 3
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Crayonz Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Crayonz exposes 13 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Crayonz
provider_slug: crayonz-ai
slug: crayonz-ai-agentic-access
source_filename: crayonz-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/crayonz-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 10\n    connected: 3\n  by_consequence:\n    write: 10\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/design/custom\n  method: post\n  operationId: design_pipeline_custom\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mockup/render\n  method: post\n  operationId: design_pipeline_mockup\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/quality/score\n  method: post\n  operationId: design_pipeline_score\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/photoshoot/v3/generate\n  method: post\n  operationId: design_pipeline_photoshoot_model\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/photoshoot/v3/generate-product\n\
  \  method: post\n  operationId: design_pipeline_photoshoot_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/photoshoot/recommend-vibes\n  method: post\n  operationId: design_pipeline_photoshoot_vibes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/designs\n  method: get\n  operationId: design_pipeline_library\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/{job_id}\n  method: get\n  operationId:\
  \ design_pipeline_job\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/try-on\n  method: post\n  operationId: vto_try_on\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/try-on/variations\n  method: post\n  operationId: vto_variations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/size-recommendation\n  method: post\n  operationId: vto_size_recommendation\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/complete-outfit\n  method: post\n  operationId: vto_complete_outfit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{taskId}\n  method: get\n  operationId: vto_task_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/crayonz-ai/agentic-access/crayonz-ai-agentic-access.yml
summary_line: 13 operations · 10 acting
tags:
- Company
- Custom Apparel
- Print on Demand
- Merchandise
- AI Image Generation
- Design
- Marketplace
- E-Commerce
- India
---
