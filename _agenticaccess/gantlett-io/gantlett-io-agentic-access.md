---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 8
api_specs:
- filename: gantlett-io-briefings-md-api-openapi.yml
  format: yaml
  label: Gantlett Systems Inc. Briefings.md API
  slug: gantlett-io-briefings-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gantlett-io/openapi/gantlett-io-briefings-md-api-openapi.yml
- filename: gantlett-io-docs-api-openapi.yml
  format: yaml
  label: Gantlett Systems Inc. Docs API
  slug: gantlett-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gantlett-io/openapi/gantlett-io-docs-api-openapi.yml
- filename: gantlett-io-seam-pilot-md-api-openapi.yml
  format: yaml
  label: Gantlett Systems Inc. Seam Pilot.md API
  slug: gantlett-io-seam-pilot-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gantlett-io/openapi/gantlett-io-seam-pilot-md-api-openapi.yml
- filename: gantlett-io-xray-api-openapi.yml
  format: yaml
  label: Gantlett Systems Inc. Xray API
  slug: gantlett-io-xray-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gantlett-io/openapi/gantlett-io-xray-api-openapi.yml
- filename: gantlett-io-a2a-api-openapi.yml
  format: yaml
  label: Gantlett Systems Inc. A2a API
  slug: gantlett-io-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gantlett-io/openapi/gantlett-io-a2a-api-openapi.yml
- filename: gantlett-io-mcp-api-openapi.yml
  format: yaml
  label: Gantlett Systems Inc. MCP API
  slug: gantlett-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gantlett-io/openapi/gantlett-io-mcp-api-openapi.yml
consequence_counts:
  physical: 2
  read: 8
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Gantlett Systems Inc. Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/a2a
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/a2a
operation_count: 12
overview: 'Gantlett Systems Inc. exposes 12 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 2 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gantlett Systems Inc.
provider_slug: gantlett-io
slug: gantlett-io-agentic-access
source_filename: gantlett-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/gantlett-io-openapi.yml, openapi/gantlett-io-sophialabs-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 8\n    acting: 4\n  by_consequence:\n    read: 8\n    write: 2\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: get\n  operationId: discoverMcpServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: invokeMcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/a2a\n  method: post\n  operationId: invokeA2aJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /seam-pilot.md\n  method: get\n  operationId: getSeamPilotMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /briefings.md\n  method: get\n  operationId: listExecutiveBriefingsMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n\
  \  method: get\n  operationId: discoverMcpServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: invokeMcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/a2a\n  method: post\n  operationId: invokeA2aJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /docs/specs/capabilities.md\n  method: get\n  operationId:\
  \ getNomosCapabilitiesMapMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/xray\n  method: get\n  operationId: xrayGitHubRepository\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /xray/github.com/{owner}/{repo}.md\n  method: get\n  operationId: xrayGitHubRepositoryMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/xray/badge/{owner}/{repo}.svg\n  method: get\n  operationId: getXrayRepoBadgeSvg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gantlett-io/agentic-access/gantlett-io-agentic-access.yml
summary_line: 12 operations · 4 acting
tags:
- Company
- AI Governance
- AI Coding Agents
- Code Quality
- Static Analysis
- MCP
- Developer Tools
- Open Source
---
