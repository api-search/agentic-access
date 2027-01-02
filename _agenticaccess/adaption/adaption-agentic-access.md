---
acting_count: 34
action_class_counts:
  acting: 34
  connected: 31
api_specs:
- filename: adaption-datasets-api-openapi.yml
  format: yaml
  label: Adaption Datasets API
  slug: adaption-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-datasets-api-openapi.yml
- filename: adaption-autoscientist-api-openapi.yml
  format: yaml
  label: Adaption Autoscientist API
  slug: adaption-autoscientist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-autoscientist-api-openapi.yml
- filename: adaption-dataset-api-openapi.yml
  format: yaml
  label: Adaption Dataset API
  slug: adaption-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-dataset-api-openapi.yml
- filename: adaption-invent-api-openapi.yml
  format: yaml
  label: Adaption Invent API
  slug: adaption-invent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-invent-api-openapi.yml
- filename: adaption-leaderboard-api-openapi.yml
  format: yaml
  label: Adaption Leaderboard API
  slug: adaption-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-leaderboard-api-openapi.yml
- filename: adaption-models-api-openapi.yml
  format: yaml
  label: Adaption Models API
  slug: adaption-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-models-api-openapi.yml
- filename: adaption-responses-api-openapi.yml
  format: yaml
  label: Adaption Responses API
  slug: adaption-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-responses-api-openapi.yml
- filename: adaption-stacks-api-openapi.yml
  format: yaml
  label: Adaption Stacks API
  slug: adaption-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-stacks-api-openapi.yml
- filename: adaption-tools-api-openapi.yml
  format: yaml
  label: Adaption Tools API
  slug: adaption-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-tools-api-openapi.yml
- filename: adaption-training-models-api-openapi.yml
  format: yaml
  label: Adaption Training Models API
  slug: adaption-training-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-training-models-api-openapi.yml
- filename: adaption-chat-completions-api-openapi.yml
  format: yaml
  label: Adaption Chat Completions API
  slug: adaption-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-chat-completions-api-openapi.yml
consequence_counts:
  read: 31
  write: 34
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Adaption Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 65
overview: 'Adaption exposes 65 API operations that an AI agent could call, of which 34 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read and 34 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Adaption
provider_slug: adaption
slug: adaption-agentic-access
source_filename: adaption-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: generated\nsource: openapi/adaption-datasets-api-openapi.yml, openapi/adaption-openapi.json, openapi/adaption-upload-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 65\n  by_action_class:\n    acting: 34\n    connected: 31\n  by_consequence:\n    write: 34\n    read: 31\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/datasets\n  method: post\n  operationId: createDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets\n  method:\
  \ get\n  operationId: listDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{dataset_id}\n  method: get\n  operationId: getDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{dataset_id}/status\n  method: get\n  operationId: getDatasetStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{dataset_id}/evaluation\n  method: get\n  operationId: getDatasetEvaluation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{dataset_id}/run\n  method: post\n  operationId: runDataset\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{dataset_id}/download\n  method: get\n  operationId: downloadDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{dataset_id}/publish\n  method: post\n  operationId: publishDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chat/completions\n  method: post\n  operationId: ChatCompletionsController_create\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools\n  method: get\n  operationId: ToolsController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/upload/initiate\n  method: post\n  operationId: DatasetController_initiateUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/upload/complete\n  method: post\n  operationId: DatasetController_completeUpload\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/upload/initiate-batch\n  method: post\n  operationId: DatasetController_initiateBatchUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/upload/complete-batch\n  method: post\n  operationId: DatasetController_completeBatchUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/datasets\n  method: post\n  operationId: DatasetController_createDatasetPublic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets\n  method: get\n  operationId: DatasetController_getDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{dataset_id}/upload/complete\n  method: post\n  operationId: DatasetController_completeUploadById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/datasets/{dataset_id}/status\n  method: get\n  operationId: DatasetController_getDatasetStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{dataset_id}/evaluation\n  method: get\n  operationId: DatasetController_getDatasetEvaluation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{dataset_id}\n  method: get\n  operationId: DatasetController_getDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{dataset_id}\n  method: delete\n  operationId: DatasetController_deleteDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{dataset_id}/finetune/best-launch-config\n  method: get\n  operationId: DatasetController_getDatasetBestFinetuneLaunchConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{dataset_id}/export-links\n  method: get\n  operationId: DatasetController_getDatasetExportLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{dataset_id}/preprocessing-credits\n  method: get\n  operationId: DatasetController_getPreprocessingCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/datasets/{dataset_id}/launch-preprocessing\n  method: post\n  operationId: DatasetController_launchPreprocessing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{dataset_id}/augment\n  method: post\n  operationId: DatasetController_augmentDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{dataset_id}/translate\n  method: post\n  operationId: DatasetController_translateDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{dataset_id}/localize\n  method: post\n  operationId: DatasetController_localizeDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{dataset_id}/adapt\n  method: post\n  operationId: DatasetController_adaptPipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{dataset_id}/run\n\
  \  method: post\n  operationId: DatasetController_runPipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{dataset_id}/extend-trajectories\n  method: post\n  operationId: DatasetController_extendTrajectories\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{dataset_id}/download\n  method: get\n  operationId: DatasetController_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/datasets/{dataset_id}/publish\n  method: post\n  operationId: DatasetController_publishDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/combine/validate\n  method: post\n  operationId: DatasetController_validateCombine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/combine\n  method: post\n  operationId: DatasetController_combine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/datasets/{dataset_id}/custom-evals\n  method: post\n  operationId: CustomEvalController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{dataset_id}/custom-evals\n  method: get\n  operationId: CustomEvalController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{dataset_id}/custom-evals/{custom_eval_id}\n  method: get\n  operationId: CustomEvalController_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{dataset_id}/retrieval-index\n  method: post\n  operationId:\
  \ RetrievalIndexController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{dataset_id}/retrieval-index\n  method: get\n  operationId: RetrievalIndexController_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/autoscientist\n  method: post\n  operationId: AutoScientistPublicController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/autoscientist\n  method: get\n  operationId:\
  \ AutoScientistPublicController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/autoscientist/recommend-hyperparams\n  method: post\n  operationId: AutoScientistPublicController_recommendHyperparams\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/autoscientist/models\n  method: get\n  operationId: AutoScientistPublicController_listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/autoscientist/{experiment_id}\n  method: get\n  operationId: AutoScientistPublicController_retrieve\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/autoscientist/{experiment_id}/cancel\n  method: post\n  operationId: AutoScientistPublicController_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/autoscientist/{experiment_id}/download\n  method: get\n  operationId: AutoScientistPublicController_download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/training-models\n  method: get\n  operationId: FinetuneModelsPublicController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/stacks\n  method: post\n  operationId: InferenceStacksPublicController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stacks\n  method: get\n  operationId: InferenceStacksPublicController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stacks/{stack_id}\n  method: get\n  operationId: InferenceStacksPublicController_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stacks/{stack_id}\n  method: patch\n  operationId: InferenceStacksPublicController_update\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stacks/{stack_id}\n  method: delete\n  operationId: InferenceStacksPublicController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/invent/domains\n  method: get\n  operationId: InventPublicController_domains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/invent\n  method: post\n  operationId: InventEntryController_create\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/leaderboard/overview\n  method: get\n  operationId: LeaderboardController_getOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leaderboard\n  method: get\n  operationId: LeaderboardController_getLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/models\n  method: get\n  operationId: ModelsController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/responses\n\
  \  method: post\n  operationId: ResponsesController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/responses/{response_id}/input_items\n  method: get\n  operationId: ResponsesController_listInputItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/responses/{response_id}\n  method: get\n  operationId: ResponsesController_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/responses/{response_id}\n  method: delete\n  operationId: ResponsesController_delete\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/upload/initiate\n  method: post\n  operationId: initiateUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/upload/complete\n  method: post\n  operationId: completeUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{dataset_id}/upload/complete\n\
  \  method: post\n  operationId: completeUploadById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/adaption/agentic-access/adaption-agentic-access.yml
summary_line: 65 operations · 34 acting
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Training Data
- Datasets
- Data Augmentation
- LLM
- Model Training
- Developer Tools
---
