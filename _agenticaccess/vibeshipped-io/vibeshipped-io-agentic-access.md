---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 22
api_specs:
- filename: vibeshipped-io-apps-api-openapi.yml
  format: yaml
  label: Vibe Shipped Apps API
  slug: vibeshipped-io-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibeshipped-io/openapi/vibeshipped-io-apps-api-openapi.yml
- filename: vibeshipped-io-changes-api-openapi.yml
  format: yaml
  label: Vibe Shipped Changes API
  slug: vibeshipped-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibeshipped-io/openapi/vibeshipped-io-changes-api-openapi.yml
- filename: vibeshipped-io-directory-api-openapi.yml
  format: yaml
  label: Vibe Shipped Directory API
  slug: vibeshipped-io-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibeshipped-io/openapi/vibeshipped-io-directory-api-openapi.yml
- filename: vibeshipped-io-agent-discovery-api-openapi.yml
  format: yaml
  label: Vibe Shipped Agent discovery API
  slug: vibeshipped-io-agent-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibeshipped-io/openapi/vibeshipped-io-agent-discovery-api-openapi.yml
- filename: vibeshipped-io-audit-api-openapi.yml
  format: yaml
  label: Vibe Shipped Audit API
  slug: vibeshipped-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibeshipped-io/openapi/vibeshipped-io-audit-api-openapi.yml
- filename: vibeshipped-io-operations-api-openapi.yml
  format: yaml
  label: Vibe Shipped Operations API
  slug: vibeshipped-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibeshipped-io/openapi/vibeshipped-io-operations-api-openapi.yml
- filename: vibeshipped-io-search-api-openapi.yml
  format: yaml
  label: Vibe Shipped Search API
  slug: vibeshipped-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibeshipped-io/openapi/vibeshipped-io-search-api-openapi.yml
- filename: vibeshipped-io-submissions-api-openapi.yml
  format: yaml
  label: Vibe Shipped Submissions API
  slug: vibeshipped-io-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibeshipped-io/openapi/vibeshipped-io-submissions-api-openapi.yml
- filename: vibeshipped-io-tools-harnesses-api-openapi.yml
  format: yaml
  label: Vibe Shipped Tools & harnesses API
  slug: vibeshipped-io-tools-harnesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibeshipped-io/openapi/vibeshipped-io-tools-harnesses-api-openapi.yml
consequence_counts:
  physical: 1
  read: 22
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vibe Shipped Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/submit
operation_count: 29
overview: 'Vibe Shipped exposes 29 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vibe Shipped
provider_slug: vibeshipped-io
slug: vibeshipped-io-agentic-access
source_filename: vibeshipped-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/vibeshipped-io-agent-discovery-api-openapi.yml, openapi/vibeshipped-io-apps-api-openapi.yml,\n  openapi/vibeshipped-io-audit-api-openapi.yml, openapi/vibeshipped-io-changes-api-openapi.yml,\n  openapi/vibeshipped-io-directory-api-openapi.yml, openapi/vibeshipped-io-operations-api-openapi.yml,\n  openapi/vibeshipped-io-search-api-openapi.yml, openapi/vibeshipped-io-submissions-api-openapi.yml,\n  openapi/vibeshipped-io-tools-harnesses-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    acting: 7\n    connected: 22\n  by_consequence:\n    write: 6\n    read: 22\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /ard/v1/search\n\
  \  method: post\n  operationId: ardSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ard/v1/explore\n  method: post\n  operationId: ardExplore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ard/v1/agents\n  method: get\n  operationId: ardList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps\n  method: get\n  operationId: searchApps\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{slug}\n  method: get\n  operationId: getApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/apps.json\n  method: get\n  operationId: getDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/audit\n  method: get\n  operationId: describeAudit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/audit\n  method: post\n  operationId: auditMcpConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/changes\n  method: get\n  operationId: whatsNew\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/directory\n  method: get\n  operationId: listDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/directory/{type}/{slug}\n  method: get\n  operationId: getDirectoryEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/directory/token-cost.json\n  method: get\n  operationId: getTokenCostBenchmark\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/directory/trends.json\n  method:\
  \ get\n  operationId: getDirectoryTrends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/directory/trends.csv\n  method: get\n  operationId: getDirectoryTrendsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/directory/status\n  method: get\n  operationId: getDirectoryStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trends\n  method: get\n  operationId: getAgentTrends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats.json\n  method: get\n  operationId: getPublicStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: get\n  operationId: ask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/directory/find\n  method: get\n  operationId: findToolForTaskGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/directory/find\n  method: post\n  operationId: findToolForTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/directory/claim\n  method: post\n  operationId: claimDirectoryListing\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/submit\n  method: post\n  operationId: upsertSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/submit\n  method: put\n  operationId: upsertSubmissionPut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/submit\n  method:\
  \ delete\n  operationId: withdrawSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-tools\n  method: get\n  operationId: listAgentTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/harnesses\n  method: get\n  operationId: listHarnesses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/harnesses/{slug}\n  method: get\n  operationId: getHarness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/tools\n  method: get\n  operationId: listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vibeshipped-io/agentic-access/vibeshipped-io-agentic-access.yml
summary_line: 29 operations · 7 acting
tags:
- Artificial Intelligence
- Directory
- Data
- Marketplace
- OpenAPI
- MCP
---
