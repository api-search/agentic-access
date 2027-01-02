---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: vultax-com-iq-api-openapi.yml
  format: yaml
  label: Vultax Research Iq API
  slug: vultax-com-iq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vultax-com/openapi/vultax-com-iq-api-openapi.yml
- filename: vultax-com-metadata-api-openapi.yml
  format: yaml
  label: Vultax Research Metadata API
  slug: vultax-com-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vultax-com/openapi/vultax-com-metadata-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vultax Research Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Vultax Research exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vultax Research
provider_slug: vultax-com
slug: vultax-com-agentic-access
source_filename: vultax-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/vultax-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/iq\n  method: get\n  operationId: getIqBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/iq/{pair}\n  method: get\n  operationId: getIq\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/iq/{pair}/history\n  method: get\n  operationId: getIqHistory\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/iq/{pair}/changes\n  method: get\n  operationId: getIqChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metadata\n  method: get\n  operationId: getMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vultax-com/agentic-access/vultax-com-agentic-access.yml
summary_line: 5 operations
tags:
- Prediction Markets
- Crypto Research
- Regulatory Intelligence
- Market Analytics
- Data Archive
- Research Tools
---
