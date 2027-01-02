---
acting_count: 83
action_class_counts:
  acting: 83
  connected: 49
api_specs:
- filename: ordan-io-agents-api-openapi.yml
  format: yaml
  label: ORDan Agents API
  slug: ordan-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-agents-api-openapi.yml
- filename: ordan-io-api-keys-api-openapi.yml
  format: yaml
  label: ORDan API keys API
  slug: ordan-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-api-keys-api-openapi.yml
- filename: ordan-io-approvals-api-openapi.yml
  format: yaml
  label: ORDan Approvals API
  slug: ordan-io-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-approvals-api-openapi.yml
- filename: ordan-io-auth-api-openapi.yml
  format: yaml
  label: ORDan Auth API
  slug: ordan-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-auth-api-openapi.yml
- filename: ordan-io-billing-api-openapi.yml
  format: yaml
  label: ORDan Billing API
  slug: ordan-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-billing-api-openapi.yml
- filename: ordan-io-calls-api-openapi.yml
  format: yaml
  label: ORDan Calls API
  slug: ordan-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-calls-api-openapi.yml
- filename: ordan-io-credentials-api-openapi.yml
  format: yaml
  label: ORDan Credentials API
  slug: ordan-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-credentials-api-openapi.yml
- filename: ordan-io-device-flow-api-openapi.yml
  format: yaml
  label: ORDan Device flow API
  slug: ordan-io-device-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-device-flow-api-openapi.yml
- filename: ordan-io-grants-api-openapi.yml
  format: yaml
  label: ORDan Grants API
  slug: ordan-io-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-grants-api-openapi.yml
- filename: ordan-io-lines-api-openapi.yml
  format: yaml
  label: ORDan Lines API
  slug: ordan-io-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-lines-api-openapi.yml
- filename: ordan-io-members-api-openapi.yml
  format: yaml
  label: ORDan Members API
  slug: ordan-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-members-api-openapi.yml
- filename: ordan-io-messages-api-openapi.yml
  format: yaml
  label: ORDan Messages API
  slug: ordan-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-messages-api-openapi.yml
- filename: ordan-io-messaging-registration-api-openapi.yml
  format: yaml
  label: ORDan Messaging registration API
  slug: ordan-io-messaging-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-messaging-registration-api-openapi.yml
- filename: ordan-io-organizations-api-openapi.yml
  format: yaml
  label: ORDan Organizations API
  slug: ordan-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-organizations-api-openapi.yml
- filename: ordan-io-policies-api-openapi.yml
  format: yaml
  label: ORDan Policies API
  slug: ordan-io-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-policies-api-openapi.yml
- filename: ordan-io-projects-api-openapi.yml
  format: yaml
  label: ORDan Projects API
  slug: ordan-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-projects-api-openapi.yml
- filename: ordan-io-purchases-api-openapi.yml
  format: yaml
  label: ORDan Purchases API
  slug: ordan-io-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-purchases-api-openapi.yml
- filename: ordan-io-usage-api-openapi.yml
  format: yaml
  label: ORDan Usage API
  slug: ordan-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-usage-api-openapi.yml
- filename: ordan-io-webhooks-api-openapi.yml
  format: yaml
  label: ORDan Webhooks API
  slug: ordan-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 14
  read: 49
  safety-critical: 13
  write: 56
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 13
kind: agentic-access
layout: agentic-access
method: generated
name: ORDan Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/api-keys/{id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/auth/forgot-password
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/auth/reset-password
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/auth/sessions/revoke-all
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/auth/sessions/{id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/calls/{id}/recording/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/calls/{id}/speak/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/credentials/{id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/grants/{id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/lines/{id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/orgs/{orgId}/invites/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/orgs/{orgId}/messaging/campaign
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/webhook-endpoints/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/auth/signup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/calls/{id}/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/grants/{id}/capabilities/{capability}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/lines
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/orgs/{orgId}/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/orgs/{orgId}/billing/retry
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/ports/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/ports/{id}/documents
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchases
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchases/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchases/{id}/complete
operation_count: 132
overview: 'ORDan exposes 132 API operations that an AI agent could call, of which 83 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 49 read, 56 write, 14 physical, and 13 safety-critical.


  13 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ORDan
provider_slug: ordan-io
slug: ordan-io-agentic-access
source_filename: ordan-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/ordan-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 132\n  by_action_class:\n    connected: 49\n    acting: 83\n  by_consequence:\n    read: 49\n    write: 56\n    safety-critical: 13\n    physical: 14\n  human_in_the_loop_required: 13\noperations:\n- path: /v1/agents\n  method: get\n  operationId: get__v1_agents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents\n  method: post\n  operationId: post__v1_agents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{id}\n  method: get\n  operationId: get__v1_agents_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{id}\n  method: patch\n  operationId: patch__v1_agents_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{id}/grants\n  method: get\n  operationId: get__v1_agents_id_grants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{id}/grants\n  method: post\n  operationId:\
  \ post__v1_agents_id_grants\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys/{id}/revoke\n  method: post\n  operationId: post__v1_api_keys_id_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/api-keys/{id}/rotate\n  method: post\n  operationId: post__v1_api_keys_id_rotate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/approvals\n  method: get\n  operationId: get__v1_approvals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/approvals/{id}\n  method: get\n  operationId: get__v1_approvals_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/approvals/{id}/approve\n  method: post\n  operationId: post__v1_approvals_id_approve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/approvals/{id}/deny\n  method: post\n  operationId: post__v1_approvals_id_deny\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audit\n  method: get\n  operationId: get__v1_audit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/accept-invite\n  method: post\n  operationId: post__v1_auth_accept_invite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/change-password\n  method: post\n  operationId: post__v1_auth_change_password\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/forgot-password\n  method: post\n  operationId: post__v1_auth_forgot_password\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/auth/login\n  method: post\n  operationId: post__v1_auth_login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/logout\n  method:\
  \ post\n  operationId: post__v1_auth_logout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/me\n  method: get\n  operationId: get__v1_auth_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/resend-verification\n  method: post\n  operationId: post__v1_auth_resend_verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/reset-password\n  method: post\n  operationId: post__v1_auth_reset_password\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/auth/sessions\n  method: get\n  operationId: get__v1_auth_sessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/sessions/revoke-all\n  method: post\n  operationId: post__v1_auth_sessions_revoke_all\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/auth/sessions/{id}/revoke\n \
  \ method: post\n  operationId: post__v1_auth_sessions_id_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/auth/signup\n  method: post\n  operationId: post__v1_auth_signup\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/verify-email\n  method: post\n  operationId: post__v1_auth_verify_email\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/available-numbers\n  method: get\n  operationId: get__v1_available_numbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls\n  method: get\n  operationId: get__v1_calls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls\n  method: post\n  operationId: post__v1_calls\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls/{id}\n  method: get\n  operationId: get__v1_calls_id\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls/{id}/answer\n  method: post\n  operationId: post__v1_calls_id_answer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls/{id}/dtmf\n  method: post\n  operationId: post__v1_calls_id_dtmf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls/{id}/hangup\n  method: post\n  operationId: post__v1_calls_id_hangup\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls/{id}/outcome\n  method: post\n  operationId: post__v1_calls_id_outcome\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls/{id}/recording/start\n  method: post\n  operationId: post__v1_calls_id_recording_start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls/{id}/recording/stop\n\
  \  method: post\n  operationId: post__v1_calls_id_recording_stop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/calls/{id}/speak\n  method: post\n  operationId: post__v1_calls_id_speak\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls/{id}/speak/stop\n  method: post\n  operationId: post__v1_calls_id_speak_stop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n    \
  \  exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/calls/{id}/transcript\n  method: get\n  operationId: get__v1_calls_id_transcript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls/{id}/transcript\n  method: post\n  operationId: post__v1_calls_id_transcript\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls/{id}/transfer\n  method: post\n  operationId: post__v1_calls_id_transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials/{id}/revoke\n  method: post\n  operationId: post__v1_credentials_id_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/events\n  method: get\n  operationId: get__v1_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/grants/{id}\n  method: get\n  operationId: get__v1_grants_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /v1/grants/{id}/capabilities/{capability}\n  method: delete\n  operationId: delete__v1_grants_id_capabilities_capability\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/grants/{id}/credentials\n  method: post\n  operationId: post__v1_grants_id_credentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/grants/{id}/lines\n  method: get\n  operationId: get__v1_grants_id_lines\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/grants/{id}/lines\n  method: post\n  operationId: post__v1_grants_id_lines\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/grants/{id}/lines/{lineId}\n  method: delete\n  operationId: delete__v1_grants_id_lines_lineId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/grants/{id}/revoke\n  method: post\n  operationId: post__v1_grants_id_revoke\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/grants/{id}/rotate-credential\n  method: post\n  operationId: post__v1_grants_id_rotate_credential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ledger/verify\n  method: get\n  operationId: get__v1_ledger_verify\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lines\n  method: get\n  operationId: get__v1_lines\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lines\n  method: post\n  operationId: post__v1_lines\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lines/{id}\n  method: delete\n  operationId: delete__v1_lines_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lines/{id}\n  method: get\n  operationId: get__v1_lines_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lines/{id}\n  method: patch\n  operationId: patch__v1_lines_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lines/{id}/reactivate\n  method: post\n  operationId: post__v1_lines_id_reactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lines/{id}/revoke\n  method: post\n  operationId: post__v1_lines_id_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/messages\n  method: get\n  operationId: get__v1_messages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages\n  method: post\n  operationId: post__v1_messages\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/{id}\n  method: get\n  operationId: get__v1_messages_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/numbers\n  method: get\n  operationId: get__v1_numbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/reservations\n  method: get\n  operationId: get__v1_numbers_reservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/reserve\n  method: post\n  operationId: post__v1_numbers_reserve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{id}/release\n  method: post\n  operationId: post__v1_numbers_id_release\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oauth/device/approve\n  method: post\n  operationId: post__v1_oauth_device_approve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oauth/device/authorize\n  method: post\n  operationId: post__v1_oauth_device_authorize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oauth/device/deny\n  method:\
  \ post\n  operationId: post__v1_oauth_device_deny\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oauth/device/{userCode}\n  method: get\n  operationId: get__v1_oauth_device_userCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/oauth/token\n  method: post\n  operationId: post__v1_oauth_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs\n  method: get\n  operationId: get__v1_orgs\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs\n  method: post\n  operationId: post__v1_orgs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{orgId}\n  method: get\n  operationId: get__v1_orgs_orgId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{orgId}\n  method: patch\n  operationId: patch__v1_orgs_orgId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/orgs/{orgId}/billing\n  method: get\n  operationId: get__v1_orgs_orgId_billing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{orgId}/billing\n  method: patch\n  operationId: patch__v1_orgs_orgId_billing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{orgId}/billing/checkout\n  method: post\n  operationId: post__v1_orgs_orgId_billing_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{orgId}/billing/portal\n  method: post\n  operationId: post__v1_orgs_orgId_billing_portal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{orgId}/billing/retry\n  method: post\n  operationId: post__v1_orgs_orgId_billing_retry\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{orgId}/billing/wallet\n  method: get\n  operationId: get__v1_orgs_orgId_billing_wallet\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{orgId}/invites\n  method: get\n  operationId: get__v1_orgs_orgId_invites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{orgId}/invites\n  method: post\n  operationId: post__v1_orgs_orgId_invites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{orgId}/invites/{id}\n  method: delete\n  operationId: delete__v1_orgs_orgId_invites_id\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/orgs/{orgId}/members\n  method: get\n  operationId: get__v1_orgs_orgId_members\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{orgId}/members\n  method: post\n  operationId: post__v1_orgs_orgId_members\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{orgId}/members/{userId}\n  method: delete\n  operationId: delete__v1_orgs_orgId_members_userId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{orgId}/members/{userId}\n  method: patch\n  operationId: patch__v1_orgs_orgId_members_userId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{orgId}/messaging\n  method: get\n  operationId: get__v1_orgs_orgId_messaging\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{orgId}/messaging/brand\n  method: post\n  operationId: post__v1_orgs_orgId_messaging_brand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{orgId}/messaging/campaign\n  method: post\n  operationId: post__v1_orgs_orgId_messaging_campaign\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/orgs/{orgId}/messaging/otp/request\n  method: post\n  operationId: post__v1_orgs_orgId_messaging_otp_request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/orgs/{orgId}/messaging/otp/verify\n  method: post\n  operationId: post__v1_orgs_orgId_messaging_otp_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{orgId}/messaging/quote\n  method: get\n  operationId: get__v1_orgs_orgId_messaging_quote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{orgId}/projects\n  method: get\n  operationId: get__v1_orgs_orgId_projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{orgId}/projects\n  method: post\n  operationId: post__v1_orgs_orgId_projects\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/policies\n  method: get\n  operationId: get__v1_policies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/policies\n  method: post\n  operationId: post__v1_policies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/policies/check\n  method: post\n  operationId: post__v1_policies_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/policies/pinned\n  method: get\n  operationId: get__v1_policies_pinned\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/policies/{id}\n  method: get\n  operationId: get__v1_policies_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/policies/{id}/versions\n  method: get\n  operationId: get__v1_policies_id_versions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (40 KB total) ---\n# Full source: https://artifacts.apis.io/ordan-io/agentic-access/ordan-io-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/ordan-io/agentic-access/ordan-io-agentic-access.yml
summary_line: 132 operations · 83 acting · 13 human-in-the-loop
tags:
- Company
- AI Agents
- Telephony
- Voice
- SMS
- Phone Numbers
- MCP
- Communications
---
