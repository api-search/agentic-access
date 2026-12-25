---
acting_count: 0
action_class_counts:
  connected: 2
api_specs:
- filename: trackingplan-export-api-openapi.yml
  format: yaml
  label: Trackingplan Export API
  slug: trackingplan-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackingplan/openapi/trackingplan-export-api-openapi.yml
- filename: trackingplan-status-by-day-and-provider-api-openapi.yml
  format: yaml
  label: Trackingplan Status By Day And Provider API
  slug: trackingplan-status-by-day-and-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackingplan/openapi/trackingplan-status-by-day-and-provider-api-openapi.yml
consequence_counts:
  read: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Trackingplan Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 2
overview: 'Trackingplan exposes 2 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Trackingplan
provider_slug: trackingplan
slug: trackingplan-agentic-access
source_filename: trackingplan-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/trackingplan-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 2\n  by_action_class:\n    connected: 2\n  by_consequence:\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /public/export/v1\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/status_by_day_and_provider/v1\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/trackingplan/agentic-access/trackingplan-agentic-access.yml
summary_line: 2 operations
tags:
- Company
- Analytics
- Data Quality
- Tracking
- Monitoring
- Marketing
- Privacy
- Consent Management
---
