---
acting_count: 0
action_class_counts:
  connected: 3
api_specs:
- filename: noso-labs-noso-api-api-openapi.yml
  format: yaml
  label: Noso Labs Noso API
  slug: noso-labs-noso-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noso-labs/openapi/noso-labs-noso-api-api-openapi.yml
consequence_counts:
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Noso Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'Noso Labs exposes 3 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Noso Labs
provider_slug: noso-labs
slug: noso-labs-agentic-access
source_filename: noso-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/noso-labs-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 3\n  by_consequence:\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/followups\n  method: get\n  operationId: list_followups_v1_followups_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/followups/{followup_id}\n  method: get\n  operationId: get_followup_v1_followups__followup_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/outcomes\n\
  \  method: get\n  operationId: list_outcomes_v1_outcomes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/noso-labs/agentic-access/noso-labs-agentic-access.yml
summary_line: 3 operations
tags:
- Artificial Intelligence
- Home Services
- HVAC
- Plumbing
- Trade
- Customer Follow-up
- Service Automation
- CRM Integration
---
