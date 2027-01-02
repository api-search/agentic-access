---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: prompeteer-ai-ai-visibility-api-openapi.yml
  format: yaml
  label: Mantar Ai Visibility API
  slug: prompeteer-ai-ai-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-ai-visibility-api-openapi.yml
- filename: prompeteer-ai-beacon-site-check-api-openapi.yml
  format: yaml
  label: Mantar Beacon Site check API
  slug: prompeteer-ai-beacon-site-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-beacon-site-check-api-openapi.yml
- filename: prompeteer-ai-enhance-api-openapi.yml
  format: yaml
  label: Mantar Enhance API
  slug: prompeteer-ai-enhance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-enhance-api-openapi.yml
- filename: prompeteer-ai-generate-api-openapi.yml
  format: yaml
  label: Mantar Generate API
  slug: prompeteer-ai-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-generate-api-openapi.yml
- filename: prompeteer-ai-health-api-openapi.yml
  format: yaml
  label: Mantar Health API
  slug: prompeteer-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-health-api-openapi.yml
- filename: prompeteer-ai-score-api-openapi.yml
  format: yaml
  label: Mantar Score API
  slug: prompeteer-ai-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-score-api-openapi.yml
consequence_counts:
  read: 4
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mantar Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Mantar exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mantar
provider_slug: prompeteer-ai
slug: prompeteer-ai-agentic-access
source_filename: prompeteer-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/prompeteer-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 4\n    acting: 4\n  by_consequence:\n    read: 4\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /generate\n  method: post\n  operationId: generatePrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /score\n  method: post\n  operationId: scorePrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enhance\n  method: post\n  operationId: enhancePrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/beacon/check\n  method: get\n  operationId: beaconGetPublicSiteReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/beacon/check\n\
  \  method: post\n  operationId: beaconStartPublicSiteCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/beacon/check/events\n  method: get\n  operationId: beaconPublicSiteCheckEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai-visibility/check/{domain}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/prompeteer-ai/agentic-access/prompeteer-ai-agentic-access.yml
summary_line: 8 operations · 4 acting
tags:
- Artificial Intelligence
- Software-as-a-Service
- Productivity
- Automation
- Business
---
