---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 4
api_specs:
- filename: linkinseconds-com-analytics-api-openapi.yml
  format: yaml
  label: Link in Seconds Analytics API
  slug: linkinseconds-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkinseconds-com/openapi/linkinseconds-com-analytics-api-openapi.yml
- filename: linkinseconds-com-links-api-openapi.yml
  format: yaml
  label: Link in Seconds Links API
  slug: linkinseconds-com-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkinseconds-com/openapi/linkinseconds-com-links-api-openapi.yml
- filename: linkinseconds-com-status-api-openapi.yml
  format: yaml
  label: Link in Seconds Status API
  slug: linkinseconds-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkinseconds-com/openapi/linkinseconds-com-status-api-openapi.yml
- filename: linkinseconds-com-uploads-api-openapi.yml
  format: yaml
  label: Link in Seconds Uploads API
  slug: linkinseconds-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkinseconds-com/openapi/linkinseconds-com-uploads-api-openapi.yml
consequence_counts:
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Link in Seconds Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Link in Seconds exposes 6 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Link in Seconds
provider_slug: linkinseconds-com
slug: linkinseconds-com-agentic-access
source_filename: linkinseconds-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/linkinseconds-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 2\n    connected: 4\n  by_consequence:\n    write: 2\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /uploads\n  method: post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/complete\n  method: post\n  operationId: completeUpload\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /links\n  method: get\n  operationId: listLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /links/{slug}/analytics\n  method: get\n  operationId: getLinkAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics\n  method: get\n  operationId: getAccountAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/linkinseconds-com/agentic-access/linkinseconds-com-agentic-access.yml
summary_line: 6 operations · 2 acting
tags:
- File Sharing
- Link Management
- Software-as-a-Service
- Cloud Storage
- Productivity
---
