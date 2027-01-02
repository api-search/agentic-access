---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: normstack-io-attestations-api-openapi.yml
  format: yaml
  label: NormStack Attestations API
  slug: normstack-io-attestations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-attestations-api-openapi.yml
- filename: normstack-io-badge-api-openapi.yml
  format: yaml
  label: NormStack Badge API
  slug: normstack-io-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-badge-api-openapi.yml
- filename: normstack-io-crawl-api-openapi.yml
  format: yaml
  label: NormStack Crawl API
  slug: normstack-io-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-crawl-api-openapi.yml
- filename: normstack-io-health-api-openapi.yml
  format: yaml
  label: NormStack Health API
  slug: normstack-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-health-api-openapi.yml
- filename: normstack-io-mcp-api-openapi.yml
  format: yaml
  label: NormStack MCP API
  slug: normstack-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-mcp-api-openapi.yml
- filename: normstack-io-pipeline-api-openapi.yml
  format: yaml
  label: NormStack Pipeline API
  slug: normstack-io-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-pipeline-api-openapi.yml
- filename: normstack-io-scan-api-openapi.yml
  format: yaml
  label: NormStack Scan API
  slug: normstack-io-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-scan-api-openapi.yml
- filename: normstack-io-well-known-api-openapi.yml
  format: yaml
  label: NormStack .well Known API
  slug: normstack-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-well-known-api-openapi.yml
consequence_counts:
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NormStack Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'NormStack exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NormStack
provider_slug: normstack-io
slug: normstack-io-agentic-access
source_filename: normstack-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/normstack-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 4\n    connected: 5\n  by_consequence:\n    write: 4\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/scan\n  method: post\n  operationId: scanWebsite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/crawl\n  method: post\n  operationId: crawlWebsite\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pipeline/gate\n  method: post\n  operationId: runPipelineComplianceGate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/attestations/{id}/verify\n  method: get\n  operationId: verifyReleaseAttestation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/badge/{domain}.svg\n  method: get\n  operationId: getComplianceBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/mcp.json\n  method: get\n  operationId: getMcpServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: getA2aAgentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/normstack-io/agentic-access/normstack-io-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Company
- Compliance
- Accessibility
- WCAG
- GDPR
- Security
- AI Act
- MCP
- CI/CD
---
