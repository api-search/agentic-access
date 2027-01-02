---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 4
api_specs:
- filename: arcaeon-io-arcaeon-serve-api-openapi.yml
  format: yaml
  label: Arcaeon Arcaeon Serve API
  slug: arcaeon-io-arcaeon-serve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-arcaeon-serve-api-openapi.yml
- filename: arcaeon-io-audit-api-openapi.yml
  format: yaml
  label: Arcaeon Audit API
  slug: arcaeon-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-audit-api-openapi.yml
- filename: arcaeon-io-evidence-pack-api-openapi.yml
  format: yaml
  label: Arcaeon Evidence Pack API
  slug: arcaeon-io-evidence-pack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-evidence-pack-api-openapi.yml
- filename: arcaeon-io-export-api-openapi.yml
  format: yaml
  label: Arcaeon Export API
  slug: arcaeon-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-export-api-openapi.yml
- filename: arcaeon-io-handshake-api-openapi.yml
  format: yaml
  label: Arcaeon Handshake API
  slug: arcaeon-io-handshake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-handshake-api-openapi.yml
- filename: arcaeon-io-health-api-openapi.yml
  format: yaml
  label: Arcaeon Health API
  slug: arcaeon-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-health-api-openapi.yml
- filename: arcaeon-io-log-api-openapi.yml
  format: yaml
  label: Arcaeon Log API
  slug: arcaeon-io-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-log-api-openapi.yml
- filename: arcaeon-io-mandate-api-openapi.yml
  format: yaml
  label: Arcaeon Mandate API
  slug: arcaeon-io-mandate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-mandate-api-openapi.yml
- filename: arcaeon-io-openapi-json-api-openapi.yml
  format: yaml
  label: Arcaeon Openapi.json API
  slug: arcaeon-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-openapi-json-api-openapi.yml
- filename: arcaeon-io-pin-api-openapi.yml
  format: yaml
  label: Arcaeon Pin API
  slug: arcaeon-io-pin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-pin-api-openapi.yml
- filename: arcaeon-io-readings-api-openapi.yml
  format: yaml
  label: Arcaeon Readings API
  slug: arcaeon-io-readings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-readings-api-openapi.yml
- filename: arcaeon-io-receipt-api-openapi.yml
  format: yaml
  label: Arcaeon Receipt API
  slug: arcaeon-io-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-receipt-api-openapi.yml
- filename: arcaeon-io-reconcile-api-openapi.yml
  format: yaml
  label: Arcaeon Reconcile API
  slug: arcaeon-io-reconcile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-reconcile-api-openapi.yml
- filename: arcaeon-io-seal-api-openapi.yml
  format: yaml
  label: Arcaeon Seal API
  slug: arcaeon-io-seal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-seal-api-openapi.yml
- filename: arcaeon-io-second-read-api-openapi.yml
  format: yaml
  label: Arcaeon Second Read API
  slug: arcaeon-io-second-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-second-read-api-openapi.yml
- filename: arcaeon-io-status-api-openapi.yml
  format: yaml
  label: Arcaeon Status API
  slug: arcaeon-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-status-api-openapi.yml
- filename: arcaeon-io-verify-api-openapi.yml
  format: yaml
  label: Arcaeon Verify API
  slug: arcaeon-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-verify-api-openapi.yml
consequence_counts:
  read: 4
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Arcaeon Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Arcaeon exposes 21 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Arcaeon
provider_slug: arcaeon-io
slug: arcaeon-io-agentic-access
source_filename: arcaeon-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/arcaeon-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 4\n    acting: 17\n  by_consequence:\n    read: 4\n    write: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: index\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/log\n  method: post\n  operationId: log\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify\n  method: post\n  operationId: verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reconcile\n  method: post\n  operationId: reconcile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audit/verify\n  method: post\n  operationId: audit_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audit/export\n  method: post\n  operationId: audit_export\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/receipt/verify\n  method: post\n  operationId: receipt_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/status\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pin\n  method: post\n  operationId: pin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seal\n  method: post\n  operationId: seal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/evidence-pack\n  method: post\n  operationId: evidence_pack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evidence-pack/verify\n  method: post\n  operationId: evidence_pack_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/export/aat\n  method: post\n  operationId: export_aat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mandate/check\n  method: post\n  operationId: mandate_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/readings\n  method: post\n  operationId: readings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/second-read/compare\n  method: post\n  operationId: second_read_compare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/handshake/propose\n  method: post\n  operationId: handshake_propose\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/handshake/accept\n  method: post\n  operationId: handshake_accept\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/handshake/verify\n  method: post\n  operationId: handshake_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/arcaeon-io/agentic-access/arcaeon-io-agentic-access.yml
summary_line: 21 operations · 17 acting
tags:
- Company
- AI Agents
- Audit Logging
- Tamper Evidence
- MCP
- Verification
- Timestamping
- Developer Tools
---
