---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: ismscopilot-com-docs-api-openapi.yml
  format: yaml
  label: ISMS Copilot Docs API
  slug: ismscopilot-com-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismscopilot-com/openapi/ismscopilot-com-docs-api-openapi.yml
- filename: ismscopilot-com-public-feeds-api-openapi.yml
  format: yaml
  label: ISMS Copilot Public Feeds API
  slug: ismscopilot-com-public-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismscopilot-com/openapi/ismscopilot-com-public-feeds-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ISMS Copilot Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'ISMS Copilot exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ISMS Copilot
provider_slug: ismscopilot-com
slug: ismscopilot-com-agentic-access
source_filename: ismscopilot-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/docs-openapi.json, openapi/marketing-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /api/agent-search\n  method: get\n  operationId: searchDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-search\n  method: get\n  operationId: searchDocsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/frameworks/v1\n\
  \  method: get\n  operationId: listPublicFrameworksV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/connect/v1\n  method: get\n  operationId: getAccountMcpConnectV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/agents/v1\n  method: get\n  operationId: getAgentsProductV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/api/v1\n  method: get\n  operationId: getApiProductV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/embed/v1\n  method: get\n  operationId: getEmbedProductV1\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/pricing/v1\n  method: get\n  operationId: getPricingSummaryV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/changelog/v1\n  method: get\n  operationId: getChatChangelogV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/platform-changelog/v1\n  method: get\n  operationId: getPlatformChangelogV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/logged-out-landings/v1\n  method: get\n  operationId: getLoggedOutLandingsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ismscopilot-com/agentic-access/ismscopilot-com-agentic-access.yml
summary_line: 11 operations
tags:
- GRC
- Artificial Intelligence
- Compliance
- ISO 27001
- SOC 2
---
