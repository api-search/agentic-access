---
acting_count: 45
action_class_counts:
  acting: 45
  connected: 26
api_specs:
- filename: auxen-ai-billing-api-openapi.yml
  format: yaml
  label: Auxen Billing API
  slug: auxen-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-billing-api-openapi.yml
- filename: auxen-ai-deployments-api-openapi.yml
  format: yaml
  label: Auxen Deployments API
  slug: auxen-ai-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-deployments-api-openapi.yml
- filename: auxen-ai-deprecated-api-openapi.yml
  format: yaml
  label: Auxen Deprecated API
  slug: auxen-ai-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-deprecated-api-openapi.yml
- filename: auxen-ai-inference-api-openapi.yml
  format: yaml
  label: Auxen Inference API
  slug: auxen-ai-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-inference-api-openapi.yml
- filename: auxen-ai-models-api-openapi.yml
  format: yaml
  label: Auxen Models API
  slug: auxen-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-models-api-openapi.yml
- filename: auxen-ai-pay-with-usdc-api-openapi.yml
  format: yaml
  label: Auxen Pay with USDC API
  slug: auxen-ai-pay-with-usdc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-pay-with-usdc-api-openapi.yml
- filename: auxen-ai-scheduling-api-openapi.yml
  format: yaml
  label: Auxen Scheduling API
  slug: auxen-ai-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-scheduling-api-openapi.yml
- filename: auxen-ai-webhooks-api-openapi.yml
  format: yaml
  label: Auxen Webhooks API
  slug: auxen-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-webhooks-api-openapi.yml
- filename: auxen-ai-workers-api-openapi.yml
  format: yaml
  label: Auxen Workers API
  slug: auxen-ai-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-workers-api-openapi.yml
consequence_counts:
  physical: 24
  read: 26
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Auxen Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/deploy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/deployments/{deploymentId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/deployments/{deploymentId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/deployments/{deploymentId}/knowledge-base
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/deployments/{deploymentId}/pause
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/deployments/{deploymentId}/resume
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/deployments/{deploymentId}/schedule
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/deployments/{deploymentId}/spending-cap
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/deployments/{deploymentId}/switch-model
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/deployments/{deploymentId}/system-prompt
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/deployments/{deploymentId}/throughput
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/instances/{instanceId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/instances/{instanceId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/instances/{instanceId}/pause
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/instances/{instanceId}/scale
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/instances/{instanceId}/schedule
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/instances/{instanceId}/spending-cap
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/instances/{instanceId}/switch-model
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/instances/{instanceId}/system-prompt
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/instances/{instanceId}/wake
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/provision
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/{deploymentId}/chat
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/{deploymentId}/v1/chat/completions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402/v1/refunds
operation_count: 71
overview: 'Auxen exposes 71 API operations that an AI agent could call, of which 45 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read, 21 write, and 24 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Auxen
provider_slug: auxen-ai
slug: auxen-ai-agentic-access
source_filename: auxen-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/auxen-ai-billing-api-openapi.yml, openapi/auxen-ai-deployments-api-openapi.yml,\n  openapi/auxen-ai-deprecated-api-openapi.yml, openapi/auxen-ai-inference-api-openapi.yml, openapi/auxen-ai-models-api-openapi.yml,\n  openapi/auxen-ai-pay-with-usdc-api-openapi.yml, openapi/auxen-ai-scheduling-api-openapi.yml,\n  openapi/auxen-ai-webhooks-api-openapi.yml, openapi/auxen-ai-workers-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 71\n  by_action_class:\n    acting: 45\n    connected: 26\n  by_consequence:\n    physical: 24\n    read: 26\n    write: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/deployments/{deploymentId}/spending-cap\n  method: patch\n  operationId:\
  \ patchV1DeploymentsByDeploymentIdSpendingCap\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/balance\n  method: get\n  operationId: getV1BillingBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/add-credits\n  method: post\n  operationId: postV1BillingAddCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/auto-recharge\n\
  \  method: get\n  operationId: getV1BillingAutoRecharge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/auto-recharge\n  method: patch\n  operationId: patchV1BillingAutoRecharge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deploy\n  method: post\n  operationId: postV1Deploy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deployments\n  method:\
  \ get\n  operationId: getV1Deployments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deployments/{deploymentId}\n  method: get\n  operationId: getV1DeploymentsByDeploymentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deployments/{deploymentId}\n  method: delete\n  operationId: deleteV1DeploymentsByDeploymentId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deployments/{deploymentId}\n  method: patch\n  operationId: patchV1DeploymentsByDeploymentId\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deployments/{deploymentId}/throughput\n  method: post\n  operationId: postV1DeploymentsByDeploymentIdThroughput\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deployments/{deploymentId}/switch-model\n  method: post\n  operationId: postV1DeploymentsByDeploymentIdSwitchModel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deployments/{deploymentId}/knowledge-base\n  method: get\n  operationId: getV1DeploymentsByDeploymentIdKnowledgeBase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deployments/{deploymentId}/knowledge-base\n  method: post\n  operationId: postV1DeploymentsByDeploymentIdKnowledgeBase\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deployments/{deploymentId}/diagnostics\n\
  \  method: get\n  operationId: getV1DeploymentsByDeploymentIdDiagnostics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deployments/{deploymentId}/system-prompt\n  method: post\n  operationId: postV1DeploymentsByDeploymentIdSystemPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/provision\n  method: post\n  operationId: postV1Provision\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/instances\n  method: get\n  operationId: getV1Instances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/instances/{instanceId}\n  method: get\n  operationId: getV1InstancesByInstanceId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/instances/{instanceId}\n  method: delete\n  operationId: deleteV1InstancesByInstanceId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/instances/{instanceId}\n\
  \  method: patch\n  operationId: patchV1InstancesByInstanceId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/instances/{instanceId}/scale\n  method: post\n  operationId: postV1InstancesByInstanceIdScale\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/instances/{instanceId}/switch-model\n  method: post\n  operationId: postV1InstancesByInstanceIdSwitchModel\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/instances/{instanceId}/pause\n  method: post\n  operationId: postV1InstancesByInstanceIdPause\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/instances/{instanceId}/wake\n  method: post\n  operationId: postV1InstancesByInstanceIdWake\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/instances/{instanceId}/schedule\n  method: get\n  operationId: getV1InstancesByInstanceIdSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/instances/{instanceId}/schedule\n  method: put\n  operationId: putV1InstancesByInstanceIdSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/instances/{instanceId}/spending-cap\n  method: patch\n  operationId: patchV1InstancesByInstanceIdSpendingCap\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/instances/{instanceId}/system-prompt\n  method: post\n  operationId: postV1InstancesByInstanceIdSystemPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{deploymentId}/chat\n  method: post\n  operationId: postV1ByDeploymentIdChat\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{deploymentId}/v1/chat/completions\n  method: post\n  operationId: postV1ByDeploymentIdV1ChatCompletions\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: getV1Models\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{modelId}\n  method: get\n  operationId: getV1ModelsByModelId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1\n  method: get\n  operationId: getX402V1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/workers\n  method: post\n  operationId: postX402V1Workers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/workers/{workerId}/budget\n  method: post\n  operationId: postX402V1WorkersByWorkerIdBudget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /x402/v1/credits\n  method: post\n  operationId: postX402V1Credits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/refunds\n  method: get\n  operationId: getX402V1Refunds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/refunds\n  method: post\n  operationId: postX402V1Refunds\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /x402/v1/refunds/{refundId}\n  method: get\n  operationId: getX402V1RefundsByRefundId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deployments/{deploymentId}/pause\n  method: post\n  operationId: postV1DeploymentsByDeploymentIdPause\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deployments/{deploymentId}/resume\n  method: post\n  operationId: postV1DeploymentsByDeploymentIdResume\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deployments/{deploymentId}/schedule\n  method: get\n  operationId: getV1DeploymentsByDeploymentIdSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deployments/{deploymentId}/schedule\n  method: put\n  operationId: putV1DeploymentsByDeploymentIdSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: getV1Webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: postV1Webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhookId}\n  method: delete\n  operationId: deleteV1WebhooksByWebhookId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhookId}/deliveries\n  method: get\n  operationId: getV1WebhooksByWebhookIdDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{webhookId}/test\n  method: post\n  operationId: postV1WebhooksByWebhookIdTest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workers\n  method: post\n  operationId: postV1Workers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workers\n  method: get\n  operationId: getV1Workers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workers/{workerId}\n\
  \  method: get\n  operationId: getV1WorkersByWorkerId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workers/{workerId}\n  method: patch\n  operationId: patchV1WorkersByWorkerId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workers/{workerId}\n  method: delete\n  operationId: deleteV1WorkersByWorkerId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workers/{workerId}/messages\n  method: post\n  operationId:\
  \ postV1WorkersByWorkerIdMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workers/{workerId}/messages\n  method: get\n  operationId: getV1WorkersByWorkerIdMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workers/{workerId}/budget\n  method: post\n  operationId: postV1WorkersByWorkerIdBudget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workers/{workerId}/pause\n  method: post\n  operationId:\
  \ postV1WorkersByWorkerIdPause\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workers/{workerId}/resume\n  method: post\n  operationId: postV1WorkersByWorkerIdResume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workers/{workerId}/wake\n  method: post\n  operationId: postV1WorkersByWorkerIdWake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workers/{workerId}/runs\n  method: get\n  operationId: getV1WorkersByWorkerIdRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workers/{workerId}/runs/{runId}\n  method: get\n  operationId: getV1WorkersByWorkerIdRunsByRunId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workers/{workerId}/approvals\n  method: get\n  operationId: getV1WorkersByWorkerIdApprovals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workers/{workerId}/approvals/{approvalId}\n  method: post\n  operationId: postV1WorkersByWorkerIdApprovalsByApprovalId\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a\n  method: post\n  operationId: postA2a\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: getWellKnownAgentCardJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections\n  method: get\n  operationId: getV1Connections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/connections\n  method: post\n  operationId: postV1Connections\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connectionId}\n  method: get\n  operationId: getV1ConnectionsByConnectionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connectionId}\n  method: delete\n  operationId: deleteV1ConnectionsByConnectionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/connections/{connectionId}/refresh\n  method: post\n  operationId: postV1ConnectionsByConnectionIdRefresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/auxen-ai/agentic-access/auxen-ai-agentic-access.yml
summary_line: 71 operations · 45 acting
tags:
- Artificial Intelligence
- Automation
- Platform
- Workers
- Productivity
---
