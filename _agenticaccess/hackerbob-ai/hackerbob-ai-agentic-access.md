---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: hackerbob-ai-nlweb-api-openapi.yml
  format: yaml
  label: Hacker Bob NL Web API
  slug: hackerbob-ai-nlweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackerbob-ai/openapi/hackerbob-ai-nlweb-api-openapi.yml
- filename: hackerbob-ai-public-cve-records-api-openapi.yml
  format: yaml
  label: Hacker Bob Public CVE records API
  slug: hackerbob-ai-public-cve-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackerbob-ai/openapi/hackerbob-ai-public-cve-records-api-openapi.yml
- filename: hackerbob-ai-service-api-openapi.yml
  format: yaml
  label: Hacker Bob Service API
  slug: hackerbob-ai-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackerbob-ai/openapi/hackerbob-ai-service-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hacker Bob Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Hacker Bob exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hacker Bob
provider_slug: hackerbob-ai
slug: hackerbob-ai-agentic-access
source_filename: hackerbob-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hackerbob-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: getAgentApiHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/capabilities\n  method: get\n  operationId: getHackerBobCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sandbox\n  method: get\n  operationId:\
  \ getPublicApiSandbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cve-records\n  method: get\n  operationId: listPublicCveRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cve-records/{recordId}\n  method: get\n  operationId: getPublicCveRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cve-records/batch\n  method: post\n  operationId: batchGetPublicCveRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: get\n  operationId: searchPublicRecordsWithNlweb\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hackerbob-ai/agentic-access/hackerbob-ai-agentic-access.yml
summary_line: 7 operations
tags:
- Company
- Security
- Automation
- CVE
- Offensive Security
---
