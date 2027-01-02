---
acting_count: 48
action_class_counts:
  acting: 48
  connected: 23
api_specs:
- filename: raccha-ai-access-keys-api-openapi.yml
  format: yaml
  label: Raccha AI Access Keys API
  slug: raccha-ai-access-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raccha-ai/openapi/raccha-ai-access-keys-api-openapi.yml
- filename: raccha-ai-auth-api-openapi.yml
  format: yaml
  label: Raccha AI Auth API
  slug: raccha-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raccha-ai/openapi/raccha-ai-auth-api-openapi.yml
- filename: raccha-ai-kv-api-openapi.yml
  format: yaml
  label: Raccha AI Kv API
  slug: raccha-ai-kv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raccha-ai/openapi/raccha-ai-kv-api-openapi.yml
- filename: raccha-ai-oauth-api-openapi.yml
  format: yaml
  label: Raccha AI OAuth API
  slug: raccha-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raccha-ai/openapi/raccha-ai-oauth-api-openapi.yml
- filename: raccha-ai-other-api-openapi.yml
  format: yaml
  label: Raccha AI Other API
  slug: raccha-ai-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raccha-ai/openapi/raccha-ai-other-api-openapi.yml
- filename: raccha-ai-queue-api-openapi.yml
  format: yaml
  label: Raccha AI Queue API
  slug: raccha-ai-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raccha-ai/openapi/raccha-ai-queue-api-openapi.yml
- filename: raccha-ai-register-api-openapi.yml
  format: yaml
  label: Raccha AI Register API
  slug: raccha-ai-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raccha-ai/openapi/raccha-ai-register-api-openapi.yml
- filename: raccha-ai-roles-api-openapi.yml
  format: yaml
  label: Raccha AI Roles API
  slug: raccha-ai-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raccha-ai/openapi/raccha-ai-roles-api-openapi.yml
- filename: raccha-ai-sse-hooks-api-openapi.yml
  format: yaml
  label: Raccha AI Sse Hooks API
  slug: raccha-ai-sse-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raccha-ai/openapi/raccha-ai-sse-hooks-api-openapi.yml
- filename: raccha-ai-stats-api-openapi.yml
  format: yaml
  label: Raccha AI Stats API
  slug: raccha-ai-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raccha-ai/openapi/raccha-ai-stats-api-openapi.yml
- filename: raccha-ai-telegram-api-openapi.yml
  format: yaml
  label: Raccha AI Telegram API
  slug: raccha-ai-telegram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raccha-ai/openapi/raccha-ai-telegram-api-openapi.yml
- filename: raccha-ai-tools-api-openapi.yml
  format: yaml
  label: Raccha AI Tools API
  slug: raccha-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raccha-ai/openapi/raccha-ai-tools-api-openapi.yml
- filename: raccha-ai-topic-api-openapi.yml
  format: yaml
  label: Raccha AI Topic API
  slug: raccha-ai-topic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raccha-ai/openapi/raccha-ai-topic-api-openapi.yml
- filename: raccha-ai-webhook-api-openapi.yml
  format: yaml
  label: Raccha AI Webhook API
  slug: raccha-ai-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raccha-ai/openapi/raccha-ai-webhook-api-openapi.yml
- filename: raccha-ai-webhook-targets-api-openapi.yml
  format: yaml
  label: Raccha AI Webhook Targets API
  slug: raccha-ai-webhook-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raccha-ai/openapi/raccha-ai-webhook-targets-api-openapi.yml
consequence_counts:
  physical: 1
  read: 23
  safety-critical: 1
  write: 46
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Raccha AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/access-keys/{id}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /telegram/send
operation_count: 71
overview: 'Raccha AI exposes 71 API operations that an AI agent could call, of which 48 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 46 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Raccha AI
provider_slug: raccha-ai
slug: raccha-ai-agentic-access
source_filename: raccha-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/raccha-ai-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 71\n  by_action_class:\n    acting: 48\n    connected: 23\n  by_consequence:\n    write: 46\n    read: 23\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /auth/request-link\n  method: post\n  operationId: postAuthRequestlink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/verify\n  method: post\n  operationId: postAuthVerify\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/invite\n  method: post\n  operationId: postAuthInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/org\n  method: post\n  operationId: postAuthOrg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/whoami\n  method: get\n\
  \  operationId: getAuthWhoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/profiles\n  method: get\n  operationId: getAuthProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/logout\n  method: get\n  operationId: getAuthLogout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/device/code\n  method: post\n  operationId: postAuthDeviceCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/device/approve\n  method:\
  \ post\n  operationId: postAuthDeviceApprove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/device/token\n  method: post\n  operationId: postAuthDeviceToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/device/pending\n  method: get\n  operationId: getAuthDevicePending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /register\n  method: post\n  operationId: postRegister\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kv/{slug}/list\n  method: get\n  operationId: getKvSlugList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kv/{slug}/prefix/{prefix}\n  method: delete\n  operationId: deleteKvSlugPrefixPrefix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kv/{slug}/ttl/{key}\n  method: put\n  operationId: putKvSlugTtlKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kv/{slug}/cas/{key}\n  method: post\n  operationId: postKvSlugCasKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kv/{slug}/incr/{key}\n  method: post\n  operationId: postKvSlugIncrKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kv/{slug}/{key}\n  method: get\n  operationId: getKvSlugKey\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kv/{slug}/{key}\n  method: put\n  operationId: putKvSlugKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kv/{slug}/{key}\n  method: delete\n  operationId: deleteKvSlugKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /queue/{slug}/list-names\n  method: get\n  operationId: getQueueSlugListnames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /queue/{slug}/list-items/{name}\n  method: get\n  operationId: getQueueSlugListitemsName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /queue/{slug}/fetch/{name}\n  method: post\n  operationId: postQueueSlugFetchName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /queue/{slug}/push-delayed/{name}\n  method: post\n  operationId: postQueueSlugPushdelayedName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /queue/{slug}/pop-lease/{name}\n  method: post\n  operationId: postQueueSlugPopleaseName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /queue/{slug}/ack\n  method: post\n  operationId: postQueueSlugAck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /queue/{slug}/nack\n  method: post\n  operationId: postQueueSlugNack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /queue/{slug}/push/{name}\n  method: post\n  operationId: postQueueSlugPushName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /queue/{slug}/pop/{name}\n  method: post\n  operationId: postQueueSlugPopName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /queue/{slug}/receipt/{name}/{item_id}\n  method: get\n  operationId: getQueueSlugReceiptNameItemid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topic/{slug}/publish/{name}\n  method: post\n  operationId: postTopicSlugPublishName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /topic/{slug}/read/{name}\n  method: get\n  operationId: getTopicSlugReadName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /telegram/pair-code\n  method: post\n  operationId: postTelegramPaircode\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /telegram/webhook\n  method: post\n  operationId: postTelegramWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /telegram/send\n  method: post\n  operationId: postTelegramSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /admin/roles\n  method: get\n  operationId: getAdminRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/roles\n  method: post\n  operationId: postAdminRoles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/roles/{id}\n  method: put\n  operationId: putAdminRolesId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/roles/{id}\n  method: delete\n  operationId: deleteAdminRolesId\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/access-keys\n  method: get\n  operationId: getAdminAccesskeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/access-keys\n  method: post\n  operationId: postAdminAccesskeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/access-keys/{id}\n  method: put\n  operationId: putAdminAccesskeysId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/access-keys/{id}/revoke\n  method: post\n  operationId: postAdminAccesskeysIdRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/system/overview\n  method: get\n  operationId: getAdminSystemOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/system/accounts\n  method: get\n  operationId: getAdminSystemAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/system/accounts/{id}/suspend\n  method: post\n  operationId: postAdminSystemAccountsIdSuspend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/system/accounts/{id}/resume\n  method: post\n  operationId: postAdminSystemAccountsIdResume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/system/accounts/{id}\n  method: delete\n  operationId: deleteAdminSystemAccountsId\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/domain-claim\n  method: get\n  operationId: getAdminDomainclaim\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/domain-claim\n  method: post\n  operationId: postAdminDomainclaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/domain-join/approve\n  method: post\n  operationId: postAdminDomainjoinApprove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/audit-log\n  method: get\n  operationId: getAdminAuditlog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook/{slug}/{prefix}\n  method: post\n  operationId: postWebhookSlugPrefix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-targets\n  method: get\n  operationId: getWebhooktargets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-targets\n\
  \  method: post\n  operationId: postWebhooktargets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-targets/{id}\n  method: delete\n  operationId: deleteWebhooktargetsId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sse-hooks\n  method: get\n  operationId: getSsehooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sse-hooks\n  method: post\n  operationId: postSsehooks\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sse-hooks/{id}\n  method: delete\n  operationId: deleteSsehooksId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/jwt-decode\n  method: post\n  operationId: postToolsJwtdecode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/hash\n  method: post\n  operationId:\
  \ postToolsHash\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/cert-inspect\n  method: post\n  operationId: postToolsCertinspect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/ip-cidr\n  method: post\n  operationId: postToolsIpcidr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /billing/plans\n  method: get\n  operationId: getBillingPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/checkout\n  method: get\n  operationId: getBillingCheckout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/quota-status\n  method: get\n  operationId: getBillingQuotastatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/stripe\n  method: post\n  operationId: postWebhooksStripe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /authorize\n  method: get\n  operationId: getAuthorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/approve\n  method: post\n  operationId: postOauthApprove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /token\n  method: post\n  operationId: postToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/raccha-ai/agentic-access/raccha-ai-agentic-access.yml
summary_line: 71 operations · 48 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Infrastructure
- MCP
- Agents
- chaos
---
