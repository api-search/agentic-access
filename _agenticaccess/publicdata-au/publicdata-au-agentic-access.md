---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 28
api_specs:
- filename: publicdata-au-backlog-api-openapi.yml
  format: yaml
  label: National Digital Backlog API
  slug: publicdata-au-backlog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicdata-au/openapi/publicdata-au-backlog-api-openapi.yml
- filename: publicdata-au-catalogue-api-openapi.yml
  format: yaml
  label: National Digital Catalogue API
  slug: publicdata-au-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicdata-au/openapi/publicdata-au-catalogue-api-openapi.yml
- filename: publicdata-au-dataset-api-openapi.yml
  format: yaml
  label: National Digital Dataset API
  slug: publicdata-au-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicdata-au/openapi/publicdata-au-dataset-api-openapi.yml
- filename: publicdata-au-explorer-api-openapi.yml
  format: yaml
  label: National Digital Explorer API
  slug: publicdata-au-explorer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicdata-au/openapi/publicdata-au-explorer-api-openapi.yml
- filename: publicdata-au-query-api-openapi.yml
  format: yaml
  label: National Digital Query API
  slug: publicdata-au-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicdata-au/openapi/publicdata-au-query-api-openapi.yml
- filename: publicdata-au-version-api-openapi.yml
  format: yaml
  label: National Digital Version API
  slug: publicdata-au-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicdata-au/openapi/publicdata-au-version-api-openapi.yml
consequence_counts:
  read: 28
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: National Digital Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 32
overview: 'National Digital exposes 32 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: National Digital
provider_slug: publicdata-au
slug: publicdata-au-agentic-access
source_filename: publicdata-au-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/publicdata-au-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 28\n    acting: 4\n  by_consequence:\n    read: 28\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /catalog.json\n  method: get\n  operationId: getCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /backlog.json\n  method: get\n  operationId: getBacklog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /latest.json\n  method: get\n  operationId:\
  \ getLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health.json\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /d/{slug}/datapackage.json\n  method: get\n  operationId: getDatapackage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /d/{slug}/schema.json\n  method: get\n  operationId: getSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /d/{slug}/versions.json\n  method: get\n  operationId: getVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /d/{slug}/changes.json\n  method: get\n  operationId: getChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /d/{slug}/diff/{from}..{to}.json\n  method: get\n  operationId: getDiff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /d/{slug}/history.tar.zst\n  method: get\n  operationId: getHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /d/{slug}/index.md\n  method: get\n  operationId: getDatasetMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /d/{slug}/latest/data.{format}\n  method: get\n  operationId:\
  \ getLatestData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /d/{slug}/v/{version}/data.{format}\n  method: get\n  operationId: getData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /d/{slug}/v/{version}/manifest.json\n  method: get\n  operationId: getManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /d/{slug}/v/{version}/schema.json\n  method: get\n  operationId: getVersionSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /d/{slug}/v/{version}/source.{ext}\n  method: get\n  operationId: getSource\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /d/{slug}/v/{version}/by/{field}/index.json\n  method: get\n  operationId: getPartitionIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /d/{slug}/v/{version}/by/{field}/{value}.json\n  method: get\n  operationId: getPartition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/votes\n  method: get\n  operationId: getVotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/votes/{slug}\n  method: get\n  operationId: getVote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /api/v1/votes/{slug}\n  method: post\n  operationId: vote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/votes/{slug}\n  method: delete\n  operationId: unvote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets\n  method: get\n  operationId: searchDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalogue\n  method: get\n  operationId: searchCatalogue\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/requests\n  method: post\n  operationId: requestDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/views\n  method: post\n  operationId: saveDashboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/views/{id}\n  method: get\n  operationId: getDashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{slug}/rows\n  method: get\n  operationId: queryRows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{slug}/versions/{version}/rows\n  method: get\n  operationId: queryRowsVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{slug}/aggregate\n  method: get\n  operationId: aggregate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{slug}/versions/{version}/aggregate\n  method: get\n  operationId: aggregateVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/datasets/{slug}/versions\n  method: get\n  operationId: queryVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/publicdata-au/agentic-access/publicdata-au-agentic-access.yml
summary_line: 32 operations · 4 acting
tags:
- Company
- Open Data
- Australia
- Data
---
