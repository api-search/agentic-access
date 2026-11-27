---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 3
api_specs:
- filename: ocolo-io-guidance-api-openapi.yml
  format: yaml
  label: OCOLO Guidance API
  slug: ocolo-io-guidance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocolo-io/openapi/ocolo-io-guidance-api-openapi.yml
- filename: ocolo-io-openapi-json-api-openapi.yml
  format: yaml
  label: OCOLO Openapi.json API
  slug: ocolo-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocolo-io/openapi/ocolo-io-openapi-json-api-openapi.yml
- filename: ocolo-io-project-requests-api-openapi.yml
  format: yaml
  label: OCOLO Project Requests API
  slug: ocolo-io-project-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocolo-io/openapi/ocolo-io-project-requests-api-openapi.yml
consequence_counts:
  read: 3
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OCOLO Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'OCOLO exposes 4 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OCOLO
provider_slug: ocolo-io
slug: ocolo-io-agentic-access
source_filename: ocolo-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/ocolo-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    acting: 1\n    connected: 3\n  by_consequence:\n    write: 1\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/project-requests/\n  method: post\n  operationId: submitProjectRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/project-requests/{request_id}/\n  method: get\n  operationId: getProjectRequestStatus\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/guidance/\n  method: get\n  operationId: getBrokerGuidance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ocolo-io/agentic-access/ocolo-io-agentic-access.yml
summary_line: 4 operations · 1 acting
tags:
- Colocation
- Data Center Marketplace
- Enterprise IT
- Wholesale Capacity Data
- Ordering Portal Licensing
- Bid Management
---
