---
acting_count: 197
action_class_counts:
  acting: 197
  connected: 125
api_specs:
- filename: kaeso-app-agents-api-openapi.yml
  format: yaml
  label: Kaeso Agents API
  slug: kaeso-app-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-agents-api-openapi.yml
- filename: kaeso-app-auth-api-openapi.yml
  format: yaml
  label: Kaeso Auth API
  slug: kaeso-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-auth-api-openapi.yml
- filename: kaeso-app-instance-api-openapi.yml
  format: yaml
  label: Kaeso Instance API
  slug: kaeso-app-instance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-instance-api-openapi.yml
- filename: kaeso-app-logs-api-openapi.yml
  format: yaml
  label: Kaeso Logs API
  slug: kaeso-app-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-logs-api-openapi.yml
- filename: kaeso-app-me-api-openapi.yml
  format: yaml
  label: Kaeso Me API
  slug: kaeso-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-me-api-openapi.yml
- filename: kaeso-app-models-api-openapi.yml
  format: yaml
  label: Kaeso Models API
  slug: kaeso-app-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-models-api-openapi.yml
- filename: kaeso-app-orgs-api-openapi.yml
  format: yaml
  label: Kaeso Orgs API
  slug: kaeso-app-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-orgs-api-openapi.yml
- filename: kaeso-app-projects-api-openapi.yml
  format: yaml
  label: Kaeso Projects API
  slug: kaeso-app-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-projects-api-openapi.yml
- filename: kaeso-app-response-cache-api-openapi.yml
  format: yaml
  label: Kaeso Response Cache API
  slug: kaeso-app-response-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-response-cache-api-openapi.yml
- filename: kaeso-app-stored-responses-api-openapi.yml
  format: yaml
  label: Kaeso Stored Responses API
  slug: kaeso-app-stored-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-stored-responses-api-openapi.yml
consequence_counts:
  physical: 11
  read: 125
  safety-critical: 29
  write: 157
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 29
kind: agentic-access
layout: agentic-access
method: generated
name: Kaeso Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/auth/invites/accept
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/auth/password-reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/auth/password-reset/lookup
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/auth/password-reset/verify
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/auth/sessions/revoke-all
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/instance/orgs/{org}/schedule-deletion
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/instance/users/{user}/deactivate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/instance/users/{user}/reactivate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/instance/users/{user}/reset-2fa
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/instance/users/{user}/sessions/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /platform/v1/me/agents/{agent}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/me/keys/{key}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/me/keys/{key}/enable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /platform/v1/me/mcp-connections/{server}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/me/password
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/me/sessions/revoke-all
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /platform/v1/orgs/{org}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /platform/v1/orgs/{org}/guardrails/{guardrail}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/orgs/{org}/guardrails/{guardrail}/secret
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /platform/v1/orgs/{org}/invites/{invite}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /platform/v1/orgs/{org}/mcp-servers/{server}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/orgs/{org}/platform-keys/{key}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/orgs/{org}/platform-keys/{key}/enable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/orgs/{org}/projects/{project}/keys/{key}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /platform/v1/orgs/{org}/projects/{project}/keys/{key}/enable
operation_count: 322
overview: 'Kaeso exposes 322 API operations that an AI agent could call, of which 197 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 125 read, 157 write, 11 physical, and 29 safety-critical.


  29 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kaeso
provider_slug: kaeso-app
slug: kaeso-app-agentic-access
source_filename: kaeso-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/kaeso-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 322\n  by_action_class:\n    acting: 197\n    connected: 125\n  by_consequence:\n    write: 157\n    safety-critical: 29\n    physical: 11\n    read: 125\n  human_in_the_loop_required: 29\noperations:\n- path: /platform/v1/auth/demo\n  method: post\n  operationId: postAuthDemo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/auth/invites/accept\n  method: post\n  operationId:\
  \ postAuthInvitesAccept\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /platform/v1/auth/invites/lookup\n  method: post\n  operationId: postAuthInvitesLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/auth/logout\n  method: post\n  operationId: postAuthLogout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/auth/magic-link\n  method: post\n  operationId: postAuthMagicLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/auth/magic-link/lookup\n  method: post\n  operationId: postAuthMagicLinkLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/auth/magic-link/verify\n  method: post\n  operationId: postAuthMagicLinkVerify\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/auth/methods\n  method: get\n  operationId: getAuthMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/auth/methods\n  method: post\n  operationId: postAuthMethods\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/auth/oidc/callback\n  method: get\n  operationId: getAuthOidcCallback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/auth/oidc/start\n  method: post\n  operationId: postAuthOidcStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/auth/password\n  method: post\n  operationId: postAuthPassword\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/auth/password-reset\n  method: post\n  operationId: postAuthPasswordReset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /platform/v1/auth/password-reset/lookup\n  method: post\n  operationId: postAuthPasswordResetLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /platform/v1/auth/password-reset/verify\n  method: post\n  operationId: postAuthPasswordResetVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /platform/v1/auth/session\n  method: get\n  operationId: getAuthSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/auth/sessions\n  method: get\n  operationId: getAuthSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/auth/sessions/revoke-all\n  method: post\n  operationId: postAuthSessionsRevokeAll\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /platform/v1/auth/sessions/{session}\n  method: delete\n  operationId: deleteAuthSessionsSession\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/auth/setup\n  method: post\n  operationId: postAuthSetup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/auth/signup\n  method: post\n  operationId: postAuthSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /platform/v1/auth/signup/verify\n  method: post\n  operationId: postAuthSignupVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/auth/totp\n  method: post\n  operationId: postAuthTotp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/instance/audit-log\n  method: get\n  operationId: getInstanceAuditLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /platform/v1/instance/audit-log/{event}\n  method: get\n  operationId: getInstanceAuditLogEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/instance/orgs\n  method: get\n  operationId: getInstanceOrgs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/instance/orgs\n  method: post\n  operationId: postInstanceOrgs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/instance/orgs/{org}\n  method: get\n  operationId: getInstanceOrgsOrg\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/instance/orgs/{org}\n  method: delete\n  operationId: deleteInstanceOrgsOrg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/instance/orgs/{org}\n  method: patch\n  operationId: patchInstanceOrgsOrg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/instance/orgs/{org}/members\n  method: get\n  operationId: getInstanceOrgsOrgMembers\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/instance/orgs/{org}/owner\n  method: post\n  operationId: postInstanceOrgsOrgOwner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/instance/orgs/{org}/projects\n  method: get\n  operationId: getInstanceOrgsOrgProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/instance/orgs/{org}/restore\n  method: post\n  operationId: postInstanceOrgsOrgRestore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/instance/orgs/{org}/schedule-deletion\n  method: post\n  operationId: postInstanceOrgsOrgScheduleDeletion\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /platform/v1/instance/orgs/{org}/usage\n  method: get\n  operationId: getInstanceOrgsOrgUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/instance/settings\n  method: get\n  operationId: getInstanceSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /platform/v1/instance/settings\n  method: patch\n  operationId: patchInstanceSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/instance/settings/admin-sso\n  method: put\n  operationId: putInstanceSettingsAdminSso\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/instance/settings/agents\n  method: get\n  operationId: getInstanceSettingsAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /platform/v1/instance/settings/agents\n  method: put\n  operationId: putInstanceSettingsAgents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/instance/settings/test-email\n  method: post\n  operationId: postInstanceSettingsTestEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/instance/system\n  method: get\n  operationId: getInstanceSystem\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/instance/updates\n  method: get\n  operationId: getInstanceUpdates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/instance/updates/apply\n  method: post\n  operationId: postInstanceUpdatesApply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/instance/updates/check\n  method: post\n  operationId: postInstanceUpdatesCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/instance/updates/jobs\n  method: get\n  operationId: getInstanceUpdatesJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/instance/updates/jobs/{update}\n  method: get\n  operationId: getInstanceUpdatesJobsUpdate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/instance/updates/settings\n  method: patch\n  operationId: patchInstanceUpdatesSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/instance/users\n\
  \  method: get\n  operationId: getInstanceUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/instance/users/invites\n  method: post\n  operationId: postInstanceUsersInvites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/instance/users/{user}\n  method: get\n  operationId: getInstanceUsersUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/instance/users/{user}\n  method: delete\n  operationId: deleteInstanceUsersUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/instance/users/{user}/deactivate\n  method: post\n  operationId: postInstanceUsersUserDeactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /platform/v1/instance/users/{user}/instance-admin\n  method: put\n  operationId: putInstanceUsersUserInstanceAdmin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /platform/v1/instance/users/{user}/orgs\n  method: get\n  operationId: getInstanceUsersUserOrgs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/instance/users/{user}/reactivate\n  method: post\n  operationId: postInstanceUsersUserReactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /platform/v1/instance/users/{user}/reset-2fa\n  method: post\n  operationId: postInstanceUsersUserReset2fa\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n\
  \      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /platform/v1/instance/users/{user}/sessions/revoke\n  method: post\n  operationId: postInstanceUsersUserSessionsRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /platform/v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/me\n  method: delete\n  operationId: deleteMe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me\n  method: patch\n  operationId: patchMe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me/agent-requests/approve\n  method: post\n  operationId: postMeAgentRequestsApprove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me/agent-requests/approve-portal\n  method: post\n  operationId: postMeAgentRequestsApprovePortal\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me/agent-requests/deny\n  method: post\n  operationId: postMeAgentRequestsDeny\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me/agent-requests/view\n  method: post\n  operationId: postMeAgentRequestsView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /platform/v1/me/agents\n  method: get\n  operationId: getMeAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/me/agents/catalogue\n  method: get\n  operationId: getMeAgentsCatalogue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/me/agents/grantable\n  method: get\n  operationId: getMeAgentsGrantable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/me/agents/{agent}\n  method: get\n  operationId: getMeAgentsAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/me/agents/{agent}\n  method: delete\n\
  \  operationId: deleteMeAgentsAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /platform/v1/me/agents/{agent}\n  method: patch\n  operationId: patchMeAgentsAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me/agents/{agent}/activity\n  method: get\n  operationId: getMeAgentsAgentActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/me/agents/{agent}/rights\n\
  \  method: put\n  operationId: putMeAgentsAgentRights\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me/avatar\n  method: put\n  operationId: putMeAvatar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me/avatar\n  method: delete\n  operationId: deleteMeAvatar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /platform/v1/me/avatars/{hash}\n  method: get\n  operationId: getMeAvatarsHash\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/me/email\n  method: post\n  operationId: postMeEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me/email/cancel\n  method: post\n  operationId: postMeEmailCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /platform/v1/me/email/confirm\n  method: post\n  operationId: postMeEmailConfirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me/keys\n  method: get\n  operationId: getMeKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/me/keys/{key}\n  method: get\n  operationId: getMeKeysKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/me/keys/{key}/archive\n  method: post\n  operationId: postMeKeysKeyArchive\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me/keys/{key}/disable\n  method: post\n  operationId: postMeKeysKeyDisable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /platform/v1/me/keys/{key}/enable\n  method: post\n  operationId: postMeKeysKeyEnable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /platform/v1/me/mcp-connections\n  method: get\n  operationId: getMeMcpConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/me/mcp-connections/{server}\n  method: post\n  operationId: postMeMcpConnectionsServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me/mcp-connections/{server}\n  method: delete\n  operationId: deleteMeMcpConnectionsServer\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /platform/v1/me/memberships\n  method: get\n  operationId: getMeMemberships\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/me/memberships/{org}\n  method: delete\n  operationId: deleteMeMembershipsOrg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me/memberships/{org}/notifications\n  method: put\n  operationId: putMeMembershipsOrgNotifications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me/notifications\n  method: get\n  operationId: getMeNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/me/notifications\n  method: put\n  operationId: putMeNotifications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me/notifications/test\n  method: post\n  operationId: postMeNotificationsTest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me/orgs\n  method: post\n  operationId: postMeOrgs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me/password\n  method: post\n  operationId: postMePassword\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /platform/v1/me/recovery-codes\n  method: post\n  operationId: postMeRecoveryCodes\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/v1/me/sessions\n  method: get\n  operationId: getMeSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/v1/me/sessions/revoke-all\n  method: post\n  operationId: postMeSessionsRevokeAll\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n\n\n# --- truncated at 32 KB (104 KB total) ---\n# Full source: https://artifacts.apis.io/kaeso-app/agentic-access/kaeso-app-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/kaeso-app/agentic-access/kaeso-app-agentic-access.yml
summary_line: 322 operations · 197 acting · 29 human-in-the-loop
tags:
- Artificial Intelligence
- Open Source
- Rust
- Self-Hosted
- Gateways
- LLM
---
