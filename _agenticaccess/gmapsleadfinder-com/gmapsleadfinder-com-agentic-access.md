---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 7
api_specs:
- filename: gmapsleadfinder-com-jobs-api-openapi.yml
  format: yaml
  label: GMaps Lead Finder Jobs API
  slug: gmapsleadfinder-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmapsleadfinder-com/openapi/gmapsleadfinder-com-jobs-api-openapi.yml
- filename: gmapsleadfinder-com-mcp-api-openapi.yml
  format: yaml
  label: GMaps Lead Finder MCP API
  slug: gmapsleadfinder-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmapsleadfinder-com/openapi/gmapsleadfinder-com-mcp-api-openapi.yml
- filename: gmapsleadfinder-com-me-api-openapi.yml
  format: yaml
  label: GMaps Lead Finder Me API
  slug: gmapsleadfinder-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmapsleadfinder-com/openapi/gmapsleadfinder-com-me-api-openapi.yml
- filename: gmapsleadfinder-com-photo-jobs-api-openapi.yml
  format: yaml
  label: GMaps Lead Finder Photo Jobs API
  slug: gmapsleadfinder-com-photo-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmapsleadfinder-com/openapi/gmapsleadfinder-com-photo-jobs-api-openapi.yml
- filename: gmapsleadfinder-com-review-jobs-api-openapi.yml
  format: yaml
  label: GMaps Lead Finder Review Jobs API
  slug: gmapsleadfinder-com-review-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmapsleadfinder-com/openapi/gmapsleadfinder-com-review-jobs-api-openapi.yml
consequence_counts:
  read: 7
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GMaps Lead Finder Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'GMaps Lead Finder exposes 11 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GMaps Lead Finder
provider_slug: gmapsleadfinder-com
slug: gmapsleadfinder-com-agentic-access
source_filename: gmapsleadfinder-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/gmapsleadfinder-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 4\n    connected: 7\n  by_consequence:\n    write: 4\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/jobs\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jobs/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/{id}/results\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/review-jobs\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/review-jobs/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/review-jobs/{id}/results\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/photo-jobs\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/photo-jobs/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/photo-jobs/{id}/results\n  method:\
  \ get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gmapsleadfinder-com/agentic-access/gmapsleadfinder-com-agentic-access.yml
summary_line: 11 operations · 4 acting
tags:
- Maps Scraper
- Data Enrichment
---
