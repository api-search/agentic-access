---
acting_count: 42
action_class_counts:
  acting: 42
  connected: 41
api_specs:
- filename: hotglue-jobs-api-openapi.yml
  format: yaml
  label: Hotglue Jobs API
  slug: hotglue-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotglue/openapi/hotglue-jobs-api-openapi.yml
- filename: hotglue-availableconnectors-api-openapi.yml
  format: yaml
  label: Hotglue Available Connectors API
  slug: hotglue-availableconnectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotglue/openapi/hotglue-availableconnectors-api-openapi.yml
- filename: hotglue-availablesources-api-openapi.yml
  format: yaml
  label: Hotglue Available Sources API
  slug: hotglue-availablesources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotglue/openapi/hotglue-availablesources-api-openapi.yml
- filename: hotglue-availabletargets-api-openapi.yml
  format: yaml
  label: Hotglue Available Targets API
  slug: hotglue-availabletargets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotglue/openapi/hotglue-availabletargets-api-openapi.yml
- filename: hotglue-connectors-api-openapi.yml
  format: yaml
  label: Hotglue Connectors API
  slug: hotglue-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotglue/openapi/hotglue-connectors-api-openapi.yml
- filename: hotglue-flows-api-openapi.yml
  format: yaml
  label: Hotglue Flows API
  slug: hotglue-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotglue/openapi/hotglue-flows-api-openapi.yml
- filename: hotglue-jupyter-api-openapi.yml
  format: yaml
  label: Hotglue Jupyter API
  slug: hotglue-jupyter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotglue/openapi/hotglue-jupyter-api-openapi.yml
- filename: hotglue-linkedconnectors-api-openapi.yml
  format: yaml
  label: Hotglue Linked Connectors API
  slug: hotglue-linkedconnectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotglue/openapi/hotglue-linkedconnectors-api-openapi.yml
- filename: hotglue-linkedsources-api-openapi.yml
  format: yaml
  label: Hotglue Linked Sources API
  slug: hotglue-linkedsources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotglue/openapi/hotglue-linkedsources-api-openapi.yml
- filename: hotglue-linkedtargets-api-openapi.yml
  format: yaml
  label: Hotglue Linked Targets API
  slug: hotglue-linkedtargets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotglue/openapi/hotglue-linkedtargets-api-openapi.yml
- filename: hotglue-mcptoken-api-openapi.yml
  format: yaml
  label: Hotglue MCP Token API
  slug: hotglue-mcptoken-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotglue/openapi/hotglue-mcptoken-api-openapi.yml
- filename: hotglue-supportedconnectors-api-openapi.yml
  format: yaml
  label: Hotglue Supported Connectors API
  slug: hotglue-supportedconnectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotglue/openapi/hotglue-supportedconnectors-api-openapi.yml
- filename: hotglue-supportedsources-api-openapi.yml
  format: yaml
  label: Hotglue Supported Sources API
  slug: hotglue-supportedsources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotglue/openapi/hotglue-supportedsources-api-openapi.yml
- filename: hotglue-supportedtargets-api-openapi.yml
  format: yaml
  label: Hotglue Supported Targets API
  slug: hotglue-supportedtargets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotglue/openapi/hotglue-supportedtargets-api-openapi.yml
- filename: hotglue-tenant-api-openapi.yml
  format: yaml
  label: Hotglue Tenant API
  slug: hotglue-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotglue/openapi/hotglue-tenant-api-openapi.yml
- filename: hotglue-tenants-api-openapi.yml
  format: yaml
  label: Hotglue Tenants API
  slug: hotglue-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotglue/openapi/hotglue-tenants-api-openapi.yml
- filename: hotglue-magic-link-api-openapi.yml
  format: yaml
  label: Hotglue Magic Link API
  slug: hotglue-magic-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotglue/openapi/hotglue-magic-link-api-openapi.yml
consequence_counts:
  read: 41
  safety-critical: 1
  write: 41
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Hotglue Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /{env_id}/{flow_id}/{tenant}/jobs/kill
operation_count: 83
overview: 'Hotglue exposes 83 API operations that an AI agent could call, of which 42 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 41 read, 41 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hotglue
provider_slug: hotglue
slug: hotglue-agentic-access
source_filename: hotglue-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/hotglue-availableconnectors-api-openapi.yml, openapi/hotglue-availablesources-api-openapi.yml,\n  openapi/hotglue-availabletargets-api-openapi.yml, openapi/hotglue-connectors-api-openapi.yml,\n  openapi/hotglue-flows-api-openapi.yml, openapi/hotglue-jobs-api-openapi.yml, openapi/hotglue-jupyter-api-openapi.yml,\n  openapi/hotglue-linkedconnectors-api-openapi.yml, openapi/hotglue-linkedsources-api-openapi.yml,\n  openapi/hotglue-linkedtargets-api-openapi.yml, openapi/hotglue-magic-link-api-openapi.yml,\n  openapi/hotglue-mcptoken-api-openapi.yml, openapi/hotglue-supportedconnectors-api-openapi.yml,\n  openapi/hotglue-supportedsources-api-openapi.yml, openapi/hotglue-supportedtargets-api-openapi.yml,\n  openapi/hotglue-tenant-api-openapi.yml, openapi/hotglue-tenants-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point\
  \ for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 83\n  by_action_class:\n    connected: 41\n    acting: 42\n  by_consequence:\n    read: 41\n    write: 41\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v2/{env_id}/availableConnectors\n  method: get\n  operationId: retrieve-available-connectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/availableSources\n  method: get\n  operationId: available-sources-retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/availableTargets\n  method: get\n  operationId: available-targets-retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/{tenant}/connectors/status\n  method: get\n  operationId: connector-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/{tenant}/connectors/{connector_id}/{stream}\n  method: post\n  operationId: connector-post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/connectors/{connector_id}/accesstoken\n  method: get\n  operationId: retrieve-access-token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow}/{user_id}/connectors/api/uploads/url\n\
  \  method: post\n  operationId: generate-connector-upload-url\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/connectors/{connector_id}/availableFilters\n  method: get\n  operationId: retrieve-connector-available-filters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/{tenant}/connectors/{connector_id}/selectedFilters\n  method: get\n  operationId: retrieve-connector-selected-filters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/{tenant}/connectors/{connector_id}/selectedFilters\n\
  \  method: delete\n  operationId: delete-connector-selected-filters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/connectors/{connector_id}/selectedFilters\n  method: put\n  operationId: save-connector-selected-filters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/flows/supported\n  method: get\n  operationId: supported-flows-retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /{env_id}/flows/linked\n  method: post\n  operationId: linked-flows-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/flows/linked\n  method: get\n  operationId: linked-flows-retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow}/{user_id}/jobs/queued\n  method: get\n  operationId: queued-jobs-retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/jobs/queued\n  method: get\n  operationId: environment-queued-jobs-retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow}/{user_id}/jobs/queued/{queued_job_id}\n  method: delete\n  operationId: queued-job-cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/jobs/latest\n  method: get\n  operationId: jobs-latest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/{tenant}/jobs\n  method: post\n  operationId: jobs-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/jobs\n  method: get\n  operationId: jobs-retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/{tenant}/jobs/status\n  method: get\n  operationId: jobs-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/{tenant}/jobs/schedule\n  method: put\n  operationId: jobs-schedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/jobs/schedule\n  method: get\n  operationId:\
  \ jobs-schedule-retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/{tenant}/jobs/schedule\n  method: delete\n  operationId: delete-jobs-schedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/jobs/download\n  method: get\n  operationId: jobs-download-trigger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/{tenant}/jobs/rollback\n  method: post\n  operationId: jobs-rollback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/jobs/kill\n  method: post\n  operationId: jobs-kill-post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/jobs/zip\n  method: get\n  operationId: jobs-download-zip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/jobs\n  method: get\n  operationId: advanced-job-query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/{tenant_id}/jobs/schedule\n  method: put\n  operationId: create-jobs-schedule-v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant_id}/jobs/schedule\n  method: get\n  operationId: jobs-schedule-retrieve-v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/{tenant_id}/jobs/schedule\n  method: delete\n  operationId: jobs-schedule-delete-v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/{env_id}/{flow_id}/{tenant}/jobs\n  method: post\n  operationId: jobs-create-v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow}/{tenant_id}/jobs/retrigger\n  method: post\n  operationId: postByEnvIdByFlowByTenantIdJobsRetrigger\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/jupyter\n  method: get\n  operationId: linked-sources-jupyter-retrieve\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/{tenant}/jupyter\n  method: post\n  operationId: linked-sources-jupyter-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/jupyter\n  method: delete\n  operationId: linked-sources-jupyter-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/{env_id}/{flow_id}/{tenant}/linkedConnectors\n  method: get\n  operationId: retrieve-copy\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{env_id}/{flow_id}/{tenant}/linkedConnectors\n  method: post\n  operationId: linked-connectors-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/{env_id}/{flow_id}/{tenant}/linkedConnectors\n  method: delete\n  operationId: delete-copy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/{env_id}/{flow_id}/{tenant}/linkedConnectors\n  method: patch\n  operationId: update-linked-connectors\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/{env_id}/{flow_id}/{tenant}/linkedConnectors/discover\n  method: get\n  operationId: linked-connectors-catalog-discover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{env_id}/{flow_id}/{tenant}/linkedConnectors/discover/poll\n  method: get\n  operationId: linked-connectors-catalog-poll-discover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{env_id}/{flow_id}/{tenant}/linkedConnectors/state\n  method: get\n  operationId: retrieve-connector-state\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{env_id}/{flow_id}/{tenant}/linkedConnectors/state\n  method: put\n  operationId: set-connector-state\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/{env_id}/{flow_id}/{tenant}/linkedConnectors/state\n  method: delete\n  operationId: delete-connector-state\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/linkedSources\n  method: get\n  operationId: linked-sources-retrieve\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/{tenant}/linkedSources\n  method: post\n  operationId: linked-sources-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/linkedSources\n  method: delete\n  operationId: linked-sources-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/linkedSources\n  method: patch\n  operationId: linked-sources-update\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/linkedSources/state\n  method: get\n  operationId: linked-sources-state-retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/{tenant}/linkedSources/state\n  method: put\n  operationId: linked-sources-state-set\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/linkedSources/state\n  method:\
  \ delete\n  operationId: linked-sources-state-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/linkedSources/discover\n  method: get\n  operationId: linked-sources-catalog-discover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/{tenant}/linkedSources/discover/poll\n  method: get\n  operationId: linked-sources-catalog-poll-discover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{env_id}/{flow_id}/{tenant}/linkedSources\n  method: get\n  operationId: linked-sources-get-v2\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{env_id}/{flow_id}/{tenant}/linkedSources\n  method: patch\n  operationId: patchV2ByEnvIdByFlowIdByTenantLinkedSources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/{env_id}/{flow_id}/{tenant}/linkedSources\n  method: delete\n  operationId: linked-sources-delete-v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/linkedTargets\n  method: post\n  operationId:\
  \ linked-targets-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/linkedTargets\n  method: delete\n  operationId: linked-targets-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/linkedTargets\n  method: get\n  operationId: linked-targets-retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/{tenant}/linkedTargets\n  method:\
  \ patch\n  operationId: update-linked-targets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/linkedTargets/discover\n  method: get\n  operationId: linked-targets-catalog-discover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{env_id}/{flow_id}/{tenant}/linkedTargets\n  method: patch\n  operationId: linked-targets-update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/{env_id}/{flow_id}/{tenant}/linkedTargets\n\
  \  method: get\n  operationId: linked-targets-get-v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{env_id}/{flow_id}/{tenant}/linkedTargets\n  method: delete\n  operationId: linked-targets-delete-v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/magicLink\n  method: post\n  operationId: create-magic-link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{env_id}/{flow_id}/{tenant}/mcpToken\n  method:\
  \ get\n  operationId: generate-mcp-token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{env_id}/{flow_id}/supportedConnectors\n  method: get\n  operationId: retrieve-supported-connectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/supportedSources\n  method: get\n  operationId: supported-sources-retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{env_id}/{flow_id}/supportedTargets\n  method: get\n  operationId: supported-targets-retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenant/{env_id}/{tenant}\n  method: delete\n\
  \  operationId: tenants-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tenant/{env_id}/{tenant}/snapshots\n  method: delete\n  operationId: tenants-delete-snapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tenant/{env_id}/{tenant}/snapshots\n  method: get\n  operationId: tenants-get-snapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenant/{env_id}/{tenant}/config\n  method: get\n  operationId:\
  \ tenants-get-config\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenant/{env_id}/{tenant}/config\n  method: put\n  operationId: tenants-set-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tenant/{env_id}/{tenant}/config\n  method: patch\n  operationId: tenants-update-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tenant/{env_id}/{tenant}/mapping\n  method: get\n  operationId: tenants-get-mapping\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenant/{env_id}/{tenant}/mapping\n  method: put\n  operationId: tenants-set-mapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tenant/{env_id}/{tenant}/metadata\n  method: put\n  operationId: set-tenant-metadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tenant/{env_id}/{tenant}/metadata\n  method: get\n  operationId: get-tenant-metadata\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenants/{env_id}\n  method: get\n  operationId: tenants-retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenants/{env_id}/schedule\n  method: put\n  operationId: tenants-toggle-schedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hotglue/agentic-access/hotglue-agentic-access.yml
summary_line: 83 operations · 42 acting · 1 human-in-the-loop
tags:
- Connectors
- Embedded Integrations
- ETL
- Integration Platform
- iPaaS
---
