---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 7
api_specs:
- filename: fuxux-com-accounts-api-openapi.yml
  format: yaml
  label: Fuxux Accounts API
  slug: fuxux-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuxux-com/openapi/fuxux-com-accounts-api-openapi.yml
- filename: fuxux-com-ai-api-openapi.yml
  format: yaml
  label: Fuxux AI API
  slug: fuxux-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuxux-com/openapi/fuxux-com-ai-api-openapi.yml
- filename: fuxux-com-analytics-api-openapi.yml
  format: yaml
  label: Fuxux Analytics API
  slug: fuxux-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuxux-com/openapi/fuxux-com-analytics-api-openapi.yml
- filename: fuxux-com-dashboard-api-openapi.yml
  format: yaml
  label: Fuxux Dashboard API
  slug: fuxux-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuxux-com/openapi/fuxux-com-dashboard-api-openapi.yml
- filename: fuxux-com-media-api-openapi.yml
  format: yaml
  label: Fuxux Media API
  slug: fuxux-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuxux-com/openapi/fuxux-com-media-api-openapi.yml
- filename: fuxux-com-posts-api-openapi.yml
  format: yaml
  label: Fuxux Posts API
  slug: fuxux-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuxux-com/openapi/fuxux-com-posts-api-openapi.yml
- filename: fuxux-com-settings-api-openapi.yml
  format: yaml
  label: Fuxux Settings API
  slug: fuxux-com-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuxux-com/openapi/fuxux-com-settings-api-openapi.yml
- filename: fuxux-com-usage-api-openapi.yml
  format: yaml
  label: Fuxux Usage API
  slug: fuxux-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuxux-com/openapi/fuxux-com-usage-api-openapi.yml
consequence_counts:
  read: 7
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fuxux Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Fuxux exposes 14 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fuxux
provider_slug: fuxux-com
slug: fuxux-com-agentic-access
source_filename: fuxux-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/fuxux-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 7\n    acting: 7\n  by_consequence:\n    read: 7\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/dashboard\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/usage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/posts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/posts\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/posts/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/posts/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/posts/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/posts/{id}/retry\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai/generate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /api/analytics\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/media/upload\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/media/presign\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/settings/profile\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fuxux-com/agentic-access/fuxux-com-agentic-access.yml
summary_line: 14 operations · 7 acting
tags:
- Social Media Scheduler
- Creator Tools
- AI Captions
- Cross-Posting
- Multi-Platform Publishing
- Small Teams
---
