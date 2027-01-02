---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 25
api_specs:
- filename: marq-approvals-api-openapi.yml
  format: yaml
  label: Marq Approvals API
  slug: marq-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-approvals-api-openapi.yml
- filename: marq-datasetgrants-api-openapi.yml
  format: yaml
  label: Marq Data Set Grants API
  slug: marq-datasetgrants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-datasetgrants-api-openapi.yml
- filename: marq-exportjobs-api-openapi.yml
  format: yaml
  label: Marq Export Jobs API
  slug: marq-exportjobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-exportjobs-api-openapi.yml
- filename: marq-folders-api-openapi.yml
  format: yaml
  label: Marq Folders API
  slug: marq-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-folders-api-openapi.yml
- filename: marq-print-api-openapi.yml
  format: yaml
  label: Marq Print API
  slug: marq-print-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-print-api-openapi.yml
- filename: marq-projects-api-openapi.yml
  format: yaml
  label: Marq Projects API
  slug: marq-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-projects-api-openapi.yml
- filename: marq-sourcegrants-api-openapi.yml
  format: yaml
  label: Marq Source Grants API
  slug: marq-sourcegrants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-sourcegrants-api-openapi.yml
- filename: marq-template-categories-api-openapi.yml
  format: yaml
  label: Marq Template Categories API
  slug: marq-template-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-template-categories-api-openapi.yml
- filename: marq-templates-api-openapi.yml
  format: yaml
  label: Marq Templates API
  slug: marq-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-templates-api-openapi.yml
- filename: marq-token-api-openapi.yml
  format: yaml
  label: Marq Token API
  slug: marq-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-token-api-openapi.yml
- filename: marq-users-api-openapi.yml
  format: yaml
  label: Marq Users API
  slug: marq-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-users-api-openapi.yml
- filename: marq-webhooks-api-openapi.yml
  format: yaml
  label: Marq Webhooks API
  slug: marq-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-webhooks-api-openapi.yml
- filename: marq-data-sources-api-openapi.yml
  format: yaml
  label: Marq Data Sources API
  slug: marq-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-data-sources-api-openapi.yml
consequence_counts:
  physical: 1
  read: 25
  safety-critical: 1
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Marq Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /token/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/print/orders
operation_count: 48
overview: 'Marq exposes 48 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 21 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Marq
provider_slug: marq
slug: marq-agentic-access
source_filename: marq-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/marq-create-access-token-api-openapi.yml, openapi/marq-data-services-api-openapi.yml,\n  openapi/marq-oauth-20-tokens-api-openapi.yml, openapi/marq-scim-api-openapi.yml, openapi/marq-v1-api-openapi.yml,\n  openapi/marq-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 48\n  by_action_class:\n    acting: 23\n    connected: 25\n  by_consequence:\n    write: 21\n    read: 25\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /token\n  method: post\n  operationId: exchange-authorization-code-for-access-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dataSetGrants\n  method: get\n  operationId: list-data-set-grants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataSources\n  method: get\n  operationId: list-all-data-sources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataSources/{dataSourceId}\n  method: get\n  operationId: list-all-data-sources-copy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourceGrants\n  method: get\n  operationId: update-data-source-grant-copy-1\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourceGrants\n  method: post\n  operationId: create-data-source-grant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourceGrants/{grantId}\n  method: put\n  operationId: update-data-source-grant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourceGrants/{grantId}\n  method: delete\n  operationId: delete-data-source-grant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourceGrants/{grantId}\n  method: post\n  operationId: get-data-source-grant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token\n  method: post\n  operationId: refresh-access-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /token/introspect\n  method: post\n  operationId: introspect-access-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /token/revoke\n  method: post\n  operationId: revoke-access-token\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /users\n  method: get\n  operationId: list-users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: post\n  operationId: create-user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /users/{userId}\n  method: put\n  operationId: update-a-user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}\n  method: get\n  operationId: get-specific-user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataSetGrants\n  method: post\n  operationId: create-a-data-set-grant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dataSetGrants/{grantId}\n\
  \  method: get\n  operationId: create-a-data-set-grant-copy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/categories/{categoryId}\n  method: get\n  operationId: retrieve-a-category\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/approvals\n  method: get\n  operationId: get-approvals-for-project-account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exportJobs/{jobId}\n  method: get\n  operationId: retrieve-a-project-export-job-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/folders\n  method: get\n  operationId: list-folders\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/folders\n  method: post\n  operationId: create-folder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/folders/{folderId}\n  method: get\n  operationId: get-folder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/print/orders\n  method: get\n  operationId: list-all-print-orders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/print/orders\n  method: post\n  operationId: update-print-orders\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects\n  method: get\n  operationId: list-all-projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: post\n  operationId: create-project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}\n  method: get\n  operationId: retrieve-a-project\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/exportJobs\n  method: post\n  operationId: export-a-project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/template-categories\n  method: get\n  operationId: list-template-categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/template-categories\n  method: post\n  operationId: create-a-category\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/template-categories/{categoryId}\n  method: put\n  operationId: update-a-category\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/template-categories/{categoryId}/values\n  method: get\n  operationId: list-category-values-for-a-category\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/template-categories/{categoryId}/values\n  method: post\n  operationId: create-template-category-value\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/template-categories/{categoryId}/values/{valueId}\n  method: get\n  operationId: get-specific-template-category-value\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/template-categories/{categoryId}/values/{valueId}\n  method: put\n  operationId: update-template-category-value\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/template-categories/{categoryId}/values/{valueId}\n  method: delete\n  operationId: delete-template-category-value\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/template-categories/{cateogryId}\n  method: delete\n  operationId: delete-a-category\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/templates\n  method: get\n  operationId: list-templates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/templates/{templateId}/smartfields\n  method: get\n  operationId: get-template-smart-fields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /webhooks\n  method: post\n  operationId: create-webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{v1}/approvals\n  method: post\n  operationId: get-projects-for-account-copy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{v1}/approvals/{approvalId}\n  method: get\n  operationId: get-specific-approval-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{v1}/approvals/{approvalId}\n  method: put\n  operationId: update-approval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: get-webhook-copy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{id}\n  method: get\n  operationId: update-webhook-copy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{id}\n  method: put\n  operationId: create-user-copy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/marq/agentic-access/marq-agentic-access.yml
summary_line: 48 operations · 23 acting · 1 human-in-the-loop
tags:
- Company
- Brands
- Software-as-a-Service
- Design
- Marketing
---
