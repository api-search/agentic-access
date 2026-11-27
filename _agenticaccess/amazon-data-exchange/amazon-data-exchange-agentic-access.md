---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 15
api_specs:
- filename: amazon-data-exchange-assets-api-openapi.yml
  format: yaml
  label: Amazon Data Exchange Assets API
  slug: amazon-data-exchange-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-exchange/openapi/amazon-data-exchange-assets-api-openapi.yml
- filename: amazon-data-exchange-event-actions-api-openapi.yml
  format: yaml
  label: Amazon Data Exchange Event Actions API
  slug: amazon-data-exchange-event-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-exchange/openapi/amazon-data-exchange-event-actions-api-openapi.yml
- filename: amazon-data-exchange-jobs-api-openapi.yml
  format: yaml
  label: Amazon Data Exchange Jobs API
  slug: amazon-data-exchange-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-exchange/openapi/amazon-data-exchange-jobs-api-openapi.yml
- filename: amazon-data-exchange-revisions-api-openapi.yml
  format: yaml
  label: Amazon Data Exchange Revisions API
  slug: amazon-data-exchange-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-exchange/openapi/amazon-data-exchange-revisions-api-openapi.yml
- filename: amazon-data-exchange-tags-api-openapi.yml
  format: yaml
  label: Amazon Data Exchange Tags API
  slug: amazon-data-exchange-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-exchange/openapi/amazon-data-exchange-tags-api-openapi.yml
- filename: amazon-data-exchange-data-grants-api-openapi.yml
  format: yaml
  label: Amazon Data Exchange Data Exchange Data Grants API
  slug: amazon-data-exchange-data-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-exchange/openapi/amazon-data-exchange-data-grants-api-openapi.yml
- filename: amazon-data-exchange-operations-api-openapi.yml
  format: yaml
  label: Amazon Data Exchange Data Exchange Operations API
  slug: amazon-data-exchange-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-exchange/openapi/amazon-data-exchange-operations-api-openapi.yml
- filename: amazon-data-exchange-datasets-api-openapi.yml
  format: yaml
  label: Amazon Data Exchange Datasets API
  slug: amazon-data-exchange-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-exchange/openapi/amazon-data-exchange-datasets-api-openapi.yml
consequence_counts:
  physical: 2
  read: 15
  safety-critical: 1
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Data Exchange Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/data-sets/{DataSetId}/revisions/{RevisionId}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/data-sets/{DataSetId}/notification
operation_count: 37
overview: 'Amazon Data Exchange exposes 37 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 19 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Data Exchange
provider_slug: amazon-data-exchange
slug: amazon-data-exchange-agentic-access
source_filename: amazon-data-exchange-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-data-exchange-assets-api-openapi.yml, openapi/amazon-data-exchange-data-grants-api-openapi.yml,\n  openapi/amazon-data-exchange-datasets-api-openapi.yml, openapi/amazon-data-exchange-event-actions-api-openapi.yml,\n  openapi/amazon-data-exchange-jobs-api-openapi.yml, openapi/amazon-data-exchange-operations-api-openapi.yml,\n  openapi/amazon-data-exchange-revisions-api-openapi.yml, openapi/amazon-data-exchange-tags-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    acting: 22\n    connected: 15\n  by_consequence:\n    write: 19\n    read: 15\n    physical: 2\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path:\
  \ /v1/data-sets/{DataSetId}/revisions/{RevisionId}/assets/{AssetId}\n  method: delete\n  operationId: DeleteAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data-sets/{DataSetId}/revisions/{RevisionId}/assets/{AssetId}\n  method: get\n  operationId: GetAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data-sets/{DataSetId}/revisions/{RevisionId}/assets/{AssetId}\n  method: patch\n  operationId: UpdateAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/data-sets/{DataSetId}/revisions/{RevisionId}/assets\n  method: get\n  operationId: ListRevisionAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data-grants\n  method: post\n  operationId: CreateDataGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data-grants\n  method: get\n  operationId: ListDataGrants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data-grants/{DataGrantId}\n  method: delete\n  operationId: DeleteDataGrant\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data-grants/{DataGrantId}\n  method: get\n  operationId: GetDataGrant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data-sets\n  method: post\n  operationId: CreateDataSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data-sets\n  method: get\n  operationId: ListDataSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/data-sets/{DataSetId}\n  method: delete\n  operationId: DeleteDataSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data-sets/{DataSetId}\n  method: get\n  operationId: GetDataSet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data-sets/{DataSetId}\n  method: patch\n  operationId: UpdateDataSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/event-actions\n  method: post\n\
  \  operationId: CreateEventAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/event-actions\n  method: get\n  operationId: ListEventActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/event-actions/{EventActionId}\n  method: delete\n  operationId: DeleteEventAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/event-actions/{EventActionId}\n  method: get\n  operationId: GetEventAction\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/event-actions/{EventActionId}\n  method: patch\n  operationId: UpdateEventAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{JobId}\n  method: delete\n  operationId: CancelJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{JobId}\n  method: get\n  operationId: GetJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{JobId}\n  method: patch\n  operationId: StartJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs\n  method: post\n  operationId: CreateJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs\n  method: get\n  operationId: ListJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1\n  method: post\n  operationId: SendApiAsset\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data-grants/{DataGrantArn}/accept\n  method: post\n  operationId: AcceptDataGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/received-data-grants/{DataGrantArn}\n  method: get\n  operationId: GetReceivedDataGrant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/received-data-grants\n  method: get\n  operationId: ListReceivedDataGrants\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data-sets/{DataSetId}/revisions/{RevisionId}/revoke\n  method: post\n  operationId: RevokeRevision\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/data-sets/{DataSetId}/notification\n  method: post\n  operationId: SendDataSetNotification\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/data-sets/{DataSetId}/revisions\n  method: post\n  operationId: CreateRevision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data-sets/{DataSetId}/revisions\n  method: get\n  operationId: ListDataSetRevisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data-sets/{DataSetId}/revisions/{RevisionId}\n  method: delete\n  operationId: DeleteRevision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/data-sets/{DataSetId}/revisions/{RevisionId}\n  method: get\n  operationId: GetRevision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data-sets/{DataSetId}/revisions/{RevisionId}\n  method: patch\n  operationId: UpdateRevision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{ResourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{ResourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{ResourceArn}\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-data-exchange/agentic-access/amazon-data-exchange-agentic-access.yml
summary_line: 37 operations · 22 acting · 1 human-in-the-loop
tags:
- Amazon Web Services
- Data Exchange
- Data Marketplace
- Third-Party Data
- Analytics
- Subscription
---
