---
acting_count: 30
action_class_counts:
  acting: 30
  connected: 29
api_specs:
- filename: secure-flows-com-ai-optional-api-openapi.yml
  format: yaml
  label: secure-flows-com AI Optional API
  slug: secure-flows-com-ai-optional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-flows-com/openapi/secure-flows-com-ai-optional-api-openapi.yml
- filename: secure-flows-com-ai-safe-api-openapi.yml
  format: yaml
  label: secure-flows-com AI Safe API
  slug: secure-flows-com-ai-safe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-flows-com/openapi/secure-flows-com-ai-safe-api-openapi.yml
- filename: secure-flows-com-applications-api-openapi.yml
  format: yaml
  label: secure-flows-com Applications API
  slug: secure-flows-com-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-flows-com/openapi/secure-flows-com-applications-api-openapi.yml
- filename: secure-flows-com-audit-api-openapi.yml
  format: yaml
  label: secure-flows-com Audit API
  slug: secure-flows-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-flows-com/openapi/secure-flows-com-audit-api-openapi.yml
- filename: secure-flows-com-hosted-ui-api-openapi.yml
  format: yaml
  label: secure-flows-com Hosted UI API
  slug: secure-flows-com-hosted-ui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-flows-com/openapi/secure-flows-com-hosted-ui-api-openapi.yml
- filename: secure-flows-com-human-only-api-openapi.yml
  format: yaml
  label: secure-flows-com Human Only API
  slug: secure-flows-com-human-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-flows-com/openapi/secure-flows-com-human-only-api-openapi.yml
- filename: secure-flows-com-users-api-openapi.yml
  format: yaml
  label: secure-flows-com Users API
  slug: secure-flows-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-flows-com/openapi/secure-flows-com-users-api-openapi.yml
consequence_counts:
  physical: 1
  read: 29
  safety-critical: 8
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 8
kind: agentic-access
layout: agentic-access
method: generated
name: secure-flows-com Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/auth/logout
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/invites/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/sessions/admin/revoke/{sessionId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/sessions/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/sessions/revoke/{sessionId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/v1/workspaces/billing
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/workspaces/billing/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/workspaces/billing/resume
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/workspaces/billing/checkout
operation_count: 59
overview: 'secure-flows-com exposes 59 API operations that an AI agent could call, of which 30 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read, 21 write, 1 physical, and 8 safety-critical.


  8 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: secure-flows-com
provider_slug: secure-flows-com
slug: secure-flows-com-agentic-access
source_filename: secure-flows-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/secure-flows-com-ai-optional-api-openapi.yml, openapi/secure-flows-com-ai-safe-api-openapi.yml,\n  openapi/secure-flows-com-applications-api-openapi.yml, openapi/secure-flows-com-audit-api-openapi.yml,\n  openapi/secure-flows-com-hosted-ui-api-openapi.yml, openapi/secure-flows-com-human-only-api-openapi.yml,\n  openapi/secure-flows-com-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 59\n  by_action_class:\n    acting: 30\n    connected: 29\n  by_consequence:\n    write: 21\n    read: 29\n    safety-critical: 8\n    physical: 1\n  human_in_the_loop_required: 8\noperations:\n- path: /api/v1/sessions/renew/{sessionToken}\n  method: post\n  operationId: postApiV1SessionsRenewBySessionToken\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sessions/my\n  method: get\n  operationId: getApiV1SessionsMy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sessions/revoke/{sessionId}\n  method: post\n  operationId: postApiV1SessionsRevokeBySessionId\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/docs/search\n  method: get\n  operationId: getDocsSearch\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sessions\n  method: post\n  operationId: postApiV1Sessions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sessions\n  method: get\n  operationId: getApiV1Sessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sessions/identity\n  method: get\n  operationId: getApiV1SessionsIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sessions/get-or-create\n  method:\
  \ post\n  operationId: postApiV1SessionsGetOrCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sessions/set/{key}\n  method: post\n  operationId: postApiV1SessionsSetByKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sessions/get/{key}\n  method: get\n  operationId: getApiV1SessionsGetByKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sessions/delete/{key}\n  method: delete\n  operationId:\
  \ deleteApiV1SessionsDeleteByKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sessions/revoke\n  method: post\n  operationId: postApiV1SessionsRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/auth/callback\n  method: get\n  operationId: authSessionCallback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/logout\n  method: get\n  operationId:\
  \ getApiV1AuthLogout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/logout\n  method: post\n  operationId: postApiV1AuthLogout\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/applications\n  method: post\n  operationId: postApiV1Applications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/applications\n  method: get\n  operationId: getApiV1Applications\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/applications/{appId}\n  method: get\n  operationId: getApiV1ApplicationsByAppId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/applications/{appId}\n  method: patch\n  operationId: patchApiV1ApplicationsByAppId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/applications/{appId}\n  method: delete\n  operationId: deleteApiV1ApplicationsByAppId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/applications/{appId}/redirect-uris\n  method: post\n  operationId: postApiV1ApplicationsByAppIdRedirectUris\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/applications/validate-redirect\n  method: post\n  operationId: postApiV1ApplicationsValidateRedirect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/audit/events\n  method: get\n  operationId: getApiV1AuditEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/audit/api-access\n  method: get\n  operationId: getApiV1AuditApiAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /app/sessions/login\n  method: get\n  operationId: hostedSessionsLogin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /app/login\n  method: get\n  operationId: hostedLogin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/assistant/chat\n  method: post\n  operationId: postAssistantChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/login\n  method: post\n  operationId: postApiV1UsersLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/memberships\n  method: get\n  operationId: getApiV1UsersMemberships\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users/from-invite\n  method: post\n  operationId: postApiV1UsersFromInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/users/anonymous\n  method: post\n  operationId: postApiV1UsersAnonymous\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users\n  method: get\n  operationId: getApiV1Users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users/{id}\n  method: get\n  operationId: getApiV1UsersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users/{id}\n  method: patch\n  operationId: patchApiV1UsersById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{id}\n  method: delete\n  operationId: deleteApiV1UsersById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspaces\n  method: post\n  operationId: postApiV1Workspaces\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspaces\n  method: get\n  operationId: getApiV1Workspaces\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspaces\n  method: patch\n  operationId: patchApiV1Workspaces\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspaces/reseller-code\n  method: get\n  operationId: getApiV1WorkspacesResellerCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspaces/billing\n  method: get\n  operationId: getApiV1WorkspacesBilling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspaces/billing\n\
  \  method: patch\n  operationId: patchApiV1WorkspacesBilling\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/workspaces/billing/checkout\n  method: post\n  operationId: postApiV1WorkspacesBillingCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspaces/billing/cancel\n  method: post\n  operationId: postApiV1WorkspacesBillingCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/workspaces/billing/resume\n  method: post\n  operationId: postApiV1WorkspacesBillingResume\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/workspaces/billing/test/enter-grace-lock\n  method: post\n  operationId: postApiV1WorkspacesBillingTestEnterGraceLock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspaces/billing/test/complete-grace-wipe\n  method: post\n  operationId: postApiV1WorkspacesBillingTestCompleteGraceWipe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/invites\n  method: post\n  operationId: postApiV1Invites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/invites\n  method: get\n  operationId: getApiV1Invites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invites/{id}\n  method: get\n  operationId: getApiV1InvitesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invites/{id}\n  method: delete\n  operationId: deleteApiV1InvitesById\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/audit/events\n  method: get\n  operationId: getApiV1AuditEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/audit/api-access\n  method: get\n  operationId: getApiV1AuditApiAccess\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sessions/export\n  method: get\n  operationId: getApiV1SessionsExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sessions/admin\n  method: get\n  operationId: getApiV1SessionsAdmin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sessions/admin/{sessionId}\n  method: get\n  operationId: getApiV1SessionsAdminBySessionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sessions/admin/revoke/{sessionId}\n  method: post\n  operationId: postApiV1SessionsAdminRevokeBySessionId\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/sessions/admin/{sessionId}/ttl\n  method: post\n  operationId: postApiV1SessionsAdminBySessionIdTtl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sessions/admin/analytics/concurrent-sessions\n  method: get\n  operationId: getApiV1SessionsAdminAnalyticsConcurrentSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users\n  method: get\n  operationId:\
  \ getApiV1Users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/secure-flows-com/agentic-access/secure-flows-com-agentic-access.yml
summary_line: 59 operations · 30 acting · 8 human-in-the-loop
tags:
- Company
- Security
- Data-Encryption
- No-Code
- Authentication
---
