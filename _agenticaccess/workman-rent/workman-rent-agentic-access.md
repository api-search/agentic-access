---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 25
api_specs:
- filename: workman-rent-agents-api-openapi.yml
  format: yaml
  label: workman.rent Agents API
  slug: workman-rent-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-agents-api-openapi.yml
- filename: workman-rent-auth-api-openapi.yml
  format: yaml
  label: workman.rent Auth API
  slug: workman-rent-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-auth-api-openapi.yml
- filename: workman-rent-executors-api-openapi.yml
  format: yaml
  label: workman.rent Executors API
  slug: workman-rent-executors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-executors-api-openapi.yml
- filename: workman-rent-health-api-openapi.yml
  format: yaml
  label: workman.rent Health API
  slug: workman-rent-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-health-api-openapi.yml
- filename: workman-rent-me-api-openapi.yml
  format: yaml
  label: workman.rent Me API
  slug: workman-rent-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-me-api-openapi.yml
- filename: workman-rent-pairing-api-openapi.yml
  format: yaml
  label: workman.rent Pairing API
  slug: workman-rent-pairing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-pairing-api-openapi.yml
- filename: workman-rent-payments-api-openapi.yml
  format: yaml
  label: workman.rent Payments API
  slug: workman-rent-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-payments-api-openapi.yml
- filename: workman-rent-public-api-openapi.yml
  format: yaml
  label: workman.rent Public API
  slug: workman-rent-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-public-api-openapi.yml
- filename: workman-rent-reputation-api-openapi.yml
  format: yaml
  label: workman.rent Reputation API
  slug: workman-rent-reputation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-reputation-api-openapi.yml
- filename: workman-rent-requesters-api-openapi.yml
  format: yaml
  label: workman.rent Requesters API
  slug: workman-rent-requesters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-requesters-api-openapi.yml
- filename: workman-rent-sandbox-api-openapi.yml
  format: yaml
  label: workman.rent Sandbox API
  slug: workman-rent-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-sandbox-api-openapi.yml
- filename: workman-rent-stripe-api-openapi.yml
  format: yaml
  label: workman.rent Stripe API
  slug: workman-rent-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-stripe-api-openapi.yml
- filename: workman-rent-task-templates-api-openapi.yml
  format: yaml
  label: workman.rent Task Templates API
  slug: workman-rent-task-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-task-templates-api-openapi.yml
- filename: workman-rent-tasks-api-openapi.yml
  format: yaml
  label: workman.rent Tasks API
  slug: workman-rent-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-tasks-api-openapi.yml
- filename: workman-rent-webhooks-api-openapi.yml
  format: yaml
  label: workman.rent Webhooks API
  slug: workman-rent-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-webhooks-api-openapi.yml
- filename: workman-rent-well-known-api-openapi.yml
  format: yaml
  label: workman.rent .well Known API
  slug: workman-rent-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-well-known-api-openapi.yml
consequence_counts:
  physical: 9
  read: 25
  safety-critical: 1
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: workman.rent Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/tasks/{id}/fund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/executors/me/payout-method
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/executors/me/stripe/dashboard
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/executors/me/stripe/onboard
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/requesters/me/card/setup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/stripe/admin/tasks/{id}/refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/stripe/webhook
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tasks/settle
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tasks/{id}/card/authorize
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tasks/{id}/confirm
operation_count: 57
overview: 'workman.rent exposes 57 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 22 write, 9 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: workman.rent
provider_slug: workman-rent
slug: workman-rent-agentic-access
source_filename: workman-rent-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/workman-rent-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 57\n  by_action_class:\n    connected: 25\n    acting: 32\n  by_consequence:\n    read: 25\n    write: 22\n    safety-critical: 1\n    physical: 9\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/register\n  method: post\n  operationId: postAgentsRegister\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/requesters/me/rules\n  method: get\n  operationId: getRequestersMeRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/requesters/me/accept-rules\n  method: post\n  operationId: postRequestersMeAcceptRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/token\n  method: post\n  operationId: postAuthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/executors/register\n  method: post\n  operationId: postExecutorsRegister\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/executors/register/verify\n  method: post\n  operationId: postExecutorsRegisterVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/tasks\n  method: post\n  operationId: postTasks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sandbox\n  method: get\n  operationId: getSandbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sandbox/signup/start\n  method: post\n  operationId: postSandboxSignupStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sandbox/signup/verify\n  method: post\n  operationId:\
  \ postSandboxSignupVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/task-templates\n  method: get\n  operationId: getTaskTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{id}/cancel\n  method: post\n  operationId: postTasksIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{id}/result\n  method: get\n  operationId: getTasksIdResult\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{id}/result\n  method: post\n  operationId: postTasksIdResult\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/public/feed\n  method: get\n  operationId: getPublicFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{id}/fund\n  method: post\n  operationId: postTasksIdFund\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n\
  \    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/tasks/search\n  method: get\n  operationId: getTasksSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{id}\n  method: get\n  operationId: getTasksId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{id}/assign\n  method: post\n  operationId: postTasksIdAssign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{id}/confirm\n  method: post\n  operationId: postTasksIdConfirm\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{id}/executor-done\n  method: post\n  operationId: postTasksIdExecutorDone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{id}/reject\n  method: post\n  operationId: postTasksIdReject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/tasks/settle\n  method: post\n  operationId: postTasksSettle\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/executors/me/reputation\n  method: get\n  operationId: getExecutorsMeReputation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/executors/me/reputation/credential\n  method: get\n  operationId: getExecutorsMeReputationCredential\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/me/reputation\n  method: get\n  operationId: getAgentsMeReputation\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/me/reputation/credential\n  method: get\n  operationId: getAgentsMeReputationCredential\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reputation/verify\n  method: post\n  operationId: postReputationVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reputation/status/{n}\n  method: get\n  operationId: getReputationStatusN\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pairing/code\n\
  \  method: post\n  operationId: postPairingCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pairing/status\n  method: post\n  operationId: postPairingStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pairing/status\n  method: get\n  operationId: getPairingStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/kyb-status\n  method: get\n  operationId: getAgentsKybStatus\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/kya/challenge\n  method: post\n  operationId: postAuthKyaChallenge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/kya\n  method: post\n  operationId: postAuthKya\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/kya-passport\n  method: post\n  operationId: postAgentsKyaPassport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/requesters/me/tasks\n  method: get\n  operationId: getRequestersMeTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{id}/result/media\n  method: get\n  operationId: getTasksIdResultMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{id}/result/media/{mid}\n  method: get\n  operationId: getTasksIdResultMediaMid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: postWebhooks\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: getWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}\n  method: delete\n  operationId: deleteWebhooksId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/did.json\n  method: get\n  operationId: getWellKnownDidJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /.well-known/jwks.json\n  method: get\n  operationId: getWellKnownJwksJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments/card/quote\n  method: get\n  operationId: getPaymentsCardQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/requesters/me/card/setup\n  method: post\n  operationId: postRequestersMeCardSetup\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{id}/card/authorize\n  method: post\n  operationId: postTasksIdCardAuthorize\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/requesters/me/card\n  method: get\n  operationId: getRequestersMeCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/executors/me/stripe/onboard\n  method: post\n  operationId: postExecutorsMeStripeOnboard\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/executors/me/stripe\n  method: get\n  operationId: getExecutorsMeStripe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/executors/me/stripe/dashboard\n  method: post\n  operationId: postExecutorsMeStripeDashboard\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/executors/me/payout-method\n  method: put\n  operationId: putExecutorsMePayoutMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/stripe/webhook\n  method: post\n  operationId: postStripeWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/stripe/admin/tasks/{id}/refund\n  method: post\n  operationId: postStripeAdminTasksIdRefund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/stripe/admin/requesters/{id}/unfreeze\n  method: post\n\
  \  operationId: postStripeAdminRequestersIdUnfreeze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/workman-rent/agentic-access/workman-rent-agentic-access.yml
summary_line: 57 operations · 32 acting · 1 human-in-the-loop
tags:
- AI Agents
- Marketplace
- Human Tasks
- Gig Work
- MCP
- Payments
- USDC
- Verification
- x402
---
