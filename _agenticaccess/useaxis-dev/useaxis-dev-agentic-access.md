---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 8
api_specs:
- filename: useaxis-dev-account-api-openapi.yml
  format: yaml
  label: Axis Account API
  slug: useaxis-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-account-api-openapi.yml
- filename: useaxis-dev-jobs-api-openapi.yml
  format: yaml
  label: Axis Jobs API
  slug: useaxis-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-jobs-api-openapi.yml
- filename: useaxis-dev-locks-api-openapi.yml
  format: yaml
  label: Axis Locks API
  slug: useaxis-dev-locks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-locks-api-openapi.yml
- filename: useaxis-dev-mcp-api-openapi.yml
  format: yaml
  label: Axis MCP API
  slug: useaxis-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-mcp-api-openapi.yml
- filename: useaxis-dev-search-api-openapi.yml
  format: yaml
  label: Axis Search API
  slug: useaxis-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-search-api-openapi.yml
- filename: useaxis-dev-team-api-openapi.yml
  format: yaml
  label: Axis Team API
  slug: useaxis-dev-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-team-api-openapi.yml
consequence_counts:
  read: 8
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Axis Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Axis exposes 15 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Axis
provider_slug: useaxis-dev
slug: useaxis-dev-agentic-access
source_filename: useaxis-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/useaxis-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 8\n    acting: 7\n  by_consequence:\n    read: 8\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/jobs\n  method: get\n  operationId: listJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs\n  method: post\n  operationId: manageJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/locks\n  method: get\n  operationId: listLocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/locks\n  method: post\n  operationId: manageLocks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents\n  method: get\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/notepad\n  method: get\n  operationId: getSharedNotepad\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/notepad\n  method: post\n  operationId: appendSharedNotepad\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sessions/finalize\n  method: post\n  operationId: finalizeSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/search\n  method: post\n  operationId: searchCodebase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/deep-search\n  method: post\n  operationId: deepSearchCodebase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/index\n  method: post\n  operationId: indexCodebase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verify\n  method: get\n  operationId: verifyCredential\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  operationId: getUsageStats\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: callMcpEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/useaxis-dev/agentic-access/useaxis-dev-agentic-access.yml
summary_line: 15 operations · 7 acting
tags:
- Coordination
- Multi-Agent
- Code Search
- Open Source
---
