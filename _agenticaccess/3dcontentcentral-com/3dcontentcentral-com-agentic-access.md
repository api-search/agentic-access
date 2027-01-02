---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 24
api_specs:
- filename: 3dcontentcentral-com-configuration-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Configuration API
  slug: 3dcontentcentral-com-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-configuration-api-openapi.yml
- filename: 3dcontentcentral-com-download-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Download API
  slug: 3dcontentcentral-com-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-download-api-openapi.yml
- filename: 3dcontentcentral-com-downloadformat-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Download Format API
  slug: 3dcontentcentral-com-downloadformat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-downloadformat-api-openapi.yml
- filename: 3dcontentcentral-com-model-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Model API
  slug: 3dcontentcentral-com-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-model-api-openapi.yml
- filename: 3dcontentcentral-com-partnumber-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Part Number API
  slug: 3dcontentcentral-com-partnumber-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-partnumber-api-openapi.yml
- filename: 3dcontentcentral-com-preview-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Preview API
  slug: 3dcontentcentral-com-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-preview-api-openapi.yml
- filename: 3dcontentcentral-com-search-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Search API
  slug: 3dcontentcentral-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-search-api-openapi.yml
- filename: 3dcontentcentral-com-token-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Token API
  slug: 3dcontentcentral-com-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-token-api-openapi.yml
- filename: 3dcontentcentral-com-product-group-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Product Group API
  slug: 3dcontentcentral-com-product-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-product-group-api-openapi.yml
- filename: 3dcontentcentral-com-usage-report-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Usage Report API
  slug: 3dcontentcentral-com-usage-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-usage-report-api-openapi.yml
consequence_counts:
  read: 24
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: 3D ContentCentral Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 25
overview: '3D ContentCentral exposes 25 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 3D ContentCentral
provider_slug: 3dcontentcentral-com
slug: 3dcontentcentral-com-agentic-access
source_filename: 3dcontentcentral-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/3dcontentcentral-com-supplier-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 24\n    acting: 1\n  by_consequence:\n    read: 24\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /configuration/{id}\n  method: get\n  operationId: GetAllConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /configuration/named/{id}\n  method: get\n  operationId: GetNamedConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /configuration/parameterized/{id}\n  method: get\n  operationId: GetParameterizedConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /download-link/3d/{id}\n  method: get\n  operationId: GetDownloadLink3D\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /download-link/3d/{id}/by-parameters\n  method: get\n  operationId: GetDownloadLink3DByParameters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /download-link/3d/{id}/by-configuration\n  method: post\n  operationId: GetDownloadLink3DByConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /download-link/2d/{viewType}/{id}\n  method: get\n  operationId: GetDownloadLink2D\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /download-link/2d/{viewType}/{id}/by-parameters\n  method: get\n  operationId: GetDownloadLink2DByParameters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /download-link/2d/{viewType}/{id}/by-configuration\n  method: post\n  operationId: GetDownloadLink2DByConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /download-formats/3d\n  method: get\n  operationId: GetDownloadFormats3D\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /download-formats/2d\n  method: get\n  operationId: GetDownloadFormats2D\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /model/{id}\n  method: get\n  operationId: GetModelDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /model-id\n  method: get\n  operationId: GetModelID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /part-numbers/{id}\n  method: get\n  operationId: GetModelPartNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preview/3d/{id}\n  method: get\n  operationId: GetModelPreview3D\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preview/3d/{id}/by-parameters\n  method: get\n  operationId: GetModelPreview3DByParameters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preview/3d/{id}/by-configuration\n  method: post\n  operationId: GetModelPreview3DByConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preview/2d/{viewType}/{id}\n  method: get\n  operationId: GetModelPreview2D\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preview/2d/{viewType}/{id}/by-configuration\n  method: post\n  operationId: GetModelPreview2DByConfiguration\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preview/2d/{viewType}/{id}/by-parameters\n  method: get\n  operationId: GetModelPreview2DByParameters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product-group\n  method: get\n  operationId: GetProductGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/by-product-group/{id}\n  method: get\n  operationId: GetModelsByProductGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/by-query\n  method: get\n  operationId: SearchModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /token\n  method: post\n  operationId: GetTokenBySecretKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usage-logs/{startDate}/{endDate}\n  method: get\n  operationId: GetUsageReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/3dcontentcentral-com/agentic-access/3dcontentcentral-com-agentic-access.yml
summary_line: 25 operations · 1 acting
tags:
- Company
- CAD
- 3D Models
- Product Catalogs
- Manufacturing
- Engineering
- SOLIDWORKS
---
