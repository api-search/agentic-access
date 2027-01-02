---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 12
api_specs:
- filename: neomundi-io-discovery-api-openapi.yml
  format: yaml
  label: NeoMundi Discovery API
  slug: neomundi-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomundi-io/openapi/neomundi-io-discovery-api-openapi.yml
- filename: neomundi-io-evidence-api-openapi.yml
  format: yaml
  label: NeoMundi Evidence API
  slug: neomundi-io-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomundi-io/openapi/neomundi-io-evidence-api-openapi.yml
- filename: neomundi-io-exports-api-openapi.yml
  format: yaml
  label: NeoMundi Exports API
  slug: neomundi-io-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomundi-io/openapi/neomundi-io-exports-api-openapi.yml
- filename: neomundi-io-measurement-api-openapi.yml
  format: yaml
  label: NeoMundi Measurement API
  slug: neomundi-io-measurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomundi-io/openapi/neomundi-io-measurement-api-openapi.yml
- filename: neomundi-io-operations-api-openapi.yml
  format: yaml
  label: NeoMundi Operations API
  slug: neomundi-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomundi-io/openapi/neomundi-io-operations-api-openapi.yml
consequence_counts:
  read: 12
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NeoMundi Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'NeoMundi exposes 15 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NeoMundi
provider_slug: neomundi-io
slug: neomundi-io-agentic-access
source_filename: neomundi-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: generated\nsource: openapi/neomundi-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 3\n    connected: 12\n  by_consequence:\n    write: 3\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/govern\n  method: post\n  operationId: submitMeasurement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/govern/stream\n  method: post\n  operationId: streamGenerationAndMeasure\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/govern/{request_id}\n  method: get\n  operationId: getMeasurement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rgc/contracts/{request_id}\n  method: post\n  operationId: emitEvidenceContract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rgc/contracts/{request_id}\n  method: get\n  operationId: getEvidenceContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rgc/verify/{request_id}\n  method: get\n  operationId: verifyEvidenceContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rgc/jwks\n  method: get\n  operationId: getEvidenceJwks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rgc/schema\n  method: get\n  operationId: getEvidenceSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contracts/{name}\n  method: get\n  operationId: getWireContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audit/verify/{audit_trail_id}\n\
  \  method: get\n  operationId: verifyAuditCertificate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audit/verify/{audit_trail_id}/view\n  method: get\n  operationId: viewAuditCertificate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exports/{request_id}.json\n  method: get\n  operationId: exportObservationJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exports/{request_id}.csv\n  method: get\n  operationId: exportObservationCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exports/{request_id}.pdf\n  method: get\n  operationId: exportAuditCertificatePdf\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/neomundi-io/agentic-access/neomundi-io-agentic-access.yml
summary_line: 15 operations · 3 acting
tags:
- Company
- Artificial Intelligence
- AI Observability
- AI Governance
- LLM Evaluation
- Measurements
- Provenance
---
