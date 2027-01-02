---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: shotlee-app-blog-api-openapi.yml
  format: yaml
  label: Shotlee Blog API
  slug: shotlee-app-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlee-app/openapi/shotlee-app-blog-api-openapi.yml
- filename: shotlee-app-health-api-openapi.yml
  format: yaml
  label: Shotlee Health API
  slug: shotlee-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlee-app/openapi/shotlee-app-health-api-openapi.yml
- filename: shotlee-app-llms-txt-api-openapi.yml
  format: yaml
  label: Shotlee Llms.txt API
  slug: shotlee-app-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlee-app/openapi/shotlee-app-llms-txt-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Shotlee Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Shotlee exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Shotlee
provider_slug: shotlee-app
slug: shotlee-app-agentic-access
source_filename: shotlee-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/shotlee-app-openapi-www.json, openapi/shotlee-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/blog/rss\n  method: get\n  operationId: getBlogFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blog/{slug}\n  method: get\n  operationId:\
  \ getBlogPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/blog/rss\n  method: get\n  operationId: getBlogFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blog/{slug}\n  method: get\n  operationId: getBlogPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/shotlee-app/agentic-access/shotlee-app-agentic-access.yml
summary_line: 8 operations
tags:
- Health
- Tracking
- GLP-1
- Peptide
- Mobile
---
