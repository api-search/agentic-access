---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 8
api_specs:
- filename: scifig-ai-capabilities-api-openapi.yml
  format: yaml
  label: SciFig Capabilities API
  slug: scifig-ai-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-capabilities-api-openapi.yml
- filename: scifig-ai-charts-api-openapi.yml
  format: yaml
  label: SciFig Charts API
  slug: scifig-ai-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-charts-api-openapi.yml
- filename: scifig-ai-credits-api-openapi.yml
  format: yaml
  label: SciFig Credits API
  slug: scifig-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-credits-api-openapi.yml
- filename: scifig-ai-files-api-openapi.yml
  format: yaml
  label: SciFig Files API
  slug: scifig-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-files-api-openapi.yml
- filename: scifig-ai-flowcharts-api-openapi.yml
  format: yaml
  label: SciFig Flowcharts API
  slug: scifig-ai-flowcharts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-flowcharts-api-openapi.yml
- filename: scifig-ai-images-api-openapi.yml
  format: yaml
  label: SciFig Images API
  slug: scifig-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-images-api-openapi.yml
- filename: scifig-ai-jobs-api-openapi.yml
  format: yaml
  label: SciFig Jobs API
  slug: scifig-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-jobs-api-openapi.yml
- filename: scifig-ai-openapi-json-api-openapi.yml
  format: yaml
  label: SciFig Openapi.json API
  slug: scifig-ai-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-openapi-json-api-openapi.yml
- filename: scifig-ai-openapi-yaml-api-openapi.yml
  format: yaml
  label: SciFig Openapi.yaml API
  slug: scifig-ai-openapi-yaml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-openapi-yaml-api-openapi.yml
- filename: scifig-ai-pricing-api-openapi.yml
  format: yaml
  label: SciFig Pricing API
  slug: scifig-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-pricing-api-openapi.yml
consequence_counts:
  read: 8
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SciFig Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'SciFig exposes 18 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SciFig
provider_slug: scifig-ai
slug: scifig-ai-agentic-access
source_filename: scifig-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/scifig-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    acting: 10\n    connected: 8\n  by_consequence:\n    write: 10\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /images/generations\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - images:generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images/edits\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    scope:\n    - images:edit\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images/text-detections\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - images:edit\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images/upscales\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - images:edit\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images/conversions\n  method: post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - images:convert\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charts/generations\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - charts:generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charts/edits\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - charts:generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /flowcharts/generations\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - flowcharts:generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flowcharts/edits\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - flowcharts:generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - files:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /files/{file_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - jobs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - jobs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - jobs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capabilities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - credits:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.yaml\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/scifig-ai/agentic-access/scifig-ai-agentic-access.yml
summary_line: 18 operations · 10 acting
tags:
- Artificial Intelligence
- Scientific Figures
- Image Generation
- Software-as-a-Service
- Company
---
