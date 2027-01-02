---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 24
api_specs:
- filename: flashdata-dev-data-queries-api-openapi.yml
  format: yaml
  label: FlashData Google Search and YouTube Data API
  slug: flashdata-dev-data-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-data-queries-api-openapi.yml
- filename: flashdata-dev-agent-connections-api-openapi.yml
  format: yaml
  label: FlashData Agent Connections API
  slug: flashdata-dev-agent-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-agent-connections-api-openapi.yml
- filename: flashdata-dev-api-keys-api-openapi.yml
  format: yaml
  label: FlashData API Keys API
  slug: flashdata-dev-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-api-keys-api-openapi.yml
- filename: flashdata-dev-bulk-jobs-api-openapi.yml
  format: yaml
  label: FlashData Bulk Jobs API
  slug: flashdata-dev-bulk-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-bulk-jobs-api-openapi.yml
- filename: flashdata-dev-catalog-api-openapi.yml
  format: yaml
  label: FlashData Catalog API
  slug: flashdata-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-catalog-api-openapi.yml
- filename: flashdata-dev-credits-api-openapi.yml
  format: yaml
  label: FlashData Credits API
  slug: flashdata-dev-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-credits-api-openapi.yml
- filename: flashdata-dev-jobs-api-openapi.yml
  format: yaml
  label: FlashData Jobs API
  slug: flashdata-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-jobs-api-openapi.yml
- filename: flashdata-dev-system-api-openapi.yml
  format: yaml
  label: FlashData System API
  slug: flashdata-dev-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-system-api-openapi.yml
consequence_counts:
  read: 24
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FlashData Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 34
overview: 'FlashData exposes 34 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FlashData
provider_slug: flashdata-dev
slug: flashdata-dev-agentic-access
source_filename: flashdata-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/flashdata-dev-agent-connections-api-openapi.yml, openapi/flashdata-dev-api-keys-api-openapi.yml,\n  openapi/flashdata-dev-bulk-jobs-api-openapi.yml, openapi/flashdata-dev-catalog-api-openapi.yml,\n  openapi/flashdata-dev-credits-api-openapi.yml, openapi/flashdata-dev-data-queries-api-openapi.yml,\n  openapi/flashdata-dev-jobs-api-openapi.yml, openapi/flashdata-dev-system-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 24\n    acting: 10\n  by_consequence:\n    read: 24\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /agent-connections/capabilities\n  method: get\n  operationId: getAgentCapabilities\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-connections/registrations\n  method: post\n  operationId: registerAgentConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-connections/{connectionId}\n  method: get\n  operationId: getTemporaryAgentConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-connections/{connectionId}/identity\n  method: get\n  operationId: getAgentConnectionIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /agent-connections/{connectionId}/onboarding\n  method: get\n  operationId: getAgentOnboardingStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-connections/{connectionId}/claims\n  method: post\n  operationId: createAgentClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-connections/{connectionId}/handoff\n  method: post\n  operationId: deliverAgentHandoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /agent-connections/{connectionId}/handoff/ack\n  method: post\n  operationId: acknowledgeAgentHandoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-access/identity\n  method: get\n  operationId: getApiKeyIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-access\n  method: get\n  operationId: getApiAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk-jobs\n  method: get\n  operationId: listBulkJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk-jobs\n  method: post\n  operationId: createBulkJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk-jobs/{bulkId}\n  method: get\n  operationId: getBulkJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk-jobs/{bulkId}\n  method: patch\n  operationId: updateBulkJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk-jobs/{bulkId}\n  method:\
  \ delete\n  operationId: cancelBulkJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk-jobs/{bulkId}/start\n  method: post\n  operationId: startBulkJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk-jobs/{bulkId}/pause\n  method: post\n  operationId: pauseBulkJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /bulk-jobs/{bulkId}/resume\n  method: post\n  operationId: resumeBulkJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk-jobs/{bulkId}/results\n  method: get\n  operationId: downloadBulkJobManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk-jobs/{bulkId}/results/{partNumber}\n  method: get\n  operationId: downloadBulkJobPart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/sources\n  method: get\n  operationId: listPublicDataSources\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plans\n  method: get\n  operationId: listPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /legal/current\n  method: get\n  operationId: getCurrentLegalVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-access/balance\n  method: get\n  operationId: getApiAccessBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-access/pricing\n  method: get\n  operationId: getApiAccessPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-access/limits\n  method: get\n\
  \  operationId: getApiAccessLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getApiKeyUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/queries/realtime\n  method: post\n  operationId: queryRealtime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/queries\n  method: post\n  operationId: queryAsync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/queries/batch\n  method: post\n  operationId: queryBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /jobs/{jobId}\n  method: get\n  operationId: getConsoleJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{jobId}/results\n  method: get\n  operationId: downloadJobResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: getPublicStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/flashdata-dev/agentic-access/flashdata-dev-agentic-access.yml
summary_line: 34 operations · 10 acting
tags:
- SERP
- Video Metadata
- Media Download
- Cloud Storage
- Developer Tools
- AI Agents
- Google Search
- YouTube
- Transcripts
- Captions
- MCP
- Agent Skills
---
