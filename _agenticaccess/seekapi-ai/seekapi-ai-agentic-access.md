---
acting_count: 0
action_class_counts:
  connected: 3
api_specs:
- filename: seekapi-ai-china-supply-check-api-openapi.yml
  format: yaml
  label: SeekAPI Technology Limited China Supply Check API
  slug: seekapi-ai-china-supply-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seekapi-ai/openapi/seekapi-ai-china-supply-check-api-openapi.yml
- filename: seekapi-ai-for-agents-api-openapi.yml
  format: yaml
  label: SeekAPI Technology Limited For Agents API
  slug: seekapi-ai-for-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seekapi-ai/openapi/seekapi-ai-for-agents-api-openapi.yml
- filename: seekapi-ai-well-known-api-openapi.yml
  format: yaml
  label: SeekAPI Technology Limited .well Known API
  slug: seekapi-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seekapi-ai/openapi/seekapi-ai-well-known-api-openapi.yml
consequence_counts:
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SeekAPI Technology Limited Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'SeekAPI Technology Limited exposes 3 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SeekAPI Technology Limited
provider_slug: seekapi-ai
slug: seekapi-ai-agentic-access
source_filename: seekapi-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/seekapi-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 3\n  by_consequence:\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /china-supply-check/sample.json\n  method: get\n  operationId: readPublicSupplierExample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/csc-commercial-truth.json\n  method: get\n  operationId: readCurrentPublicContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /for-agents/agent-services.json\n  method: get\n  operationId: readAgentManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/seekapi-ai/agentic-access/seekapi-ai-agentic-access.yml
summary_line: 3 operations
tags:
- Company
- Procurement
- China
- Artificial Intelligence
- Supply Chain
---
