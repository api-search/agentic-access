---
acting_count: 53
action_class_counts:
  acting: 53
  connected: 40
api_specs:
- filename: aws-lambda-aliases-api-openapi.yml
  format: yaml
  label: AWS Lambda Aliases API
  slug: aws-lambda-aliases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-aliases-api-openapi.yml
- filename: aws-lambda-concurrency-api-openapi.yml
  format: yaml
  label: AWS Lambda Concurrency API
  slug: aws-lambda-concurrency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-concurrency-api-openapi.yml
- filename: aws-lambda-event-source-mappings-api-openapi.yml
  format: yaml
  label: AWS Lambda Event Source Mappings API
  slug: aws-lambda-event-source-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-event-source-mappings-api-openapi.yml
- filename: aws-lambda-function-url-api-openapi.yml
  format: yaml
  label: AWS Lambda Function URL API
  slug: aws-lambda-function-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-function-url-api-openapi.yml
- filename: aws-lambda-functions-api-openapi.yml
  format: yaml
  label: AWS Lambda Functions API
  slug: aws-lambda-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-functions-api-openapi.yml
- filename: aws-lambda-layers-api-openapi.yml
  format: yaml
  label: AWS Lambda Layers API
  slug: aws-lambda-layers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-layers-api-openapi.yml
- filename: aws-lambda-tags-api-openapi.yml
  format: yaml
  label: AWS Lambda Tags API
  slug: aws-lambda-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-tags-api-openapi.yml
- filename: aws-lambda-versions-api-openapi.yml
  format: yaml
  label: AWS Lambda Versions API
  slug: aws-lambda-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-versions-api-openapi.yml
- filename: aws-lambda-capacity-providers-api-openapi.yml
  format: yaml
  label: AWS Lambda Lambda Capacity Providers API
  slug: aws-lambda-capacity-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-capacity-providers-api-openapi.yml
- filename: aws-lambda-code-signing-config-api-openapi.yml
  format: yaml
  label: AWS Lambda Lambda Code Signing Config API
  slug: aws-lambda-code-signing-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-code-signing-config-api-openapi.yml
- filename: aws-lambda-event-invoke-config-api-openapi.yml
  format: yaml
  label: AWS Lambda Lambda Event Invoke Config API
  slug: aws-lambda-event-invoke-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-event-invoke-config-api-openapi.yml
- filename: aws-lambda-operations-api-openapi.yml
  format: yaml
  label: AWS Lambda Lambda Operations API
  slug: aws-lambda-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-operations-api-openapi.yml
- filename: aws-lambda-policy-api-openapi.yml
  format: yaml
  label: AWS Lambda Lambda Policy API
  slug: aws-lambda-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-policy-api-openapi.yml
- filename: aws-lambda-provisioned-concurrency-api-openapi.yml
  format: yaml
  label: AWS Lambda Lambda Provisioned Concurrency API
  slug: aws-lambda-provisioned-concurrency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-provisioned-concurrency-api-openapi.yml
- filename: aws-lambda-resource-policy-api-openapi.yml
  format: yaml
  label: AWS Lambda Lambda Resource Policy API
  slug: aws-lambda-resource-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-resource-policy-api-openapi.yml
consequence_counts:
  physical: 5
  read: 40
  safety-critical: 1
  write: 47
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: AWS Lambda Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /2025-12-01/durable-executions/{DurableExecutionArn}/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /2019-09-30/functions/{FunctionName}/provisioned-concurrency
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /2019-09-30/functions/{FunctionName}/provisioned-concurrency
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /2025-12-01/durable-execution-callbacks/{CallbackId}/fail
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /2025-12-01/durable-execution-callbacks/{CallbackId}/heartbeat
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /2025-12-01/durable-execution-callbacks/{CallbackId}/succeed
operation_count: 93
overview: 'AWS Lambda exposes 93 API operations that an AI agent could call, of which 53 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 40 read, 47 write, 5 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AWS Lambda
provider_slug: aws-lambda
slug: aws-lambda-agentic-access
source_filename: aws-lambda-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/aws-lambda-aliases-api-openapi.yml, openapi/aws-lambda-capacity-providers-api-openapi.yml,\n  openapi/aws-lambda-code-signing-config-api-openapi.yml, openapi/aws-lambda-code-signing-configs-api-openapi.yml,\n  openapi/aws-lambda-concurrency-api-openapi.yml, openapi/aws-lambda-event-invoke-config-api-openapi.yml,\n  openapi/aws-lambda-event-source-mappings-api-openapi.yml, openapi/aws-lambda-function-url-api-openapi.yml,\n  openapi/aws-lambda-functions-api-openapi.yml, openapi/aws-lambda-layers-api-openapi.yml, openapi/aws-lambda-operations-api-openapi.yml,\n  openapi/aws-lambda-policy-api-openapi.yml, openapi/aws-lambda-provisioned-concurrency-api-openapi.yml,\n  openapi/aws-lambda-resource-policy-api-openapi.yml, openapi/aws-lambda-tags-api-openapi.yml,\n  openapi/aws-lambda-versions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance\
  \ starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 93\n  by_action_class:\n    acting: 53\n    connected: 40\n  by_consequence:\n    write: 47\n    read: 40\n    physical: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /2015-03-31/functions/{FunctionName}/aliases\n  method: post\n  operationId: CreateAlias\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-03-31/functions/{FunctionName}/aliases\n  method: get\n  operationId: ListAliases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-03-31/functions/{FunctionName}/aliases/{Name}\n\
  \  method: get\n  operationId: GetAlias\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-03-31/functions/{FunctionName}/aliases/{Name}\n  method: put\n  operationId: UpdateAlias\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-03-31/functions/{FunctionName}/aliases/{Name}\n  method: delete\n  operationId: DeleteAlias\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2025-11-30/capacity-providers\n  method:\
  \ post\n  operationId: CreateCapacityProvider\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2025-11-30/capacity-providers\n  method: get\n  operationId: ListCapacityProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2025-11-30/capacity-providers/{CapacityProviderName}\n  method: get\n  operationId: GetCapacityProvider\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2025-11-30/capacity-providers/{CapacityProviderName}\n  method: put\n  operationId: UpdateCapacityProvider\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2025-11-30/capacity-providers/{CapacityProviderName}\n  method: delete\n  operationId: DeleteCapacityProvider\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2020-04-22/code-signing-configs/{CodeSigningConfigArn}\n  method: delete\n  operationId: DeleteCodeSigningConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /2020-04-22/code-signing-configs/{CodeSigningConfigArn}\n  method: get\n  operationId: GetCodeSigningConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2020-04-22/code-signing-configs/{CodeSigningConfigArn}\n  method: put\n  operationId: UpdateCodeSigningConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2020-04-22/code-signing-configs\n  method: post\n  operationId: CreateCodeSigningConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /2020-04-22/code-signing-configs\n  method: get\n  operationId: ListCodeSigningConfigs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2020-06-30/functions/{FunctionName}/code-signing-config\n  method: delete\n  operationId: DeleteFunctionCodeSigningConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2020-06-30/functions/{FunctionName}/code-signing-config\n  method: get\n  operationId: GetFunctionCodeSigningConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2020-06-30/functions/{FunctionName}/code-signing-config\n\
  \  method: put\n  operationId: PutFunctionCodeSigningConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2020-04-22/code-signing-configs/{CodeSigningConfigArn}\n  method: delete\n  operationId: DeleteCodeSigningConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2020-04-22/code-signing-configs/{CodeSigningConfigArn}\n  method: get\n  operationId: GetCodeSigningConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /2020-04-22/code-signing-configs/{CodeSigningConfigArn}\n  method: put\n  operationId: UpdateCodeSigningConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2020-04-22/code-signing-configs\n  method: post\n  operationId: CreateCodeSigningConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2020-04-22/code-signing-configs\n  method: get\n  operationId: ListCodeSigningConfigs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /2017-10-31/functions/{FunctionName}/concurrency\n  method: delete\n  operationId: DeleteFunctionConcurrency\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-10-31/functions/{FunctionName}/concurrency\n  method: put\n  operationId: PutFunctionConcurrency\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2019-09-30/functions/{FunctionName}/concurrency\n  method: get\n  operationId: GetFunctionConcurrency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /2019-09-25/functions/{FunctionName}/event-invoke-config\n  method: delete\n  operationId: DeleteFunctionEventInvokeConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2019-09-25/functions/{FunctionName}/event-invoke-config\n  method: get\n  operationId: GetFunctionEventInvokeConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2019-09-25/functions/{FunctionName}/event-invoke-config\n  method: put\n  operationId: PutFunctionEventInvokeConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2019-09-25/functions/{FunctionName}/event-invoke-config\n  method: post\n  operationId: UpdateFunctionEventInvokeConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2019-09-25/functions/{FunctionName}/event-invoke-config/list\n  method: get\n  operationId: ListFunctionEventInvokeConfigs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-03-31/event-source-mappings\n  method: post\n  operationId: CreateEventSourceMapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-03-31/event-source-mappings\n  method: get\n  operationId: ListEventSourceMappings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-03-31/event-source-mappings/{UUID}\n  method: get\n  operationId: GetEventSourceMapping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-03-31/event-source-mappings/{UUID}\n  method: put\n  operationId: UpdateEventSourceMapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-03-31/event-source-mappings/{UUID}\n  method: delete\n  operationId: DeleteEventSourceMapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2021-10-31/functions/{FunctionName}/url\n  method: post\n  operationId: CreateFunctionUrlConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2021-10-31/functions/{FunctionName}/url\n  method: delete\n  operationId: DeleteFunctionUrlConfig\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2021-10-31/functions/{FunctionName}/url\n  method: get\n  operationId: GetFunctionUrlConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2021-10-31/functions/{FunctionName}/url\n  method: put\n  operationId: UpdateFunctionUrlConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-03-31/functions/{FunctionName}\n  method: delete\n  operationId: DeleteFunction\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-03-31/functions/{FunctionName}\n  method: get\n  operationId: GetFunction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2020-04-22/code-signing-configs/{CodeSigningConfigArn}/functions\n  method: get\n  operationId: ListFunctionsByCodeSigningConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-03-31/functions\n  method: post\n  operationId: CreateFunction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-03-31/functions\n  method: get\n  operationId: ListFunctions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2018-10-31/layers\n  method: get\n  operationId: ListLayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2018-10-31/layers?find=LayerVersion\n  method: get\n  operationId: GetLayerVersionByArn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2016-08-19/account-settings\n  method: get\n  operationId: GetAccountSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /2025-12-01/durable-execution-callbacks/{CallbackId}/fail\n  method: post\n  operationId: SendDurableExecutionCallbackFailure\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2025-12-01/durable-execution-callbacks/{CallbackId}/heartbeat\n  method: post\n  operationId: SendDurableExecutionCallbackHeartbeat\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2025-12-01/durable-execution-callbacks/{CallbackId}/succeed\n\
  \  method: post\n  operationId: SendDurableExecutionCallbackSuccess\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2025-11-30/capacity-providers/{CapacityProviderName}/function-versions\n  method: get\n  operationId: ListFunctionVersionsByCapacityProvider\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2025-12-01/durable-executions/{DurableExecutionArn}/checkpoint\n  method: post\n  operationId: CheckpointDurableExecution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2025-12-01/durable-executions/{DurableExecutionArn}/history\n  method: get\n  operationId: GetDurableExecutionHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2025-12-01/durable-executions/{DurableExecutionArn}/state\n  method: get\n  operationId: GetDurableExecutionState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2025-12-01/durable-executions/{DurableExecutionArn}/stop\n  method: post\n  operationId: StopDurableExecution\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n   \
  \ escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /2025-12-01/durable-executions/{DurableExecutionArn}\n  method: get\n  operationId: GetDurableExecution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2025-12-01/functions/{FunctionName}/durable-executions\n  method: get\n  operationId: ListDurableExecutionsByFunction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-03-31/functions/{FunctionName}/code\n  method: put\n  operationId: UpdateFunctionCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-03-31/functions/{FunctionName}/configuration\n\
  \  method: put\n  operationId: UpdateFunctionConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-03-31/functions/{FunctionName}/configuration\n  method: get\n  operationId: GetFunctionConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2024-08-31/functions/{FunctionName}/recursion-config\n  method: get\n  operationId: GetFunctionRecursionConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2024-08-31/functions/{FunctionName}/recursion-config\n  method: put\n  operationId: PutFunctionRecursionConfig\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2025-11-30/functions/{FunctionName}/function-scaling-config\n  method: get\n  operationId: GetFunctionScalingConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2025-11-30/functions/{FunctionName}/function-scaling-config\n  method: put\n  operationId: PutFunctionScalingConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2021-07-20/functions/{FunctionName}/runtime-management-config\n\
  \  method: get\n  operationId: GetRuntimeManagementConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2021-07-20/functions/{FunctionName}/runtime-management-config\n  method: put\n  operationId: PutRuntimeManagementConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-03-31/functions/{FunctionName}/invocations\n  method: post\n  operationId: Invoke\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2014-11-13/functions/{FunctionName}/invoke-async\n\
  \  method: post\n  operationId: InvokeAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2021-11-15/functions/{FunctionName}/response-streaming-invocations\n  method: post\n  operationId: InvokeWithResponseStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2021-10-31/functions/{FunctionName}/urls\n  method: get\n  operationId: ListFunctionUrlConfigs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-03-31/functions/{FunctionName}/policy\n\
  \  method: get\n  operationId: GetPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-03-31/functions/{FunctionName}/policy\n  method: post\n  operationId: AddPermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2018-10-31/layers/{LayerName}/versions/{VersionNumber}/policy\n  method: post\n  operationId: AddLayerVersionPermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2018-10-31/layers/{LayerName}/versions/{VersionNumber}/policy\n\
  \  method: get\n  operationId: GetLayerVersionPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2018-10-31/layers/{LayerName}/versions/{VersionNumber}/policy/{StatementId}\n  method: delete\n  operationId: RemoveLayerVersionPermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-03-31/functions/{FunctionName}/policy/{StatementId}\n  method: delete\n  operationId: RemovePermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /2019-09-30/functions/{FunctionName}/provisioned-concurrency?List=ALL\n  method: get\n  operationId: ListProvisionedConcurrencyConfigs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2019-09-30/functions/{FunctionName}/provisioned-concurrency\n  method: put\n  operationId: PutProvisionedConcurrencyConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2019-09-30/functions/{FunctionName}/provisioned-concurrency\n  method: get\n  operationId: GetProvisionedConcurrencyConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /2019-09-30/functions/{FunctionName}/provisioned-concurrency\n  method: delete\n  operationId: DeleteProvisionedConcurrencyConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2026-07-09/resource-policy/{ResourceArn}\n  method: delete\n  operationId: DeleteResourcePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2026-07-09/resource-policy/{ResourceArn}\n  method: get\n  operationId: GetResourcePolicy\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2026-07-09/resource-policy/{ResourceArn}\n  method: put\n  operationId: PutResourcePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-03-31/tags/{Resource}\n  method: get\n  operationId: ListTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2017-03-31/tags/{Resource}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-03-31/tags/{Resource}\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2015-03-31/functions/{FunctionName}/versions\n  method: get\n  operationId: ListVersionsByFunction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2015-03-31/functions/{FunctionName}/versions\n  method: post\n  operationId: PublishVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2018-10-31/layers/{LayerName}/versions/{VersionNumber}\n  method: delete\n  operationId: DeleteLayerVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2018-10-31/layers/{LayerName}/versions/{VersionNumber}\n  method: get\n  operationId: GetLayerVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2018-10-31/layers/{LayerName}/versions\n  method: post\n  operationId: PublishLayerVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2018-10-31/layers/{LayerName}/versions\n  method: get\n  operationId: ListLayerVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/aws-lambda/agentic-access/aws-lambda-agentic-access.yml
summary_line: 93 operations · 53 acting · 1 human-in-the-loop
tags:
- Serverless
- Monitoring
- Observability
- Logging
- Telemetry
- AWS Lambda
---
