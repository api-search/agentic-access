---
acting_count: 53
action_class_counts:
  acting: 53
  connected: 20
api_specs:
- filename: amazon-fraud-detector-detectors-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Detectors API
  slug: amazon-fraud-detector-detectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-detectors-api-openapi.yml
- filename: amazon-fraud-detector-event-types-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Event Types API
  slug: amazon-fraud-detector-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-event-types-api-openapi.yml
- filename: amazon-fraud-detector-labels-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Labels API
  slug: amazon-fraud-detector-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-labels-api-openapi.yml
- filename: amazon-fraud-detector-models-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Models API
  slug: amazon-fraud-detector-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-models-api-openapi.yml
- filename: amazon-fraud-detector-predictions-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Predictions API
  slug: amazon-fraud-detector-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-predictions-api-openapi.yml
- filename: amazon-fraud-detector-rules-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Rules API
  slug: amazon-fraud-detector-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-rules-api-openapi.yml
- filename: amazon-fraud-detector-tags-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Tags API
  slug: amazon-fraud-detector-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-tags-api-openapi.yml
- filename: amazon-fraud-detector-batch-import-job-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Fraud Detector Batch Import Job API
  slug: amazon-fraud-detector-batch-import-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-batch-import-job-api-openapi.yml
- filename: amazon-fraud-detector-batch-prediction-job-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Fraud Detector Batch Prediction Job API
  slug: amazon-fraud-detector-batch-prediction-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-batch-prediction-job-api-openapi.yml
- filename: amazon-fraud-detector-detector-version-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Fraud Detector Detector Version API
  slug: amazon-fraud-detector-detector-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-detector-version-api-openapi.yml
- filename: amazon-fraud-detector-entity-type-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Fraud Detector Entity Type API
  slug: amazon-fraud-detector-entity-type-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-entity-type-api-openapi.yml
- filename: amazon-fraud-detector-event-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Fraud Detector Event API
  slug: amazon-fraud-detector-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-event-api-openapi.yml
- filename: amazon-fraud-detector-external-model-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Fraud Detector External Model API
  slug: amazon-fraud-detector-external-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-external-model-api-openapi.yml
- filename: amazon-fraud-detector-list-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Fraud Detector List API
  slug: amazon-fraud-detector-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-list-api-openapi.yml
- filename: amazon-fraud-detector-model-version-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Fraud Detector Model Version API
  slug: amazon-fraud-detector-model-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-model-version-api-openapi.yml
- filename: amazon-fraud-detector-operations-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Fraud Detector Operations API
  slug: amazon-fraud-detector-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-operations-api-openapi.yml
- filename: amazon-fraud-detector-outcome-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Fraud Detector Outcome API
  slug: amazon-fraud-detector-outcome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-outcome-api-openapi.yml
- filename: amazon-fraud-detector-variable-api-openapi.yml
  format: yaml
  label: Amazon Fraud Detector Fraud Detector Variable API
  slug: amazon-fraud-detector-variable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fraud-detector/openapi/amazon-fraud-detector-variable-api-openapi.yml
consequence_counts:
  physical: 1
  read: 20
  write: 52
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Fraud Detector Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#SendEvent
operation_count: 73
overview: 'Amazon Fraud Detector exposes 73 API operations that an AI agent could call, of which 53 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 52 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Fraud Detector
provider_slug: amazon-fraud-detector
slug: amazon-fraud-detector-agentic-access
source_filename: amazon-fraud-detector-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-fraud-detector-batch-import-job-api-openapi.yml, openapi/amazon-fraud-detector-batch-prediction-job-api-openapi.yml,\n  openapi/amazon-fraud-detector-detector-version-api-openapi.yml, openapi/amazon-fraud-detector-detectors-api-openapi.yml,\n  openapi/amazon-fraud-detector-entity-type-api-openapi.yml, openapi/amazon-fraud-detector-event-api-openapi.yml,\n  openapi/amazon-fraud-detector-event-types-api-openapi.yml, openapi/amazon-fraud-detector-external-model-api-openapi.yml,\n  openapi/amazon-fraud-detector-labels-api-openapi.yml, openapi/amazon-fraud-detector-list-api-openapi.yml,\n  openapi/amazon-fraud-detector-model-version-api-openapi.yml, openapi/amazon-fraud-detector-models-api-openapi.yml,\n  openapi/amazon-fraud-detector-operations-api-openapi.yml, openapi/amazon-fraud-detector-outcome-api-openapi.yml,\n  openapi/amazon-fraud-detector-predictions-api-openapi.yml, openapi/amazon-fraud-detector-rules-api-openapi.yml,\n\
  \  openapi/amazon-fraud-detector-tags-api-openapi.yml, openapi/amazon-fraud-detector-variable-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 73\n  by_action_class:\n    acting: 53\n    connected: 20\n  by_consequence:\n    write: 52\n    read: 20\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /#CancelBatchImportJob\n  method: post\n  operationId: CancelBatchImportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateBatchImportJob\n  method: post\n  operationId: CreateBatchImportJob\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteBatchImportJob\n  method: post\n  operationId: DeleteBatchImportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetBatchImportJobs\n  method: post\n  operationId: GetBatchImportJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /#CancelBatchPredictionJob\n  method: post\n  operationId: CancelBatchPredictionJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateBatchPredictionJob\n  method: post\n  operationId: CreateBatchPredictionJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteBatchPredictionJob\n  method: post\n  operationId: DeleteBatchPredictionJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetBatchPredictionJobs\n  method: post\n  operationId: GetBatchPredictionJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateDetectorVersion\n  method: post\n  operationId: CreateDetectorVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteDetectorVersion\n  method: post\n  operationId: DeleteDetectorVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetDetectorVersion\n  method: post\n  operationId: GetDetectorVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateDetectorVersion\n  method: post\n  operationId: UpdateDetectorVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteDetector\n  method: post\n  operationId: DeleteDetector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /#DescribeDetector\n  method: post\n  operationId: DescribeDetector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetDetectors\n  method: post\n  operationId: GetDetectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutDetector\n  method: post\n  operationId: PutDetector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteEntityType\n  method: post\n  operationId: DeleteEntityType\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetEntityTypes\n  method: post\n  operationId: GetEntityTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutEntityType\n  method: post\n  operationId: PutEntityType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteEvent\n  method: post\n  operationId: DeleteEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteEventsByEventType\n  method: post\n  operationId: DeleteEventsByEventType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetEvent\n  method: post\n  operationId: GetEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#SendEvent\n  method: post\n  operationId: SendEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteEventType\n  method: post\n  operationId: DeleteEventType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetEventTypes\n  method: post\n  operationId: GetEventTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutEventType\n  method: post\n  operationId: PutEventType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteExternalModel\n  method: post\n  operationId: DeleteExternalModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetExternalModels\n  method: post\n  operationId: GetExternalModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutExternalModel\n  method: post\n  operationId: PutExternalModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /#DeleteLabel\n  method: post\n  operationId: DeleteLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetLabels\n  method: post\n  operationId: GetLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutLabel\n  method: post\n  operationId: PutLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateList\n  method: post\n  operationId: CreateList\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteList\n  method: post\n  operationId: DeleteList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateList\n  method: post\n  operationId: UpdateList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateModelVersion\n  method: post\n  operationId: CreateModelVersion\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteModelVersion\n  method: post\n  operationId: DeleteModelVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeModelVersions\n  method: post\n  operationId: DescribeModelVersions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetModelVersion\n\
  \  method: post\n  operationId: GetModelVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateModelVersion\n  method: post\n  operationId: UpdateModelVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateModel\n  method: post\n  operationId: CreateModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteModel\n  method: post\n  operationId: DeleteModel\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetModels\n  method: post\n  operationId: GetModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateModel\n  method: post\n  operationId: UpdateModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetDeleteEventsByEventTypeStatus\n  method: post\n  operationId: GetDeleteEventsByEventTypeStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListEventPredictions\n  method: post\n  operationId: ListEventPredictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetEventPredictionMetadata\n  method: post\n  operationId: GetEventPredictionMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetKMSEncryptionKey\n  method: post\n  operationId: GetKMSEncryptionKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutKMSEncryptionKey\n  method: post\n  operationId: PutKMSEncryptionKey\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetListElements\n  method: post\n  operationId: GetListElements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetListsMetadata\n  method: post\n  operationId: GetListsMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#TagResource\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /#UntagResource\n  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateDetectorVersionMetadata\n  method: post\n  operationId: UpdateDetectorVersionMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateDetectorVersionStatus\n  method: post\n  operationId: UpdateDetectorVersionStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateEventLabel\n  method: post\n  operationId: UpdateEventLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateModelVersionStatus\n  method: post\n  operationId: UpdateModelVersionStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateRuleMetadata\n  method: post\n  operationId: UpdateRuleMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateRuleVersion\n  method: post\n  operationId: UpdateRuleVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteOutcome\n  method: post\n  operationId: DeleteOutcome\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetOutcomes\n  method: post\n  operationId: GetOutcomes\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutOutcome\n  method: post\n  operationId: PutOutcome\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetEventPrediction\n  method: post\n  operationId: GetEventPrediction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateRule\n  method: post\n  operationId: CreateRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /#DeleteRule\n  method: post\n  operationId: DeleteRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetRules\n  method: post\n  operationId: GetRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListTagsForResource\n  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#BatchCreateVariable\n  method: post\n  operationId: BatchCreateVariable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#BatchGetVariable\n  method: post\n  operationId: BatchGetVariable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateVariable\n  method: post\n  operationId: CreateVariable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteVariable\n  method: post\n  operationId: DeleteVariable\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetVariables\n  method: post\n  operationId: GetVariables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateVariable\n  method: post\n  operationId: UpdateVariable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-fraud-detector/agentic-access/amazon-fraud-detector-agentic-access.yml
summary_line: 73 operations · 53 acting
tags:
- Amazon Web Services
- Financial Services
- Fraud Prevention
- Machine Learning
- Security
---
