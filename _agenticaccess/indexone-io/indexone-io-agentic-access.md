---
acting_count: 25
action_class_counts:
  acting: 25
  connected: 16
api_specs:
- filename: indexone-io-api-keys-api-openapi.yml
  format: yaml
  label: Index One API Keys API
  slug: indexone-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-api-keys-api-openapi.yml
- filename: indexone-io-authentication-api-openapi.yml
  format: yaml
  label: Index One Authentication API
  slug: indexone-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-authentication-api-openapi.yml
- filename: indexone-io-backtests-api-openapi.yml
  format: yaml
  label: Index One Backtests API
  slug: indexone-io-backtests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-backtests-api-openapi.yml
- filename: indexone-io-data-query-api-openapi.yml
  format: yaml
  label: Index One Data Query API
  slug: indexone-io-data-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-data-query-api-openapi.yml
- filename: indexone-io-datasets-api-openapi.yml
  format: yaml
  label: Index One Datasets API
  slug: indexone-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-datasets-api-openapi.yml
- filename: indexone-io-deliveries-api-openapi.yml
  format: yaml
  label: Index One Deliveries API
  slug: indexone-io-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-deliveries-api-openapi.yml
- filename: indexone-io-execution-engine-api-openapi.yml
  format: yaml
  label: Index One Execution Engine API
  slug: indexone-io-execution-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-execution-engine-api-openapi.yml
- filename: indexone-io-executions-api-openapi.yml
  format: yaml
  label: Index One Executions API
  slug: indexone-io-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-executions-api-openapi.yml
- filename: indexone-io-teams-api-openapi.yml
  format: yaml
  label: Index One Teams API
  slug: indexone-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-teams-api-openapi.yml
- filename: indexone-io-users-api-openapi.yml
  format: yaml
  label: Index One Users API
  slug: indexone-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-users-api-openapi.yml
- filename: indexone-io-workflows-api-openapi.yml
  format: yaml
  label: Index One Workflows API
  slug: indexone-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-workflows-api-openapi.yml
consequence_counts:
  read: 16
  safety-critical: 4
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Index One Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /forgot_password
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /forgot_password/confirm
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /teams/{id}/keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /workflows/{workflow_id}
operation_count: 41
overview: 'Index One exposes 41 API operations that an AI agent could call, of which 25 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 21 write, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Index One
provider_slug: indexone-io
slug: indexone-io-agentic-access
source_filename: indexone-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/indexone-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 16\n    acting: 25\n  by_consequence:\n    read: 16\n    write: 21\n    safety-critical: 4\n  human_in_the_loop_required: 4\noperations:\n- path: /backtests/{backtest_id}\n  method: get\n  operationId: getBacktest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset\n  method: post\n  operationId: createDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dataset\n  method: get\n  operationId: listDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/{dataset_id}\n  method: get\n  operationId: getDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/{dataset_id}\n  method: patch\n  operationId: patchDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dataset/{dataset_id}\n  method: delete\n  operationId: deleteDataset\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dataset/{dataset_id}/mutation\n  method: post\n  operationId: mutateDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dataset/{dataset_id}/presigned_url\n  method: post\n  operationId: createDatasetPresignedUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /deliveries\n  method: post\n  operationId: createDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deliveries/{id}\n  method: get\n  operationId: listTeamDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deliveries/{id}\n  method: patch\n  operationId: patchDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deliveries/{id}\n  method: delete\n  operationId: deleteDelivery\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deliveries/{id}/executions\n  method: get\n  operationId: listDeliveryExecutions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /execute\n  method: post\n  operationId: executeOperations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /forgot_password\n  method: post\n  operationId: forgotPassword\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /forgot_password/confirm\n  method: post\n  operationId: confirmForgotPassword\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /query\n  method: get\n  operationId: queryTable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /refresh_token\n  method: post\n  operationId: refreshToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schema\n  method: get\n  operationId: getOperationSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /self\n  method: get\n  operationId: getSelf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signin\n  method: post\n  operationId: signIn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signup\n  method: post\n  operationId: signUp\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signup/confirm\n  method: post\n  operationId: confirmSignUp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signup/resend\n  method: post\n  operationId: resendConfirmationCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /simulate\n  method: post\n  operationId: simulateWorkflow\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}\n  method: get\n  operationId: getTeam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}\n  method: patch\n  operationId: patchTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}/billing\n  method: post\n  operationId: teamBilling\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}/indices\n  method: get\n  operationId: getTeamIndices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/invite\n  method: post\n  operationId: inviteTeamMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}/keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}/keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/keys/{key_id}\n  method: delete\n  operationId: deleteApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /validate\n  method: post\n  operationId: validate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows\n  method: post\n  operationId: createWorkflow\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows\n  method: get\n  operationId: listWorkflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{workflow_id}\n  method: get\n  operationId: getWorkflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{workflow_id}\n  method: patch\n  operationId: patchWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /workflows/{workflow_id}\n  method: delete\n  operationId: deleteWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/{workflow_id}/executions\n  method: get\n  operationId: listWorkflowExecutions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{workflow_id}/executions/{execution_id}\n  method: get\n  operationId: getWorkflowExecution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/indexone-io/agentic-access/indexone-io-agentic-access.yml
summary_line: 41 operations · 25 acting · 4 human-in-the-loop
tags:
- Indices
- Index Calculation
- Backtesting
- Financial Data
- Investment Management
- ETFs
- MCP
- Fintech
---
