---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 10
api_specs:
- filename: rows-page-billing-api-openapi.yml
  format: yaml
  label: Rows.page Billing API
  slug: rows-page-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-billing-api-openapi.yml
- filename: rows-page-datasets-api-openapi.yml
  format: yaml
  label: Rows.page Datasets API
  slug: rows-page-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-datasets-api-openapi.yml
- filename: rows-page-events-api-openapi.yml
  format: yaml
  label: Rows.page Events API
  slug: rows-page-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-events-api-openapi.yml
- filename: rows-page-fetch-api-openapi.yml
  format: yaml
  label: Rows.page Fetch API
  slug: rows-page-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-fetch-api-openapi.yml
- filename: rows-page-health-api-openapi.yml
  format: yaml
  label: Rows.page Health API
  slug: rows-page-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-health-api-openapi.yml
- filename: rows-page-interest-api-openapi.yml
  format: yaml
  label: Rows.page Interest API
  slug: rows-page-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-interest-api-openapi.yml
- filename: rows-page-keys-api-openapi.yml
  format: yaml
  label: Rows.page Keys API
  slug: rows-page-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-keys-api-openapi.yml
- filename: rows-page-me-api-openapi.yml
  format: yaml
  label: Rows.page Me API
  slug: rows-page-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-me-api-openapi.yml
- filename: rows-page-push-api-openapi.yml
  format: yaml
  label: Rows.page Push API
  slug: rows-page-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-push-api-openapi.yml
- filename: rows-page-raw-api-openapi.yml
  format: yaml
  label: Rows.page Raw API
  slug: rows-page-raw-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-raw-api-openapi.yml
- filename: rows-page-rows-page-api-api-openapi.yml
  format: yaml
  label: Rows.page Rows.page API
  slug: rows-page-rows-page-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-rows-page-api-api-openapi.yml
- filename: rows-page-uploads-api-openapi.yml
  format: yaml
  label: Rows.page Uploads API
  slug: rows-page-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-uploads-api-openapi.yml
- filename: rows-page-v-n-api-openapi.yml
  format: yaml
  label: Rows.page V{n} API
  slug: rows-page-v-n-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-v-n-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  safety-critical: 1
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Rows.page Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/keys/{keyId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/billing/checkout
operation_count: 28
overview: 'Rows.page exposes 28 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 16 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rows.page
provider_slug: rows-page
slug: rows-page-agentic-access
source_filename: rows-page-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rows-page-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    acting: 18\n    connected: 10\n  by_consequence:\n    write: 16\n    read: 10\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /{name}\n  method: put\n  operationId: putPush\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/push\n  method: post\n  operationId: push\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets\n  method: get\n  operationId: listDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{id}\n  method: get\n  operationId: getDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{id}\n  method: patch\n  operationId: updateDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/datasets/{id}\n  method: delete\n  operationId: deleteDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{id}/versions/{n}\n  method: get\n  operationId: getVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{id}/versions/{n}/data\n  method: get\n  operationId: getVersionData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{id}/raw\n  method: get\n  operationId: rawLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /{id}/v{n}/raw\n  method: get\n  operationId: rawVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{id}/findings\n  method: post\n  operationId: createFinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{id}/findings/{fid}\n  method: patch\n  operationId: updateFinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/datasets/{id}/findings/{fid}\n  method: delete\n  operationId: deleteFinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{id}/keep\n  method: post\n  operationId: keepDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{id}/report\n  method: post\n  operationId: reportDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: get\n  operationId: listKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: post\n  operationId: createKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys/{keyId}\n  method: delete\n  operationId: deleteKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/uploads\n  method: post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/uploads/{uploadId}/{part}\n  method: put\n  operationId: uploadPart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/uploads/{uploadId}/complete\n  method: post\n  operationId: completeUpload\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/fetch\n  method: get\n  operationId: fetchRemote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events\n  method: post\n  operationId: events\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/interest\n  method: post\n  operationId: interest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/checkout\n  method: post\n  operationId: checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/portal\n  method: post\n  operationId: billingPortal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/health\n  method: get\n  operationId: health\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rows-page/agentic-access/rows-page-agentic-access.yml
summary_line: 28 operations · 18 acting · 1 human-in-the-loop
tags:
- Data
- Collaboration
- CSV
- JSON
- Parquet
---
