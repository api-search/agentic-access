---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 21
api_specs:
- filename: safegrd-dev-certificates-api-openapi.yml
  format: yaml
  label: SafeGrd Certificates API
  slug: safegrd-dev-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-certificates-api-openapi.yml
- filename: safegrd-dev-nodes-api-openapi.yml
  format: yaml
  label: SafeGrd Nodes API
  slug: safegrd-dev-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-nodes-api-openapi.yml
- filename: safegrd-dev-orgs-api-openapi.yml
  format: yaml
  label: SafeGrd Orgs API
  slug: safegrd-dev-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-orgs-api-openapi.yml
- filename: safegrd-dev-plans-api-openapi.yml
  format: yaml
  label: SafeGrd Plans API
  slug: safegrd-dev-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-plans-api-openapi.yml
- filename: safegrd-dev-projects-api-openapi.yml
  format: yaml
  label: SafeGrd Projects API
  slug: safegrd-dev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-projects-api-openapi.yml
- filename: safegrd-dev-restores-api-openapi.yml
  format: yaml
  label: SafeGrd Restores API
  slug: safegrd-dev-restores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-restores-api-openapi.yml
- filename: safegrd-dev-snapshots-api-openapi.yml
  format: yaml
  label: SafeGrd Snapshots API
  slug: safegrd-dev-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-snapshots-api-openapi.yml
- filename: safegrd-dev-storage-api-openapi.yml
  format: yaml
  label: SafeGrd Storage API
  slug: safegrd-dev-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-storage-api-openapi.yml
- filename: safegrd-dev-summary-api-openapi.yml
  format: yaml
  label: SafeGrd Summary API
  slug: safegrd-dev-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-summary-api-openapi.yml
- filename: safegrd-dev-verifications-api-openapi.yml
  format: yaml
  label: SafeGrd Verifications API
  slug: safegrd-dev-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-verifications-api-openapi.yml
consequence_counts:
  read: 21
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SafeGrd Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'SafeGrd exposes 23 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SafeGrd
provider_slug: safegrd-dev
slug: safegrd-dev-agentic-access
source_filename: safegrd-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/safegrd-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 21\n    acting: 2\n  by_consequence:\n    read: 21\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/plans\n  method: get\n  operationId: listPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/storage/bucket-setup\n  method: get\n  operationId: bucketSetup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs\n  method:\
  \ get\n  operationId: listOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/{org_id}/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/{org_id}/storage\n  method: get\n  operationId: storageUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/{org_id}/drill-stats\n  method: get\n  operationId: drillStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/{org_id}/add-surface\n  method: get\n  operationId: addSurfaceGuide\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/{org_id}/add-host\n  method: get\n  operationId: addHostGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/{org_id}/recovery\n  method: get\n  operationId: recovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nodes\n  method: get\n  operationId: listSurfaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nodes/{node_id}\n  method: get\n  operationId: getSurface\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/nodes/{node_id}/backup-now\n  method: post\n  operationId: requestBackup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/nodes/{node_id}/drill-now\n  method: post\n  operationId: requestDrill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/snapshots\n  method: get\n  operationId: listSnapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/snapshots/{snapshot_id}\n  method:\
  \ get\n  operationId: getSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verifications\n  method: get\n  operationId: listDrills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verifications/{verification_id}\n  method: get\n  operationId: getDrill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/certificates/{certificate_id}\n  method: get\n  operationId: getPublicCertificate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/summary\n  method: get\n  operationId: getSummary\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nodes/{node_id}/restores\n  method: get\n  operationId: listRestores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/restores/{restore_id}\n  method: get\n  operationId: getRestore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{project_id}/copies\n  method: get\n  operationId: listProjectCopies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nodes/{node_id}/copies\n  method: get\n  operationId: getSurfaceCopies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/safegrd-dev/agentic-access/safegrd-dev-agentic-access.yml
summary_line: 23 operations · 2 acting
tags:
- Backup
- Database
- Cloud
- Security
- Automation
---
