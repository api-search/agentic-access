---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 14
api_specs:
- filename: spiff-com-authentication-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Authentication API
  slug: spiff-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-authentication-api-openapi.yml
- filename: spiff-com-connector-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Connector API
  slug: spiff-com-connector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-connector-api-openapi.yml
- filename: spiff-com-exports-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Exports API
  slug: spiff-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-exports-api-openapi.yml
- filename: spiff-com-imports-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Imports API
  slug: spiff-com-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-imports-api-openapi.yml
- filename: spiff-com-mapping-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Mapping API
  slug: spiff-com-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-mapping-api-openapi.yml
- filename: spiff-com-objects-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Objects API
  slug: spiff-com-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-objects-api-openapi.yml
- filename: spiff-com-reports-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Reports API
  slug: spiff-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-reports-api-openapi.yml
consequence_counts:
  read: 14
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Salesforce Spiff Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 28
overview: 'Salesforce Spiff exposes 28 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 14 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Salesforce Spiff
provider_slug: spiff-com
slug: spiff-com-agentic-access
source_filename: spiff-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/spiff-com-import-openapi.yml, openapi/spiff-com-object-openapi.yml, openapi/spiff-com-reporting-openapi.yml,\n  openapi/spiff-com-system-activity-log-export-openapi.yml, openapi/spiff-com-webhook-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 14\n    acting: 14\n  by_consequence:\n    read: 14\n    write: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /{company_id}/imports\n  method: get\n  operationId: getListOfImports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{company_id}/imports\n  method: post\n  operationId:\
  \ createOrDeleteRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{company_id}/imports/{id}\n  method: get\n  operationId: getSingleImport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{company_id}/imports/test\n  method: post\n  operationId: testImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{company_id}/objects\n  method: get\n  operationId: getAllObjects\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{company_id}/objects\n  method: post\n  operationId: createObject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{company_id}/objects/{id}\n  method: get\n  operationId: getObject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{company_id}/objects/{id}\n  method: put\n  operationId: updateObject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /{company_id}/objects/{id}\n  method: delete\n  operationId: deleteEmptyObject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth2/token\n  method: post\n  operationId: getAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports\n  method: get\n  operationId: getReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/export/readiness\n  method:\
  \ get\n  operationId: getExportReadiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/export\n  method: post\n  operationId: requestExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/export/{export_id}/status\n  method: get\n  operationId: getExportStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/export/{export_id}/summary\n  method: get\n  operationId: getExportSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /reports/export/{export_id}/download/{file_id}\n  method: get\n  operationId: downloadReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sal/exports\n  method: post\n  operationId: createExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sal/exports\n  method: get\n  operationId: getListExports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sal/exports/{id}\n  method: get\n  operationId: getExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /sal/exports/{id}\n  method: delete\n  operationId: deleteExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sal/exports/{id}/status\n  method: get\n  operationId: getExportStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sal/exports/{id}/download\n  method: get\n  operationId: downloadExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sal/exports/{id}/download/{file_number}\n  method: get\n  operationId: downloadExportFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mapping/{mapping_id}\n  method: put\n  operationId: webhookPutSingleRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mapping/{mapping_id}\n  method: delete\n  operationId: webhookDeleteSingleRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mapping/{mapping_id}/bulk\n  method: put\n  operationId: webhookPutMultipleRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mapping/{mapping_id}/bulk\n  method: delete\n  operationId: webhookDeleteMultipleRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connector/{connector_id}/test\n  method: put\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/spiff-com/agentic-access/spiff-com-agentic-access.yml
summary_line: 28 operations · 14 acting
tags:
- Company
- Incentive Compensation Management
- Sales Commissions
- Sales Performance Management
- Revenue Operations
- Salesforce
- Sales Cloud
- Webhooks
---
