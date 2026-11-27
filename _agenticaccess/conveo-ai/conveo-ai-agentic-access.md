---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: conveo-ai-interviews-api-openapi.yml
  format: yaml
  label: Conveo Interviews API
  slug: conveo-ai-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conveo-ai/openapi/conveo-ai-interviews-api-openapi.yml
- filename: conveo-ai-studies-api-openapi.yml
  format: yaml
  label: Conveo Studies API
  slug: conveo-ai-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conveo-ai/openapi/conveo-ai-studies-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Conveo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Conveo exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Conveo
provider_slug: conveo-ai
slug: conveo-ai-agentic-access
source_filename: conveo-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/conveo-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /studies\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /studies/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /studies/{studyId}/interviews\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interviews/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/conveo-ai/agentic-access/conveo-ai-agentic-access.yml
summary_line: 4 operations
tags:
- Company
- Artificial Intelligence
- Qualitative Research
- Market Research
- Customer Interviews
- Consumer Insights
- MCP
---
