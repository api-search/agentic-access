---
acting_count: 54
action_class_counts:
  acting: 54
  connected: 17
api_specs:
- filename: amazon-personalize-datasets-api-openapi.yml
  format: yaml
  label: Amazon Personalize Datasets API
  slug: amazon-personalize-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-datasets-api-openapi.yml
- filename: amazon-personalize-batch-inference-job-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Batch Inference Job API
  slug: amazon-personalize-batch-inference-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-batch-inference-job-api-openapi.yml
- filename: amazon-personalize-batch-segment-job-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Batch Segment Job API
  slug: amazon-personalize-batch-segment-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-batch-segment-job-api-openapi.yml
- filename: amazon-personalize-campaign-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Campaign API
  slug: amazon-personalize-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-campaign-api-openapi.yml
- filename: amazon-personalize-data-deletion-job-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Data Deletion Job API
  slug: amazon-personalize-data-deletion-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-data-deletion-job-api-openapi.yml
- filename: amazon-personalize-dataset-export-job-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Dataset Export Job API
  slug: amazon-personalize-dataset-export-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-dataset-export-job-api-openapi.yml
- filename: amazon-personalize-dataset-group-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Dataset Group API
  slug: amazon-personalize-dataset-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-dataset-group-api-openapi.yml
- filename: amazon-personalize-dataset-import-job-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Dataset Import Job API
  slug: amazon-personalize-dataset-import-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-dataset-import-job-api-openapi.yml
- filename: amazon-personalize-event-tracker-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Event Tracker API
  slug: amazon-personalize-event-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-event-tracker-api-openapi.yml
- filename: amazon-personalize-filter-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Filter API
  slug: amazon-personalize-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-filter-api-openapi.yml
- filename: amazon-personalize-metric-attribution-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Metric Attribution API
  slug: amazon-personalize-metric-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-metric-attribution-api-openapi.yml
- filename: amazon-personalize-operations-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Operations API
  slug: amazon-personalize-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-operations-api-openapi.yml
- filename: amazon-personalize-recommender-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Recommender API
  slug: amazon-personalize-recommender-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-recommender-api-openapi.yml
- filename: amazon-personalize-schema-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Schema API
  slug: amazon-personalize-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-schema-api-openapi.yml
- filename: amazon-personalize-solution-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Solution API
  slug: amazon-personalize-solution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-solution-api-openapi.yml
- filename: amazon-personalize-solution-version-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Solution Version API
  slug: amazon-personalize-solution-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-solution-version-api-openapi.yml
consequence_counts:
  read: 17
  safety-critical: 2
  write: 52
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Personalize Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#StopRecommender
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#StopSolutionVersionCreation
operation_count: 71
overview: 'Amazon Personalize exposes 71 API operations that an AI agent could call, of which 54 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 52 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Personalize
provider_slug: amazon-personalize
slug: amazon-personalize-agentic-access
source_filename: amazon-personalize-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-personalize-batch-inference-job-api-openapi.yml, openapi/amazon-personalize-batch-segment-job-api-openapi.yml,\n  openapi/amazon-personalize-campaign-api-openapi.yml, openapi/amazon-personalize-data-deletion-job-api-openapi.yml,\n  openapi/amazon-personalize-dataset-export-job-api-openapi.yml, openapi/amazon-personalize-dataset-group-api-openapi.yml,\n  openapi/amazon-personalize-dataset-import-job-api-openapi.yml, openapi/amazon-personalize-datasets-api-openapi.yml,\n  openapi/amazon-personalize-event-tracker-api-openapi.yml, openapi/amazon-personalize-filter-api-openapi.yml,\n  openapi/amazon-personalize-metric-attribution-api-openapi.yml, openapi/amazon-personalize-operations-api-openapi.yml,\n  openapi/amazon-personalize-recommender-api-openapi.yml, openapi/amazon-personalize-schema-api-openapi.yml,\n  openapi/amazon-personalize-solution-api-openapi.yml, openapi/amazon-personalize-solution-version-api-openapi.yml\n\
  description: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 71\n  by_action_class:\n    acting: 54\n    connected: 17\n  by_consequence:\n    write: 52\n    read: 17\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /#CreateBatchInferenceJob\n  method: post\n  operationId: CreateBatchInferenceJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeBatchInferenceJob\n  method: post\n  operationId: DescribeBatchInferenceJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListBatchInferenceJobs\n  method: post\n  operationId: ListBatchInferenceJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateBatchSegmentJob\n  method: post\n  operationId: CreateBatchSegmentJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeBatchSegmentJob\n  method: post\n  operationId: DescribeBatchSegmentJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListBatchSegmentJobs\n  method: post\n  operationId: ListBatchSegmentJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateCampaign\n  method: post\n  operationId: CreateCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteCampaign\n  method: post\n  operationId: DeleteCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeCampaign\n  method: post\n  operationId: DescribeCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListCampaigns\n  method: post\n  operationId: ListCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateCampaign\n  method: post\n  operationId: UpdateCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /#CreateDataDeletionJob\n  method: post\n  operationId: CreateDataDeletionJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeDataDeletionJob\n  method: post\n  operationId: DescribeDataDeletionJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListDataDeletionJobs\n  method: post\n  operationId: ListDataDeletionJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateDatasetExportJob\n  method: post\n  operationId: CreateDatasetExportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeDatasetExportJob\n  method: post\n  operationId: DescribeDatasetExportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListDatasetExportJobs\n  method: post\n  operationId: ListDatasetExportJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateDatasetGroup\n  method: post\n  operationId: CreateDatasetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteDatasetGroup\n  method: post\n  operationId: DeleteDatasetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeDatasetGroup\n  method: post\n  operationId: DescribeDatasetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListDatasetGroups\n  method: post\n  operationId: ListDatasetGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateDatasetImportJob\n  method: post\n  operationId: CreateDatasetImportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeDatasetImportJob\n  method: post\n  operationId: DescribeDatasetImportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListDatasetImportJobs\n  method: post\n  operationId: ListDatasetImportJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateDataset\n  method: post\n  operationId: CreateDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteDataset\n  method: post\n  operationId: DeleteDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeDataset\n  method: post\n  operationId: DescribeDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListDatasets\n  method: post\n  operationId: ListDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateDataset\n  method: post\n  operationId: UpdateDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateEventTracker\n  method: post\n  operationId: CreateEventTracker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteEventTracker\n  method: post\n  operationId: DeleteEventTracker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeEventTracker\n  method: post\n  operationId: DescribeEventTracker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListEventTrackers\n  method: post\n  operationId: ListEventTrackers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateFilter\n  method: post\n  operationId: CreateFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteFilter\n  method: post\n  operationId: DeleteFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeFilter\n  method: post\n  operationId: DescribeFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListFilters\n  method: post\n  operationId: ListFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateMetricAttribution\n  method: post\n  operationId: CreateMetricAttribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteMetricAttribution\n\
  \  method: post\n  operationId: DeleteMetricAttribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeMetricAttribution\n  method: post\n  operationId: DescribeMetricAttribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListMetricAttributions\n  method: post\n  operationId: ListMetricAttributions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateMetricAttribution\n  method: post\n  operationId:\
  \ UpdateMetricAttribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeAlgorithm\n  method: post\n  operationId: DescribeAlgorithm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeFeatureTransformation\n  method: post\n  operationId: DescribeFeatureTransformation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /#DescribeRecipe\n  method: post\n  operationId: DescribeRecipe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListRecipes\n  method: post\n  operationId: ListRecipes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetSolutionMetrics\n  method: post\n  operationId: GetSolutionMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListMetricAttributionMetrics\n  method: post\n  operationId: ListMetricAttributionMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListTagsForResource\n  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#StopSolutionVersionCreation\n  method: post\n  operationId: StopSolutionVersionCreation\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#TagResource\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /#UntagResource\n  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateRecommender\n  method: post\n  operationId: CreateRecommender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteRecommender\n  method: post\n  operationId: DeleteRecommender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeRecommender\n  method: post\n  operationId: DescribeRecommender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListRecommenders\n  method: post\n  operationId: ListRecommenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#StartRecommender\n  method: post\n  operationId: StartRecommender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /#StopRecommender\n  method: post\n  operationId: StopRecommender\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#UpdateRecommender\n  method: post\n  operationId: UpdateRecommender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateSchema\n  method: post\n  operationId: CreateSchema\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteSchema\n  method: post\n  operationId: DeleteSchema\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeSchema\n  method: post\n  operationId: DescribeSchema\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListSchemas\n  method: post\n  operationId: ListSchemas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateSolution\n  method: post\n  operationId: CreateSolution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteSolution\n  method: post\n  operationId: DeleteSolution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeSolution\n  method: post\n  operationId: DescribeSolution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListSolutions\n  method: post\n  operationId: ListSolutions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateSolution\n  method: post\n  operationId: UpdateSolution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateSolutionVersion\n  method: post\n  operationId: CreateSolutionVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /#DescribeSolutionVersion\n  method: post\n  operationId: DescribeSolutionVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListSolutionVersions\n  method: post\n  operationId: ListSolutionVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amazon-personalize/agentic-access/amazon-personalize-agentic-access.yml
summary_line: 71 operations · 54 acting · 2 human-in-the-loop
tags:
- Artificial Intelligence
- Amazon Web Services
- Customer Experience
- Machine Learning
- Personalization
- Recommendations
---
