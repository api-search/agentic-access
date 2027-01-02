---
acting_count: 60
action_class_counts:
  acting: 60
  connected: 27
api_specs:
- filename: yunqi-analytics-agent-api-openapi.yml
  format: yaml
  label: Yunqi Analytics Agent Open API
  slug: yunqi-analytics-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-analytics-agent-api-openapi.yml
- filename: yunqi-ai-gateway-api-openapi.yml
  format: yaml
  label: Yunqi AI Gateway API
  slug: yunqi-ai-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-ai-gateway-api-openapi.yml
- filename: yunqi-dqc-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Dqc API
  slug: yunqi-dqc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-dqc-api-openapi.yml
- filename: yunqi-instance-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Instance API
  slug: yunqi-instance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-instance-api-openapi.yml
- filename: yunqi-multirealtimeditask-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Multi Realtime Di Task API
  slug: yunqi-multirealtimeditask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-multirealtimeditask-api-openapi.yml
- filename: yunqi-realtimetask-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Realtime Task API
  slug: yunqi-realtimetask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-realtimetask-api-openapi.yml
- filename: yunqi-scheduletask-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Schedule Task API
  slug: yunqi-scheduletask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-scheduletask-api-openapi.yml
- filename: yunqi-user-management-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) User Management API
  slug: yunqi-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-user-management-api-openapi.yml
- filename: yunqi-virtualcluster-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Virtual Cluster API
  slug: yunqi-virtualcluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-virtualcluster-api-openapi.yml
- filename: yunqi-workspace-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Workspace API
  slug: yunqi-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-workspace-api-openapi.yml
- filename: yunqi-data-source-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Data Source API
  slug: yunqi-data-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-data-source-api-openapi.yml
- filename: yunqi-datasource-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Data Source API
  slug: yunqi-datasource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-datasource-api-openapi.yml
consequence_counts:
  read: 27
  safety-critical: 8
  write: 52
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 8
kind: agentic-access
layout: agentic-access
method: generated
name: Yunqi (ClickZetta / Singdata Lakehouse) Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /open/text2insight/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /openapi/v2/di/killMultiRealTimeDiTable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /openapi/v2/di/stopMultiRealTimeDi
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /openapi/v2/di/stopMultiRealTimeDiTable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /openapi/v2/realtime/stopRealtimeTask
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /openapi/v2/scheduler/task/kill
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /openapi/v2/users/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /openapi/v2/vcluster/stop
operation_count: 87
overview: 'Yunqi (ClickZetta / Singdata Lakehouse) exposes 87 API operations that an AI agent could call, of which 60 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read, 52 write, and 8 safety-critical.


  8 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Yunqi (ClickZetta / Singdata Lakehouse)
provider_slug: yunqi
slug: yunqi-agentic-access
source_filename: yunqi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/yunqi-ai-gateway-api-openapi.yml, openapi/yunqi-analytics-agent-api-openapi.yml,\n  openapi/yunqi-data-source-api-openapi.yml, openapi/yunqi-datasource-api-openapi.yml, openapi/yunqi-dqc-api-openapi.yml,\n  openapi/yunqi-instance-api-openapi.yml, openapi/yunqi-multirealtimeditask-api-openapi.yml,\n  openapi/yunqi-realtimetask-api-openapi.yml, openapi/yunqi-scheduletask-api-openapi.yml, openapi/yunqi-user-management-api-openapi.yml,\n  openapi/yunqi-virtualcluster-api-openapi.yml, openapi/yunqi-workspace-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 87\n  by_action_class:\n    acting: 60\n    connected: 27\n  by_consequence:\n    write: 52\n    read: 27\n    safety-critical:\
  \ 8\n  human_in_the_loop_required: 8\noperations:\n- path: /v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages\n  method: post\n  operationId: createMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/embeddings/multimodal\n  method: post\n  operationId: createMultimodalEmbedding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open/api/v1/appSecretKey/generateAuthToken\n  method: get\n  operationId: generateAuthToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /open/session/safe_new\n  method: post\n  operationId: createSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open/text2insight/query\n  method: post\n  operationId: queryText2Insight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /open/safe_question_poll\n\
  \  method: post\n  operationId: pollQuestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open/text2insight/stop\n  method: post\n  operationId: stopText2Insight\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /openapi/v2/datasource/get\n  method: post\n  operationId: getDataSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/datasource/update\n  method: post\n\
  \  operationId: updateDataSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/datasource/test\n  method: post\n  operationId: testDataSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/datasource/list\n  method: post\n  operationId: listDataSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/datasource/getPublicKey\n  method: post\n  operationId: getPublicKey\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/datasource/create\n  method: post\n  operationId: createDataSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/datasource/delete\n  method: post\n  operationId: deleteDataSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/datasource/get\n  method: post\n  operationId: getDataSource\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/datasource/update\n  method: post\n  operationId: updateDataSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/datasource/test\n  method: post\n  operationId: testDataSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/datasource/list\n  method: post\n  operationId: listDataSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/datasource/getPublicKey\n  method: post\n  operationId: getPublicKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/datasource/create\n  method: post\n  operationId: createDataSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/datasource/delete\n  method: post\n  operationId: deleteDataSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /openapi/v2/dqc/rule/add\n  method: post\n  operationId: addRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/dqc/rule/entity/list\n  method: post\n  operationId: queryEntityRule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/dqc/rule/task/list\n  method: post\n  operationId: queryRuleTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/instance/create\n  method: post\n  operationId: createInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/di/executeMultiRealTimeDi\n  method: post\n  operationId: executeMultiRealtimeDi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/di/stopMultiRealTimeDi\n  method: post\n  operationId: stopMultiRealtimeDi\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /openapi/v2/di/offlineMultiRealTimeDi\n\
  \  method: post\n  operationId: offlineMultiRealtimeDi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/di/listMultiRealTimeDi\n  method: post\n  operationId: listMultiRealtimeDi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/di/fetchMultiRealTimeDiDetail\n  method: post\n  operationId: fetchMultiRealtimeDiDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/di/fetchMultiRealTimeDiStatus\n  method: post\n  operationId: fetchMultiRealtimeDiStatus\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/di/listMultiRealTimeDiTable\n  method: post\n  operationId: listMultiRealtimeDiTableIncreaseTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/di/listMultiRealTimeDiInstance\n  method: post\n  operationId: listMultiRealtimeDiTableFullDataTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/di/executeMultiRealTimeDiTable\n  method: post\n  operationId: reRunMultiRealtimeDiTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /openapi/v2/di/stopMultiRealTimeDiTable\n  method: post\n  operationId: stopMultiRealtimeDiTable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /openapi/v2/di/killMultiRealTimeDiTable\n  method: post\n  operationId: killMultiRealtimeDiTask\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /openapi/v2/di/completeMultiRealTimeDiTable\n  method: post\n  operationId: completeMultiRealtimeDiTable\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/di/priorityExecutionMultiRealTimeDiTable\n  method: post\n  operationId: priorityExecutionMultiRealTimeDiTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/realtime/startRealtimeTask\n  method: post\n  operationId: startRealtimeTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /openapi/v2/realtime/stopRealtimeTask\n  method: post\n  operationId: stopRealtimeTask\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /openapi/v2/realtime/offlineRealtimeTask\n  method: post\n  operationId: offlineRealtimeTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/realtime/getRealtimeTaskDetail\n  method: post\n  operationId: getRealtimeTaskDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/realtime/listRealtimeTask\n  method: post\n  operationId: listRealtimeTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/scheduler/task/add\n  method: post\n  operationId: createTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/task/saveContent\n  method: post\n  operationId: saveTaskContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /openapi/v2/scheduler/task/saveConfig\n  method: post\n  operationId: saveTaskConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/task/lastRecord\n  method: post\n  operationId: fetchTaskLastInstanceRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/scheduler/task/lastLog\n  method: post\n  operationId: fetchTaskInstanceLastLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/scheduler/task/delete\n  method: post\n  operationId: deleteTask\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/task/adhoc/execute\n  method: post\n  operationId: taskAdhocExecute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/task/kill\n  method: post\n  operationId: killAdhocTaskInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /openapi/v2/scheduler/task/adhocLastRecord\n  method: post\n  operationId: fetchAdhocTaskInstanceLastRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/scheduler/task/adhocResult\n  method: post\n  operationId: fetchAdhocTaskInstanceResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/scheduler/task/submit\n  method: post\n  operationId: submitTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/task/offline\n  method: post\n  operationId: offlineTask\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/task/rerun\n  method: post\n  operationId: rerunTaskInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/task/getDetail\n  method: post\n  operationId: getTaskDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/scheduler/task/list\n  method: post\n  operationId: listTasks\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/scheduler/task/instance/list\n  method: post\n  operationId: listTaskInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/scheduler/task/execute\n  method: post\n  operationId: executeTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/task/suspend\n  method: post\n  operationId: suspendTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/task/resume\n  method: post\n  operationId: resumeTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/folder/add\n  method: post\n  operationId: createFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/folder/list\n  method: post\n  operationId: listFolder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /openapi/v2/scheduler/flow/node/add\n  method: post\n  operationId: flowNodeCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/flow/node/remove\n  method: post\n  operationId: flowNodeRemove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/flow/node/bind\n  method: post\n  operationId: flowNodeBind\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/flow/node/unbind\n  method: post\n  operationId: flowNodeUnbind\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/flow/submit\n  method: post\n  operationId: flowSubmit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/flow/checkSubmitStatus\n  method: post\n  operationId: flowSubmitStatusCheck\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/flow/getDag\n  method: post\n  operationId: flowDagGet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/scheduler/flow/adhoc/execute\n  method: post\n  operationId: flowAdhocExecute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /openapi/v2/scheduler/flow/node/queryAdhocInstance\n  method: post\n  operationId: flowNodeInstanceQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/users/create\n  method: post\n  operationId: createUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/users/update\n  method: post\n  operationId: updateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/users/disable\n  method: post\n  operationId: disableUser\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /openapi/v2/users/enable\n  method: post\n  operationId: enableUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/users/delete\n  method: post\n  operationId: deleteUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/vcluster/create\n  method: post\n  operationId: createVirtualCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/vcluster/delete\n  method: post\n  operationId: deleteVirtualCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/vcluster/update\n  method: post\n  operationId: updateVirtualCluster\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/vcluster/list\n  method: post\n  operationId: listVirtualCluster\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/vcluster/start\n  method: post\n  operationId: startVirtualCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/v2/vcluster/stop\n  method: post\n  operationId: stopVirtualCluster\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /openapi/v2/vcluster/get\n  method: post\n  operationId: getVirtualCluster\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/v2/workspace/create\n  method: post\n  operationId: createWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/yunqi/agentic-access/yunqi-agentic-access.yml
summary_line: 87 operations · 60 acting · 8 human-in-the-loop
tags:
- Company
- Data
- Lakehouse
- Analytics
- SQL
- Cloud
- Data Engineering
- Artificial Intelligence
- Apache Iceberg
- Database
---
