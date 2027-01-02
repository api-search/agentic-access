---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 7
api_specs:
- filename: solink-cameras-api-openapi.yml
  format: yaml
  label: Solink Cameras API
  slug: solink-cameras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solink/openapi/solink-cameras-api-openapi.yml
- filename: solink-devices-api-openapi.yml
  format: yaml
  label: Solink Devices API
  slug: solink-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solink/openapi/solink-devices-api-openapi.yml
- filename: solink-events-api-openapi.yml
  format: yaml
  label: Solink Events API
  slug: solink-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solink/openapi/solink-events-api-openapi.yml
- filename: solink-oauth-api-openapi.yml
  format: yaml
  label: Solink OAuth API
  slug: solink-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solink/openapi/solink-oauth-api-openapi.yml
- filename: solink-reports-api-openapi.yml
  format: yaml
  label: Solink Reports API
  slug: solink-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solink/openapi/solink-reports-api-openapi.yml
- filename: solink-sites-api-openapi.yml
  format: yaml
  label: Solink Sites API
  slug: solink-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solink/openapi/solink-sites-api-openapi.yml
- filename: solink-video-api-openapi.yml
  format: yaml
  label: Solink Video API
  slug: solink-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solink/openapi/solink-video-api-openapi.yml
consequence_counts:
  read: 7
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Solink Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Solink exposes 8 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Solink
provider_slug: solink
slug: solink-agentic-access
source_filename: solink-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: generated\nsource: openapi/solink-api-prod-us-west-2-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 7\n    acting: 1\n  by_consequence:\n    read: 7\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /cameras\n  method: get\n  operationId: get_new-endpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cameras/{cameraId}/snapshot\n  method: get\n  operationId: get_cameras{cameraId}snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /devices\n  method: get\n  operationId: get_devices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: get-events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: create-access-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports\n  method: get\n  operationId: get-reports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites\n  method: get\n\
  \  operationId: get_sites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /video/link\n  method: get\n  operationId: get_videolink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/solink/agentic-access/solink-agentic-access.yml
summary_line: 8 operations · 1 acting
tags:
- Company
- Video Surveillance
- Artificial Intelligence
- Analytics
- Security
---
