---
acting_count: 29
action_class_counts:
  acting: 29
  connected: 24
api_specs:
- filename: scaledthought-com-account-api-openapi.yml
  format: yaml
  label: ScaledThought Account API
  slug: scaledthought-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-account-api-openapi.yml
- filename: scaledthought-com-accounts-api-openapi.yml
  format: yaml
  label: ScaledThought Accounts API
  slug: scaledthought-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-accounts-api-openapi.yml
- filename: scaledthought-com-batches-api-openapi.yml
  format: yaml
  label: ScaledThought Batches API
  slug: scaledthought-com-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-batches-api-openapi.yml
- filename: scaledthought-com-billing-api-openapi.yml
  format: yaml
  label: ScaledThought Billing API
  slug: scaledthought-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-billing-api-openapi.yml
- filename: scaledthought-com-dashboard-api-openapi.yml
  format: yaml
  label: ScaledThought Dashboard API
  slug: scaledthought-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-dashboard-api-openapi.yml
- filename: scaledthought-com-device-api-openapi.yml
  format: yaml
  label: ScaledThought Device API
  slug: scaledthought-com-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-device-api-openapi.yml
- filename: scaledthought-com-files-api-openapi.yml
  format: yaml
  label: ScaledThought Files API
  slug: scaledthought-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-files-api-openapi.yml
- filename: scaledthought-com-fine-tuning-api-openapi.yml
  format: yaml
  label: ScaledThought Fine Tuning API
  slug: scaledthought-com-fine-tuning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-fine-tuning-api-openapi.yml
- filename: scaledthought-com-keys-api-openapi.yml
  format: yaml
  label: ScaledThought Keys API
  slug: scaledthought-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-keys-api-openapi.yml
- filename: scaledthought-com-mcp-api-openapi.yml
  format: yaml
  label: ScaledThought MCP API
  slug: scaledthought-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-mcp-api-openapi.yml
- filename: scaledthought-com-members-api-openapi.yml
  format: yaml
  label: ScaledThought Members API
  slug: scaledthought-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-members-api-openapi.yml
- filename: scaledthought-com-messages-api-openapi.yml
  format: yaml
  label: ScaledThought Messages API
  slug: scaledthought-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-messages-api-openapi.yml
- filename: scaledthought-com-models-api-openapi.yml
  format: yaml
  label: ScaledThought Models API
  slug: scaledthought-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-models-api-openapi.yml
- filename: scaledthought-com-status-api-openapi.yml
  format: yaml
  label: ScaledThought Status API
  slug: scaledthought-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-status-api-openapi.yml
- filename: scaledthought-com-trial-api-openapi.yml
  format: yaml
  label: ScaledThought Trial API
  slug: scaledthought-com-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-trial-api-openapi.yml
- filename: scaledthought-com-usage-api-openapi.yml
  format: yaml
  label: ScaledThought Usage API
  slug: scaledthought-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-usage-api-openapi.yml
- filename: scaledthought-com-videos-api-openapi.yml
  format: yaml
  label: ScaledThought Videos API
  slug: scaledthought-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-videos-api-openapi.yml
- filename: scaledthought-com-webhooks-api-openapi.yml
  format: yaml
  label: ScaledThought Webhooks API
  slug: scaledthought-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 24
  safety-critical: 4
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: ScaledThought Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/account
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /v1/billing/auto-reload
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/keys/self
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/keys/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/topup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/messages/count_tokens
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/videos/{id}
operation_count: 53
overview: 'ScaledThought exposes 53 API operations that an AI agent could call, of which 29 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 22 write, 3 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ScaledThought
provider_slug: scaledthought-com
slug: scaledthought-com-agentic-access
source_filename: scaledthought-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/scaledthought-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 53\n  by_action_class:\n    acting: 29\n    connected: 24\n  by_consequence:\n    write: 22\n    read: 24\n    safety-critical: 4\n    physical: 3\n  human_in_the_loop_required: 4\noperations:\n- path: /v1/accounts\n  method: post\n  operationId: createAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: patch\n  operationId: updateAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account\n  method: delete\n  operationId: deleteAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/account/email\n  method: put\n  operationId: setOwnerEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys\n  method: get\n  operationId: listKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: createKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/self\n  method: delete\n  operationId: revokeSelf\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/keys/{id}/rotate\n  method: post\n  operationId: rotateKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{id}\n  method: patch\n  operationId: updateKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{id}\n  method: delete\n  operationId: revokeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing\n  method: get\n  operationId: getBilling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/topup\n  method: post\n  operationId: createTopup\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/billing/topups/{id}\n  method: get\n  operationId: getTopup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dashboard/link\n  method: post\n  operationId: dashboardLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/device/codes\n  method: post\n  operationId: createDeviceCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/device/token\n  method: post\n  operationId: claimDeviceCode\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members\n  method: get\n  operationId: listMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/auto-reload/setup\n  method: post\n  operationId: createAutoReloadSetup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/auto-reload\n  method: patch\n  operationId: updateAutoReload\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/billing/transactions\n  method: get\n  operationId: listCreditTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/upgrade\n  method: post\n  operationId: upgradeBilling\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files\n  method: get\n  operationId: listFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files\n  method: post\n  operationId: uploadFile\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{id}\n  method: get\n  operationId: getFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files/{id}\n  method: delete\n  operationId: deleteFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{id}/content\n  method: get\n  operationId: getFileContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /v1/batches\n  method: get\n  operationId: listBatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batches\n  method: post\n  operationId: createBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batches/{id}\n  method: get\n  operationId: getBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batches/{id}/cancel\n  method: post\n  operationId: cancelBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trial\n  method: get\n  operationId: getTrial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/videos\n  method: get\n  operationId: listVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/videos\n  method: post\n  operationId: createVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/videos/{id}\n  method: get\n  operationId: getVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/videos/{id}\n  method: delete\n  operationId: deleteVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/videos/{id}/content\n  method: get\n  operationId: getVideoContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fine_tuning/jobs\n  method: get\n\
  \  operationId: listFineTuningJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fine_tuning/jobs\n  method: post\n  operationId: createFineTuningJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fine_tuning/jobs/{id}\n  method: get\n  operationId: getFineTuningJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fine_tuning/jobs/{id}/events\n  method: get\n  operationId: listFineTuningEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/fine_tuning/jobs/{id}/cancel\n  method: post\n  operationId: cancelFineTuningJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{id}\n  method: get\n  operationId: getModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{id}/benchmarks\n  method: get\n  operationId: getModelBenchmarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/messages\n  method: post\n  operationId: createMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/count_tokens\n  method: post\n  operationId: countMessageTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/scaledthought-com/agentic-access/scaledthought-com-agentic-access.yml
summary_line: 53 operations · 29 acting · 4 human-in-the-loop
tags:
- Inference
- Open Models
- Token Pricing
- Data Residency
- Agent Tools
- CLI
---
