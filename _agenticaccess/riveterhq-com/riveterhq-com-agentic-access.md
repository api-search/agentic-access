---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 18
api_specs:
- filename: riveterhq-com-account-api-openapi.yml
  format: yaml
  label: riveterhq-com Account API
  slug: riveterhq-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riveterhq-com/openapi/riveterhq-com-account-api-openapi.yml
- filename: riveterhq-com-configured-list-builds-api-openapi.yml
  format: yaml
  label: riveterhq-com Configured list builds API
  slug: riveterhq-com-configured-list-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riveterhq-com/openapi/riveterhq-com-configured-list-builds-api-openapi.yml
- filename: riveterhq-com-datasets-api-openapi.yml
  format: yaml
  label: riveterhq-com Datasets API
  slug: riveterhq-com-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riveterhq-com/openapi/riveterhq-com-datasets-api-openapi.yml
- filename: riveterhq-com-enrich-api-openapi.yml
  format: yaml
  label: riveterhq-com Enrich API
  slug: riveterhq-com-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riveterhq-com/openapi/riveterhq-com-enrich-api-openapi.yml
- filename: riveterhq-com-extractions-api-openapi.yml
  format: yaml
  label: riveterhq-com Extractions API
  slug: riveterhq-com-extractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riveterhq-com/openapi/riveterhq-com-extractions-api-openapi.yml
- filename: riveterhq-com-monitors-api-openapi.yml
  format: yaml
  label: riveterhq-com Monitors API
  slug: riveterhq-com-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riveterhq-com/openapi/riveterhq-com-monitors-api-openapi.yml
- filename: riveterhq-com-runs-api-openapi.yml
  format: yaml
  label: riveterhq-com Runs API
  slug: riveterhq-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riveterhq-com/openapi/riveterhq-com-runs-api-openapi.yml
- filename: riveterhq-com-tools-api-openapi.yml
  format: yaml
  label: riveterhq-com Tools API
  slug: riveterhq-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riveterhq-com/openapi/riveterhq-com-tools-api-openapi.yml
consequence_counts:
  read: 18
  safety-critical: 1
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: riveterhq-com Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /runs/{id}/stop
operation_count: 39
overview: 'riveterhq-com exposes 39 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 20 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: riveterhq-com
provider_slug: riveterhq-com
slug: riveterhq-com-agentic-access
source_filename: riveterhq-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/riveterhq-com-account-api-openapi.yml, openapi/riveterhq-com-configured-list-builds-api-openapi.yml,\n  openapi/riveterhq-com-datasets-api-openapi.yml, openapi/riveterhq-com-enrich-api-openapi.yml,\n  openapi/riveterhq-com-extractions-api-openapi.yml, openapi/riveterhq-com-monitors-api-openapi.yml,\n  openapi/riveterhq-com-runs-api-openapi.yml, openapi/riveterhq-com-tools-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    connected: 18\n    acting: 21\n  by_consequence:\n    read: 18\n    write: 20\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /configured_datasets/{id}/build\n  method: post\n  operationId: buildConfiguredDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets\n  method: post\n  operationId: buildDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets\n  method: get\n  operationId: listDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{id}\n  method: get\n  operationId: getDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{id}\n  method: patch\n  operationId: updateDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/{id}\n  method: delete\n  operationId: deleteDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/{id}/rows\n  method: get\n\
  \  operationId: listDatasetRows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{id}/rows\n  method: post\n  operationId: addDatasetRows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/{id}/rows\n  method: delete\n  operationId: deleteDatasetRows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/{id}/rows/import\n  method: post\n  operationId: importDatasetRows\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/{id}/rows/build\n  method: post\n  operationId: buildDatasetRows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/{id}/rows/{row_id}\n  method: patch\n  operationId: updateDatasetRow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/{id}/columns/promote\n\
  \  method: post\n  operationId: promoteDatasetColumn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/{id}/export\n  method: get\n  operationId: exportDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{id}/summary\n  method: get\n  operationId: getDatasetSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools\n  method: get\n  operationId: listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enrich\n\
  \  method: post\n  operationId: enrich\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enrichments/{id}\n  method: get\n  operationId: getEnrichment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enrichments/{id}\n  method: patch\n  operationId: updateEnrichment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enrichments/{id}\n  method: delete\n  operationId: deleteEnrichment\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enrichments\n  method: post\n  operationId: createEnrichment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enrichments\n  method: get\n  operationId: listEnrichments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extractions/{id}/runs\n  method: post\n  operationId: runExtraction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extractions\n  method: post\n  operationId: createExtraction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extractions/{id}\n  method: get\n  operationId: getExtraction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors\n  method: post\n  operationId: createMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /monitors\n  method: get\n  operationId: listMonitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{id}\n  method: get\n  operationId: getMonitor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{id}\n  method: patch\n  operationId: updateMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{id}/runs\n  method: get\n  operationId: listMonitorRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /runs/{id}\n  method: get\n  operationId: getRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /runs/{id}/result\n  method: get\n  operationId: getRunResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /runs/{id}/stop\n  method: post\n  operationId: stopRun\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /runs\n  method: get\n  operationId: listRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /runs/summary\n  method: get\n  operationId: runsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quick_search\n  method: post\n  operationId: quickSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search_agent\n  method: post\n  operationId: searchAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scrape\n  method: post\n  operationId: scrape\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/riveterhq-com/agentic-access/riveterhq-com-agentic-access.yml
summary_line: 39 operations · 21 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Web Data
- Extraction
- Data Enrichment
- Automation
---
