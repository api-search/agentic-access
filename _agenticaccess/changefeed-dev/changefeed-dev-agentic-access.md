---
acting_count: 0
action_class_counts:
  connected: 16
api_specs:
- filename: changefeed-dev-contract-check-api-openapi.yml
  format: yaml
  label: API Change Feed Contract Check API
  slug: changefeed-dev-contract-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-contract-check-api-openapi.yml
- filename: changefeed-dev-explain-api-openapi.yml
  format: yaml
  label: API Change Feed Explain API
  slug: changefeed-dev-explain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-explain-api-openapi.yml
- filename: changefeed-dev-preview-api-openapi.yml
  format: yaml
  label: API Change Feed Preview API
  slug: changefeed-dev-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-preview-api-openapi.yml
- filename: changefeed-dev-protocols-api-openapi.yml
  format: yaml
  label: API Change Feed Protocols API
  slug: changefeed-dev-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-protocols-api-openapi.yml
- filename: changefeed-dev-safety-audit-api-openapi.yml
  format: yaml
  label: API Change Feed Safety Audit API
  slug: changefeed-dev-safety-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-safety-audit-api-openapi.yml
- filename: changefeed-dev-safety-check-api-openapi.yml
  format: yaml
  label: API Change Feed Safety Check API
  slug: changefeed-dev-safety-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-safety-check-api-openapi.yml
- filename: changefeed-dev-safety-quick-api-openapi.yml
  format: yaml
  label: API Change Feed Safety Quick API
  slug: changefeed-dev-safety-quick-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-safety-quick-api-openapi.yml
- filename: changefeed-dev-sources-api-openapi.yml
  format: yaml
  label: API Change Feed Sources API
  slug: changefeed-dev-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-sources-api-openapi.yml
- filename: changefeed-dev-tx-status-api-openapi.yml
  format: yaml
  label: API Change Feed Tx Status API
  slug: changefeed-dev-tx-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-tx-status-api-openapi.yml
- filename: changefeed-dev-upgrade-check-api-openapi.yml
  format: yaml
  label: API Change Feed Upgrade Check API
  slug: changefeed-dev-upgrade-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-upgrade-check-api-openapi.yml
- filename: changefeed-dev-changes-api-openapi.yml
  format: yaml
  label: API Change Feed Changes API
  slug: changefeed-dev-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-changes-api-openapi.yml
- filename: changefeed-dev-digest-api-openapi.yml
  format: yaml
  label: API Change Feed Digest API
  slug: changefeed-dev-digest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-digest-api-openapi.yml
- filename: changefeed-dev-quick-check-api-openapi.yml
  format: yaml
  label: API Change Feed Quick Check API
  slug: changefeed-dev-quick-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-quick-check-api-openapi.yml
consequence_counts:
  read: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: API Change Feed Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'API Change Feed exposes 16 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: API Change Feed
provider_slug: changefeed-dev
slug: changefeed-dev-agentic-access
source_filename: changefeed-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/changefeed-dev-api-change-feed-openapi.yml, openapi/changefeed-dev-protocol-change-feed-openapi.yml,\n  openapi/changefeed-dev-transaction-explainer-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 16\n  by_consequence:\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/sources\n  method: get\n  operationId: listSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/preview\n  method: get\n  operationId: previewChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quick-check\n  method: get\n  operationId: quickCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/upgrade-check\n  method: get\n  operationId: upgradeCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changes\n  method: get\n  operationId: getChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/digest\n  method: get\n  operationId: digest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/safety-quick\n  method: get\n  operationId: safetyQuick\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/safety-check\n  method: get\n  operationId: safetyCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/safety-audit\n  method: get\n  operationId: safetyAudit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/protocols\n  method: get\n  operationId: listProtocols\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quick-check\n  method: get\n  operationId: quickCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changes\n  method: get\n\
  \  operationId: protocolChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contract-check\n  method: get\n  operationId: contractCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/digest\n  method: get\n  operationId: protocolDigest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tx-status\n  method: get\n  operationId: txStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/explain\n  method: get\n  operationId: explainTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/changefeed-dev/agentic-access/changefeed-dev-agentic-access.yml
summary_line: 16 operations
tags:
- Company
- Change Management
- Breaking Changes
- Deprecation
- Software Supply Chain
- Security
- AI Agents
- MCP
- x402
- Developer Tools
- Blockchain
---
