---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 2
api_specs:
- filename: scholar-sidekick-com-checks-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Checks API
  slug: scholar-sidekick-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-checks-api-openapi.yml
- filename: scholar-sidekick-com-export-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Export API
  slug: scholar-sidekick-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-export-api-openapi.yml
- filename: scholar-sidekick-com-format-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Format API
  slug: scholar-sidekick-com-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-format-api-openapi.yml
- filename: scholar-sidekick-com-health-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Health API
  slug: scholar-sidekick-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-health-api-openapi.yml
- filename: scholar-sidekick-com-resolve-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Resolve API
  slug: scholar-sidekick-com-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-resolve-api-openapi.yml
- filename: scholar-sidekick-com-styles-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Styles API
  slug: scholar-sidekick-com-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-styles-api-openapi.yml
- filename: scholar-sidekick-com-verify-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Verify API
  slug: scholar-sidekick-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-verify-api-openapi.yml
consequence_counts:
  read: 2
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Scholar Sidekick Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Scholar Sidekick exposes 12 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Scholar Sidekick
provider_slug: scholar-sidekick-com
slug: scholar-sidekick-com-agentic-access
source_filename: scholar-sidekick-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/scholar-sidekick-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 2\n    acting: 10\n  by_consequence:\n    read: 2\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/detect\n  method: post\n  operationId: detectCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/lookup\n  method: post\n  operationId: lookupCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/format\n  method: post\n  operationId: formatCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/format-items\n  method: post\n  operationId: formatItemsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/format/stream\n  method: post\n  operationId: formatStreamCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/retraction-check\n  method: post\n  operationId: retractionCheckCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/oa-check\n  method: post\n  operationId: oaCheckCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/export\n  method: post\n  operationId: exportCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/verify\n  method: post\n  operationId: verifyCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/audit\n  method: post\n  operationId: auditCreate\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/csl/styles\n  method: get\n  operationId: cslStylesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/scholar-sidekick-com/agentic-access/scholar-sidekick-com-agentic-access.yml
summary_line: 12 operations · 10 acting
tags:
- Citations
- Academic
- Tools
- Free
- Open Source
---
