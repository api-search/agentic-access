---
acting_count: 99
action_class_counts:
  acting: 99
  connected: 72
api_specs:
- filename: google-bigquery-analyticshub-organizations-api-openapi.yml
  format: yaml
  label: Google BigQuery Bigquery Analyticshub Organizations API
  slug: google-bigquery-analyticshub-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-bigquery/openapi/google-bigquery-analyticshub-organizations-api-openapi.yml
- filename: google-bigquery-analyticshub-projects-api-openapi.yml
  format: yaml
  label: Google BigQuery Bigquery Analyticshub Projects API
  slug: google-bigquery-analyticshub-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-bigquery/openapi/google-bigquery-analyticshub-projects-api-openapi.yml
- filename: google-bigquery-bigquery-datasets-api-openapi.yml
  format: yaml
  label: Google BigQuery Bigquery Bigquery Datasets API
  slug: google-bigquery-bigquery-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-bigquery/openapi/google-bigquery-bigquery-datasets-api-openapi.yml
- filename: google-bigquery-bigquery-jobs-api-openapi.yml
  format: yaml
  label: Google BigQuery Bigquery Bigquery Jobs API
  slug: google-bigquery-bigquery-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-bigquery/openapi/google-bigquery-bigquery-jobs-api-openapi.yml
- filename: google-bigquery-bigquery-models-api-openapi.yml
  format: yaml
  label: Google BigQuery Bigquery Bigquery Models API
  slug: google-bigquery-bigquery-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-bigquery/openapi/google-bigquery-bigquery-models-api-openapi.yml
- filename: google-bigquery-bigquery-projects-api-openapi.yml
  format: yaml
  label: Google BigQuery Bigquery Bigquery Projects API
  slug: google-bigquery-bigquery-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-bigquery/openapi/google-bigquery-bigquery-projects-api-openapi.yml
- filename: google-bigquery-bigquery-routines-api-openapi.yml
  format: yaml
  label: Google BigQuery Bigquery Bigquery Routines API
  slug: google-bigquery-bigquery-routines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-bigquery/openapi/google-bigquery-bigquery-routines-api-openapi.yml
- filename: google-bigquery-bigquery-row-access-policies-api-openapi.yml
  format: yaml
  label: Google BigQuery Bigquery Bigquery Row Access Policies API
  slug: google-bigquery-bigquery-row-access-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-bigquery/openapi/google-bigquery-bigquery-row-access-policies-api-openapi.yml
- filename: google-bigquery-bigquery-tabledata-api-openapi.yml
  format: yaml
  label: Google BigQuery Bigquery Bigquery Tabledata API
  slug: google-bigquery-bigquery-tabledata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-bigquery/openapi/google-bigquery-bigquery-tabledata-api-openapi.yml
- filename: google-bigquery-bigquery-tables-api-openapi.yml
  format: yaml
  label: Google BigQuery Bigquery Bigquery Tables API
  slug: google-bigquery-bigquery-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-bigquery/openapi/google-bigquery-bigquery-tables-api-openapi.yml
- filename: google-bigquery-bigqueryconnection-projects-api-openapi.yml
  format: yaml
  label: Google BigQuery Bigquery Bigqueryconnection Projects API
  slug: google-bigquery-bigqueryconnection-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-bigquery/openapi/google-bigquery-bigqueryconnection-projects-api-openapi.yml
- filename: google-bigquery-bigquerydatapolicy-projects-api-openapi.yml
  format: yaml
  label: Google BigQuery Bigquery Bigquerydatapolicy Projects API
  slug: google-bigquery-bigquerydatapolicy-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-bigquery/openapi/google-bigquery-bigquerydatapolicy-projects-api-openapi.yml
- filename: google-bigquery-bigquerydatatransfer-projects-api-openapi.yml
  format: yaml
  label: Google BigQuery Bigquery Bigquerydatatransfer Projects API
  slug: google-bigquery-bigquerydatatransfer-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-bigquery/openapi/google-bigquery-bigquerydatatransfer-projects-api-openapi.yml
- filename: google-bigquery-bigqueryreservation-projects-api-openapi.yml
  format: yaml
  label: Google BigQuery Bigquery Bigqueryreservation Projects API
  slug: google-bigquery-bigqueryreservation-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-bigquery/openapi/google-bigquery-bigqueryreservation-projects-api-openapi.yml
consequence_counts:
  physical: 12
  read: 72
  safety-critical: 1
  write: 86
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Google BigQuery Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{projectsId}/locations/{locationsId}/subscriptions/{subscriptionsId}:revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{projectsId}/locations/{locationsId}/transferConfigs
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/projects/{projectsId}/locations/{locationsId}/transferConfigs/{transferConfigsId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/projects/{projectsId}/locations/{locationsId}/transferConfigs/{transferConfigsId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/projects/{projectsId}/locations/{locationsId}/transferConfigs/{transferConfigsId}/runs/{runsId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{projectsId}/locations/{locationsId}/transferConfigs/{transferConfigsId}:scheduleRuns
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{projectsId}/locations/{locationsId}/transferConfigs/{transferConfigsId}:startManualRuns
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{projectsId}/transferConfigs
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/projects/{projectsId}/transferConfigs/{transferConfigsId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/projects/{projectsId}/transferConfigs/{transferConfigsId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/projects/{projectsId}/transferConfigs/{transferConfigsId}/runs/{runsId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{projectsId}/transferConfigs/{transferConfigsId}:scheduleRuns
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{projectsId}/transferConfigs/{transferConfigsId}:startManualRuns
operation_count: 171
overview: 'Google BigQuery exposes 171 API operations that an AI agent could call, of which 99 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 72 read, 86 write, 12 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google BigQuery
provider_slug: google-bigquery
slug: google-bigquery-agentic-access
source_filename: google-bigquery-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/google-bigquery-analyticshub-organizations-api-openapi.yml, openapi/google-bigquery-analyticshub-projects-api-openapi.yml,\n  openapi/google-bigquery-bigquery-datasets-api-openapi.yml, openapi/google-bigquery-bigquery-jobs-api-openapi.yml,\n  openapi/google-bigquery-bigquery-models-api-openapi.yml, openapi/google-bigquery-bigquery-projects-api-openapi.yml,\n  openapi/google-bigquery-bigquery-routines-api-openapi.yml, openapi/google-bigquery-bigquery-row-access-policies-api-openapi.yml,\n  openapi/google-bigquery-bigquery-tabledata-api-openapi.yml, openapi/google-bigquery-bigquery-tables-api-openapi.yml,\n  openapi/google-bigquery-bigqueryconnection-projects-api-openapi.yml, openapi/google-bigquery-bigquerydatapolicy-projects-api-openapi.yml,\n  openapi/google-bigquery-bigquerydatatransfer-projects-api-openapi.yml, openapi/google-bigquery-bigqueryreservation-projects-api-openapi.yml\ndescription: Recommended x-agentic-access\
  \ execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 171\n  by_action_class:\n    connected: 72\n    acting: 99\n  by_consequence:\n    read: 72\n    write: 86\n    safety-critical: 1\n    physical: 12\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/organizations/{organizationsId}/locations/{locationsId}/dataExchanges\n  method: get\n  operationId: analyticshub.organizations.locations.dataExchanges.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}\n  method: get\n  operationId: analyticshub.projects.locations.dataExchanges.get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}\n  method: patch\n  operationId: analyticshub.projects.locations.dataExchanges.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}\n  method: delete\n  operationId: analyticshub.projects.locations.dataExchanges.delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges\n  method: post\n  operationId: analyticshub.projects.locations.dataExchanges.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges\n\
  \  method: get\n  operationId: analyticshub.projects.locations.dataExchanges.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}:setIamPolicy\n  method: post\n  operationId: analyticshub.projects.locations.dataExchanges.setIamPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}:listSubscriptions\n\
  \  method: get\n  operationId: analyticshub.projects.locations.dataExchanges.listSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}:getIamPolicy\n  method: post\n  operationId: analyticshub.projects.locations.dataExchanges.getIamPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}:testIamPermissions\n  method: post\n  operationId: analyticshub.projects.locations.dataExchanges.testIamPermissions\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}:subscribe\n  method: post\n  operationId: analyticshub.projects.locations.dataExchanges.subscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}/listings/{listingsId}\n\
  \  method: get\n  operationId: analyticshub.projects.locations.dataExchanges.listings.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}/listings/{listingsId}\n  method: patch\n  operationId: analyticshub.projects.locations.dataExchanges.listings.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}/listings/{listingsId}\n\
  \  method: delete\n  operationId: analyticshub.projects.locations.dataExchanges.listings.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}/listings/{listingsId}:subscribe\n  method: post\n  operationId: analyticshub.projects.locations.dataExchanges.listings.subscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}/listings/{listingsId}:getIamPolicy\n  method: post\n  operationId: analyticshub.projects.locations.dataExchanges.listings.getIamPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}/listings\n  method: post\n  operationId: analyticshub.projects.locations.dataExchanges.listings.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}/listings\n  method: get\n  operationId: analyticshub.projects.locations.dataExchanges.listings.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}/listings/{listingsId}:listSubscriptions\n  method: get\n  operationId: analyticshub.projects.locations.dataExchanges.listings.listSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n\
  \    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}/listings/{listingsId}:testIamPermissions\n  method: post\n  operationId: analyticshub.projects.locations.dataExchanges.listings.testIamPermissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}/listings/{listingsId}:setIamPolicy\n  method: post\n  operationId: analyticshub.projects.locations.dataExchanges.listings.setIamPolicy\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}/queryTemplates/{queryTemplatesId}:approve\n  method: post\n  operationId: analyticshub.projects.locations.dataExchanges.queryTemplates.approve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}/queryTemplates\n\
  \  method: post\n  operationId: analyticshub.projects.locations.dataExchanges.queryTemplates.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}/queryTemplates\n  method: get\n  operationId: analyticshub.projects.locations.dataExchanges.queryTemplates.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}/queryTemplates/{queryTemplatesId}\n\
  \  method: delete\n  operationId: analyticshub.projects.locations.dataExchanges.queryTemplates.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}/queryTemplates/{queryTemplatesId}\n  method: patch\n  operationId: analyticshub.projects.locations.dataExchanges.queryTemplates.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}/queryTemplates/{queryTemplatesId}\n  method: get\n  operationId: analyticshub.projects.locations.dataExchanges.queryTemplates.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/dataExchanges/{dataExchangesId}/queryTemplates/{queryTemplatesId}:submit\n  method: post\n  operationId: analyticshub.projects.locations.dataExchanges.queryTemplates.submit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/subscriptions/{subscriptionsId}:revoke\n  method: post\n  operationId: analyticshub.projects.locations.subscriptions.revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/subscriptions/{subscriptionsId}\n  method: delete\n  operationId: analyticshub.projects.locations.subscriptions.delete\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/subscriptions/{subscriptionsId}\n  method: get\n  operationId: analyticshub.projects.locations.subscriptions.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/subscriptions/{subscriptionsId}:setIamPolicy\n  method: post\n  operationId: analyticshub.projects.locations.subscriptions.setIamPolicy\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/subscriptions\n  method: get\n  operationId: analyticshub.projects.locations.subscriptions.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/subscriptions/{subscriptionsId}:getIamPolicy\n  method: post\n  operationId: analyticshub.projects.locations.subscriptions.getIamPolicy\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/subscriptions/{subscriptionsId}:refresh\n  method: post\n  operationId: analyticshub.projects.locations.subscriptions.refresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bigquery/v2/projects/{projectsId}/datasets/{datasetsId}\n  method: delete\n  operationId: bigquery.datasets.delete\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bigquery/v2/projects/{projectsId}/datasets/{datasetsId}\n  method: patch\n  operationId: bigquery.datasets.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bigquery/v2/projects/{projectsId}/datasets/{datasetsId}\n  method: put\n  operationId: bigquery.datasets.update\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bigquery/v2/projects/{projectsId}/datasets/{datasetsId}\n  method: get\n  operationId: bigquery.datasets.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bigquery/v2/projects/{projectsId}/datasets\n  method: post\n  operationId: bigquery.datasets.insert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bigquery/v2/projects/{projectsId}/datasets\n  method: get\n  operationId: bigquery.datasets.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bigquery/v2/projects/{projectsId}/datasets/{datasetsId}:undelete\n  method: post\n  operationId: bigquery.datasets.undelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n\
  \    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bigquery/v2/projects/{projectsId}/queries/{queriesId}\n  method: get\n  operationId: bigquery.jobs.getQueryResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bigquery/v2/projects/{projectsId}/queries\n  method: post\n  operationId: bigquery.jobs.query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n\
  \    - https://www.googleapis.com/auth/cloud-platform.read-only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bigquery/v2/projects/{projectsId}/jobs/{jobsId}/delete\n  method: delete\n  operationId: bigquery.jobs.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bigquery/v2/projects/{projectsId}/jobs\n  method: post\n  operationId: bigquery.jobs.insert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/devstorage.full_control\n\
  \    - https://www.googleapis.com/auth/devstorage.read_only\n    - https://www.googleapis.com/auth/devstorage.read_write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bigquery/v2/projects/{projectsId}/jobs\n  method: get\n  operationId: bigquery.jobs.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bigquery/v2/projects/{projectsId}/jobs/{jobsId}/cancel\n  method: post\n  operationId: bigquery.jobs.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n\
  \    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bigquery/v2/projects/{projectsId}/jobs/{jobsId}\n  method: get\n  operationId: bigquery.jobs.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bigquery/v2/projects/{projectsId}/datasets/{datasetsId}/models/{modelsId}\n  method: patch\n  operationId: bigquery.models.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bigquery/v2/projects/{projectsId}/datasets/{datasetsId}/models/{modelsId}\n  method: delete\n  operationId: bigquery.models.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bigquery/v2/projects/{projectsId}/datasets/{datasetsId}/models/{modelsId}\n  method: get\n  operationId: bigquery.models.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n\
  \    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bigquery/v2/projects/{projectsId}/datasets/{datasetsId}/models\n  method: get\n  operationId: bigquery.models.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bigquery/v2/projects\n  method: get\n  operationId: bigquery.projects.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /bigquery/v2/projects/{projectsId}/serviceAccount\n  method: get\n  operationId: bigquery.projects.getServiceAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bigquery/v2/projects/{projectsId}/datasets/{datasetsId}/routines/{routinesId}:getIamPolicy\n  method: post\n  operationId: bigquery.routines.getIamPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bigquery/v2/projects/{projectsId}/datasets/{datasetsId}/routines/{routinesId}\n\
  \  method: get\n  operationId: bigquery.routines.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bigquery/v2/projects/{projectsId}/datasets/{datasetsId}/routines/{routinesId}\n  method: put\n  operationId: bigquery.routines.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bigquery/v2/projects/{projectsId}/datasets/{datasetsId}/routines/{routinesId}\n\
  \  method: delete\n  operationId: bigquery.routines.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bigquery/v2/projects/{projectsId}/datasets/{datasetsId}/routines/{routinesId}:setIamPolicy\n  method: post\n  operationId: bigquery.routines.setIamPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /bigquery/v2/projects/{projectsId}/datasets/{datasetsId}/routines\n  method: get\n  operationId: bigquery.routines.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/cloud-platform.read-only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bigquery/v2/projects/{projectsId}/datasets/{datasetsId}/routines\n  method: post\n  operationId: bigquery.routines.insert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/bigquery\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32\
  \ KB (87 KB total) ---\n# Full source: https://artifacts.apis.io/google-bigquery/agentic-access/google-bigquery-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/google-bigquery/agentic-access/google-bigquery-agentic-access.yml
summary_line: 171 operations · 99 acting · 1 human-in-the-loop
tags:
- Analytics
- Big Data
- Cloud
- Data Warehouse
- Serverless
- SQL
---
