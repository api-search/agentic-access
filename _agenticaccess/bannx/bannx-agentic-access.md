---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 16
api_specs:
- filename: bannx-brands-api-openapi.yml
  format: yaml
  label: Bannx Brands API
  slug: bannx-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-brands-api-openapi.yml
- filename: bannx-content-api-openapi.yml
  format: yaml
  label: Bannx Content API
  slug: bannx-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-content-api-openapi.yml
- filename: bannx-creatives-api-openapi.yml
  format: yaml
  label: Bannx Creatives API
  slug: bannx-creatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-creatives-api-openapi.yml
- filename: bannx-integrations-api-openapi.yml
  format: yaml
  label: Bannx Integrations API
  slug: bannx-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-integrations-api-openapi.yml
- filename: bannx-templates-api-openapi.yml
  format: yaml
  label: Bannx Templates API
  slug: bannx-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-templates-api-openapi.yml
- filename: bannx-verified-documents-api-openapi.yml
  format: yaml
  label: Bannx Verified documents API
  slug: bannx-verified-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-verified-documents-api-openapi.yml
- filename: bannx-workflows-api-openapi.yml
  format: yaml
  label: Bannx Workflows API
  slug: bannx-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-workflows-api-openapi.yml
consequence_counts:
  read: 16
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bannx Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'Bannx exposes 24 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bannx
provider_slug: bannx
slug: bannx-agentic-access
source_filename: bannx-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: generated\nsource: openapi/bannx-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 16\n    acting: 8\n  by_consequence:\n    read: 16\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/brands/{id}\n  method: get\n  operationId: getBrand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/brands\n  method: get\n  operationId: listBrands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/credentials/{publicId}\n  method:\
  \ get\n  operationId: getPublicCredential\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/credentials/{publicId}/report\n  method: post\n  operationId: reportPublicCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integrations/hooks/{id}\n  method: delete\n  operationId: integrationsUnsubscribeHook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integrations/hooks/{id}\n  method: get\n\
  \  operationId: integrationsGetHook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/hooks\n  method: post\n  operationId: integrationsSubscribeHook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integrations/me\n  method: get\n  operationId: integrationsMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/renders\n  method: get\n  operationId: integrationsRecentRenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/integrations/templates/{id}/fields\n  method: get\n  operationId: integrationsTemplateFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/templates/{id}/render\n  method: post\n  operationId: integrationsRenderWithCallback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integrations/templates\n  method: get\n  operationId: integrationsListTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/content/{collection}/{slug}\n  method: get\n  operationId: publicGetContentBySlug\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/content/{collection}\n  method: get\n  operationId: publicListContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{id}/bulk\n  method: post\n  operationId: creativeBulkApi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}/render\n  method: get\n  operationId: creativeRenderApiGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{id}/render\n\
  \  method: post\n  operationId: creativeRenderApi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}/signed-urls\n  method: post\n  operationId: signTemplateRenderUrlsApi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/bulk/{jobId}\n  method: get\n  operationId: creativeBulkStatusApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/public\n  method: get\n  operationId:\
  \ listPublicTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/public/{id}\n  method: get\n  operationId: getPublicTemplateDoc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workflows/{id}/process\n  method: get\n  operationId: processWorkflowGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workflows/{id}/process\n  method: post\n  operationId: processWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/workflows/{id}/process/jobs/{jobId}\n  method: get\n  operationId: getWorkflowProcessJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bannx/agentic-access/bannx-agentic-access.yml
summary_line: 24 operations · 8 acting
tags:
- Creative Automation
- Design
- Rendering API
- Marketing Tools
- AI Integration
---
