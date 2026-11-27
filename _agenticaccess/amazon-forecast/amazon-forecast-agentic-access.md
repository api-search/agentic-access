---
acting_count: 49
action_class_counts:
  acting: 49
  connected: 15
api_specs:
- filename: amazon-forecast-dataset-groups-api-openapi.yml
  format: yaml
  label: Amazon Forecast Dataset Groups API
  slug: amazon-forecast-dataset-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-dataset-groups-api-openapi.yml
- filename: amazon-forecast-datasets-api-openapi.yml
  format: yaml
  label: Amazon Forecast Datasets API
  slug: amazon-forecast-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-datasets-api-openapi.yml
- filename: amazon-forecast-export-jobs-api-openapi.yml
  format: yaml
  label: Amazon Forecast Export Jobs API
  slug: amazon-forecast-export-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-export-jobs-api-openapi.yml
- filename: amazon-forecast-forecasts-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecasts API
  slug: amazon-forecast-forecasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-forecasts-api-openapi.yml
- filename: amazon-forecast-predictors-api-openapi.yml
  format: yaml
  label: Amazon Forecast Predictors API
  slug: amazon-forecast-predictors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-predictors-api-openapi.yml
- filename: amazon-forecast-tags-api-openapi.yml
  format: yaml
  label: Amazon Forecast Tags API
  slug: amazon-forecast-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-tags-api-openapi.yml
- filename: amazon-forecast-dataset-import-job-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast Dataset Import Job API
  slug: amazon-forecast-dataset-import-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-dataset-import-job-api-openapi.yml
- filename: amazon-forecast-explainability-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast Explainability API
  slug: amazon-forecast-explainability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-explainability-api-openapi.yml
- filename: amazon-forecast-explainability-export-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast Explainability Export API
  slug: amazon-forecast-explainability-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-explainability-export-api-openapi.yml
- filename: amazon-forecast-forecast-export-job-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast Forecast Export Job API
  slug: amazon-forecast-forecast-export-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-forecast-export-job-api-openapi.yml
- filename: amazon-forecast-monitor-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast Monitor API
  slug: amazon-forecast-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-monitor-api-openapi.yml
- filename: amazon-forecast-operations-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast Operations API
  slug: amazon-forecast-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-operations-api-openapi.yml
- filename: amazon-forecast-predictor-backtest-export-job-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast Predictor Backtest Export Job API
  slug: amazon-forecast-predictor-backtest-export-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-predictor-backtest-export-job-api-openapi.yml
- filename: amazon-forecast-resource-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast Resource API
  slug: amazon-forecast-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-resource-api-openapi.yml
- filename: amazon-forecast-what-if-analysis-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast What If Analysis API
  slug: amazon-forecast-what-if-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-what-if-analysis-api-openapi.yml
- filename: amazon-forecast-what-if-forecast-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast What If Forecast API
  slug: amazon-forecast-what-if-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-what-if-forecast-api-openapi.yml
- filename: amazon-forecast-what-if-forecast-export-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast What If Forecast Export API
  slug: amazon-forecast-what-if-forecast-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-what-if-forecast-export-api-openapi.yml
consequence_counts:
  read: 15
  safety-critical: 1
  write: 48
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Forecast Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#StopResource
operation_count: 64
overview: 'Amazon Forecast exposes 64 API operations that an AI agent could call, of which 49 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 48 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Forecast
provider_slug: amazon-forecast
slug: amazon-forecast-agentic-access
source_filename: amazon-forecast-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-forecast-dataset-groups-api-openapi.yml, openapi/amazon-forecast-dataset-import-job-api-openapi.yml,\n  openapi/amazon-forecast-datasets-api-openapi.yml, openapi/amazon-forecast-explainability-api-openapi.yml,\n  openapi/amazon-forecast-explainability-export-api-openapi.yml, openapi/amazon-forecast-export-jobs-api-openapi.yml,\n  openapi/amazon-forecast-forecast-export-job-api-openapi.yml, openapi/amazon-forecast-forecasts-api-openapi.yml,\n  openapi/amazon-forecast-monitor-api-openapi.yml, openapi/amazon-forecast-operations-api-openapi.yml,\n  openapi/amazon-forecast-predictor-backtest-export-job-api-openapi.yml, openapi/amazon-forecast-predictors-api-openapi.yml,\n  openapi/amazon-forecast-resource-api-openapi.yml, openapi/amazon-forecast-tags-api-openapi.yml,\n  openapi/amazon-forecast-what-if-analysis-api-openapi.yml, openapi/amazon-forecast-what-if-forecast-api-openapi.yml,\n  openapi/amazon-forecast-what-if-forecast-export-api-openapi.yml\n\
  description: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 64\n  by_action_class:\n    acting: 49\n    connected: 15\n  by_consequence:\n    write: 48\n    read: 15\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /#CreateDatasetGroup\n  method: post\n  operationId: CreateDatasetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteDatasetGroup\n  method: post\n  operationId: DeleteDatasetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeDatasetGroup\n  method: post\n  operationId: DescribeDatasetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListDatasetGroups\n  method: post\n  operationId: ListDatasetGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateDatasetGroup\n  method: post\n  operationId: UpdateDatasetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateDatasetImportJob\n  method: post\n  operationId: CreateDatasetImportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteDatasetImportJob\n  method: post\n  operationId: DeleteDatasetImportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeDatasetImportJob\n  method: post\n  operationId: DescribeDatasetImportJob\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListDatasetImportJobs\n  method: post\n  operationId: ListDatasetImportJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateDataset\n  method: post\n  operationId: CreateDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteDataset\n  method: post\n  operationId: DeleteDataset\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeDataset\n  method: post\n  operationId: DescribeDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListDatasets\n  method: post\n  operationId: ListDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateExplainability\n  method: post\n  operationId: CreateExplainability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteExplainability\n  method: post\n  operationId: DeleteExplainability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeExplainability\n  method: post\n  operationId: DescribeExplainability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListExplainabilities\n  method: post\n  operationId: ListExplainabilities\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateExplainabilityExport\n  method: post\n  operationId: CreateExplainabilityExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteExplainabilityExport\n  method: post\n  operationId: DeleteExplainabilityExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeExplainabilityExport\n  method: post\n  operationId: DescribeExplainabilityExport\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListExplainabilityExports\n  method: post\n  operationId: ListExplainabilityExports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateForecastExportJob\n  method: post\n  operationId: CreateForecastExportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateForecastExportJob\n  method: post\n  operationId: CreateForecastExportJob\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteForecastExportJob\n  method: post\n  operationId: DeleteForecastExportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeForecastExportJob\n  method: post\n  operationId: DescribeForecastExportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListForecastExportJobs\n\
  \  method: post\n  operationId: ListForecastExportJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateForecast\n  method: post\n  operationId: CreateForecast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteForecast\n  method: post\n  operationId: DeleteForecast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeForecast\n  method: post\n  operationId: DescribeForecast\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListForecasts\n  method: post\n  operationId: ListForecasts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateMonitor\n  method: post\n  operationId: CreateMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteMonitor\n  method: post\n  operationId: DeleteMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeMonitor\n  method: post\n  operationId: DescribeMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListMonitors\n  method: post\n  operationId: ListMonitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ResumeResource\n  method: post\n  operationId: ResumeResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateAutoPredictor\n  method: post\n  operationId: CreateAutoPredictor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeAutoPredictor\n  method: post\n  operationId: DescribeAutoPredictor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteResourceTree\n  method: post\n  operationId: DeleteResourceTree\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetAccuracyMetrics\n  method: post\n  operationId: GetAccuracyMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListMonitorEvaluations\n  method: post\n  operationId: ListMonitorEvaluations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListWhatIfAnalyses\n  method: post\n  operationId: ListWhatIfAnalyses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreatePredictorBacktestExportJob\n  method: post\n  operationId: CreatePredictorBacktestExportJob\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeletePredictorBacktestExportJob\n  method: post\n  operationId: DeletePredictorBacktestExportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribePredictorBacktestExportJob\n  method: post\n  operationId: DescribePredictorBacktestExportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /#ListPredictorBacktestExportJobs\n  method: post\n  operationId: ListPredictorBacktestExportJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreatePredictor\n  method: post\n  operationId: CreatePredictor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeletePredictor\n  method: post\n  operationId: DeletePredictor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribePredictor\n  method: post\n\
  \  operationId: DescribePredictor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListPredictors\n  method: post\n  operationId: ListPredictors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#StopResource\n  method: post\n  operationId: StopResource\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#TagResource\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UntagResource\n  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListTagsForResource\n  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateWhatIfAnalysis\n  method: post\n  operationId: CreateWhatIfAnalysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteWhatIfAnalysis\n  method: post\n  operationId: DeleteWhatIfAnalysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeWhatIfAnalysis\n  method: post\n  operationId: DescribeWhatIfAnalysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateWhatIfForecast\n  method: post\n  operationId: CreateWhatIfForecast\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteWhatIfForecast\n  method: post\n  operationId: DeleteWhatIfForecast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeWhatIfForecast\n  method: post\n  operationId: DescribeWhatIfForecast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /#ListWhatIfForecasts\n  method: post\n  operationId: ListWhatIfForecasts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateWhatIfForecastExport\n  method: post\n  operationId: CreateWhatIfForecastExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteWhatIfForecastExport\n  method: post\n  operationId: DeleteWhatIfForecastExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeWhatIfForecastExport\n\
  \  method: post\n  operationId: DescribeWhatIfForecastExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListWhatIfForecastExports\n  method: post\n  operationId: ListWhatIfForecastExports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amazon-forecast/agentic-access/amazon-forecast-agentic-access.yml
summary_line: 64 operations · 49 acting · 1 human-in-the-loop
tags:
- Amazon Web Services
- Forecasting
- Machine Learning
- Predictive Analytics
- Time Series
---
