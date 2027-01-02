---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 25
api_specs:
- filename: sourcefinch-com-catalog-api-openapi.yml
  format: yaml
  label: SourceFinch Catalog API
  slug: sourcefinch-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-catalog-api-openapi.yml
- filename: sourcefinch-com-delivery-api-openapi.yml
  format: yaml
  label: SourceFinch Delivery API
  slug: sourcefinch-com-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-delivery-api-openapi.yml
- filename: sourcefinch-com-evidence-api-openapi.yml
  format: yaml
  label: SourceFinch Evidence API
  slug: sourcefinch-com-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-evidence-api-openapi.yml
- filename: sourcefinch-com-meta-api-openapi.yml
  format: yaml
  label: SourceFinch Meta API
  slug: sourcefinch-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-meta-api-openapi.yml
- filename: sourcefinch-com-records-api-openapi.yml
  format: yaml
  label: SourceFinch Records API
  slug: sourcefinch-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-records-api-openapi.yml
- filename: sourcefinch-com-runs-api-openapi.yml
  format: yaml
  label: SourceFinch Runs API
  slug: sourcefinch-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-runs-api-openapi.yml
- filename: sourcefinch-com-sources-api-openapi.yml
  format: yaml
  label: SourceFinch Sources API
  slug: sourcefinch-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-sources-api-openapi.yml
- filename: sourcefinch-com-workspace-api-openapi.yml
  format: yaml
  label: SourceFinch Workspace API
  slug: sourcefinch-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-workspace-api-openapi.yml
consequence_counts:
  physical: 1
  read: 25
  safety-critical: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: SourceFinch Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /v1/destinations/{destination_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/destinations/{destination_id}:test
operation_count: 36
overview: 'SourceFinch exposes 36 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 9 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SourceFinch
provider_slug: sourcefinch-com
slug: sourcefinch-com-agentic-access
source_filename: sourcefinch-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/sourcefinch-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 25\n    acting: 11\n  by_consequence:\n    read: 25\n    write: 9\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1\n  method: get\n  operationId: getApiInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: get\n  operationId: listSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n\
  \  method: post\n  operationId: createSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sources/{source_id}\n  method: get\n  operationId: getSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{source_id}\n  method: patch\n  operationId: updateSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sources/{source_id}\n  method: delete\n  operationId: deleteSource\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sources/{source_id}:restore\n  method: post\n  operationId: restoreSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sources/{source_id}/versions\n  method: get\n  operationId: listSourceVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{source_id}/versions/{version}\n  method: get\n  operationId: getSourceVersion\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{source_id}/records\n  method: get\n  operationId: listRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{source_id}/runs\n  method: get\n  operationId: listSourceRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{source_id}/runs\n  method: post\n  operationId: createRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs\n  method: get\n  operationId: listRuns\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{run_id}\n  method: get\n  operationId: getRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{run_id}:accept\n  method: post\n  operationId: acceptRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{run_id}/claims\n  method: get\n  operationId: listRunClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{run_id}/evidence\n  method: get\n  operationId: listRunEvidence\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{run_id}/events\n  method: get\n  operationId: listRunEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/previews\n  method: post\n  operationId: createPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watch\n  method: post\n  operationId: watchUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/changes\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{run_id}/manifest\n  method: get\n  operationId: getRunManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{run_id}/export\n  method: get\n  operationId: getRunExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{run_id}/bundle\n  method: get\n  operationId: getRunBundle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/destinations\n  method: get\n  operationId: listDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/destinations\n  method: post\n  operationId: createDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/destinations/{destination_id}\n  method: get\n  operationId: getDestination\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/destinations/{destination_id}\n  method: patch\n  operationId: updateDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path:\
  \ /v1/destinations/{destination_id}:test\n  method: post\n  operationId: testDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deliveries\n  method: get\n  operationId: listDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deliveries/{delivery_id}:redeliver\n  method: post\n  operationId: redeliver\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/evidence/{evidence_id}\n  method: get\n  operationId: getEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evidence/{evidence_id}/content\n  method: get\n  operationId: getEvidenceContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog\n  method: get\n  operationId: listCatalogSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/{slug}\n  method: get\n  operationId: getCatalogSource\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sourcefinch-com/agentic-access/sourcefinch-com-agentic-access.yml
summary_line: 36 operations · 11 acting · 1 human-in-the-loop
tags:
- Data
- Monitoring
- Automation
- Company
---
