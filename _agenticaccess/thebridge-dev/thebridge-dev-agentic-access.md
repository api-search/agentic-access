---
acting_count: 427
action_class_counts:
  acting: 427
  connected: 317
api_specs:
- filename: thebridge-dev-account-api-openapi.yml
  format: yaml
  label: The Bridge Account API
  slug: thebridge-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-account-api-openapi.yml
- filename: thebridge-dev-admin-api-openapi.yml
  format: yaml
  label: The Bridge Admin API
  slug: thebridge-dev-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-admin-api-openapi.yml
- filename: thebridge-dev-auth-api-openapi.yml
  format: yaml
  label: The Bridge Auth API
  slug: thebridge-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-auth-api-openapi.yml
- filename: thebridge-dev-auth-federation-api-openapi.yml
  format: yaml
  label: The Bridge Auth Federation API
  slug: thebridge-dev-auth-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-auth-federation-api-openapi.yml
- filename: thebridge-dev-cli-workspace-api-openapi.yml
  format: yaml
  label: The Bridge Cli Workspace API
  slug: thebridge-dev-cli-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-cli-workspace-api-openapi.yml
- filename: thebridge-dev-cloud-views-api-openapi.yml
  format: yaml
  label: The Bridge Cloud Views API
  slug: thebridge-dev-cloud-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-cloud-views-api-openapi.yml
- filename: thebridge-dev-evalevents-api-openapi.yml
  format: yaml
  label: The Bridge Eval Events API
  slug: thebridge-dev-evalevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-evalevents-api-openapi.yml
- filename: thebridge-dev-event-log-api-openapi.yml
  format: yaml
  label: The Bridge Event Log API
  slug: thebridge-dev-event-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-event-log-api-openapi.yml
- filename: thebridge-dev-internal-api-openapi.yml
  format: yaml
  label: The Bridge Internal API
  slug: thebridge-dev-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-internal-api-openapi.yml
- filename: thebridge-dev-mcp-api-openapi.yml
  format: yaml
  label: The Bridge MCP API
  slug: thebridge-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-mcp-api-openapi.yml
- filename: thebridge-dev-realtime-api-openapi.yml
  format: yaml
  label: The Bridge Realtime API
  slug: thebridge-dev-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-realtime-api-openapi.yml
- filename: thebridge-dev-session-api-openapi.yml
  format: yaml
  label: The Bridge Session API
  slug: thebridge-dev-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-session-api-openapi.yml
- filename: thebridge-dev-tracking-api-openapi.yml
  format: yaml
  label: The Bridge Tracking API
  slug: thebridge-dev-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-tracking-api-openapi.yml
consequence_counts:
  physical: 34
  read: 317
  safety-critical: 38
  write: 355
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 38
kind: agentic-access
layout: agentic-access
method: generated
name: The Bridge Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /account/api-token/app/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /account/api-token/introspect
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /account/api-token/me/app/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /account/api-token/workspace/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /account/auth/resetUserMfaSetup
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /account/internal/appSecret/{appId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /account/internal/oauth2/credentialsConfig
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /account/internal/oauth2/isTokenRevoked
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /account/internal/oauth2/resetUserMfaSetup
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /account/internal/oauth2/revokeToken
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /account/internal/oauth2/updatePassword
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /account/test/playwright/clear-tenant-plan
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /account/test/playwright/reset-user-mfa
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /admin/brand/css
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/auth/resetUserMfaSetup
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/auth/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/cli/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/resetUserMfaSetup
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/account/api-token/app/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/account/api-token/introspect
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/account/api-token/me/app/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/account/api-token/workspace/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/account/auth/resetUserMfaSetup
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/account/internal/appSecret/{appId}
operation_count: 744
overview: 'The Bridge exposes 744 API operations that an AI agent could call, of which 427 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 317 read, 355 write, 34 physical, and 38 safety-critical.


  38 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Bridge
provider_slug: thebridge-dev
slug: thebridge-dev-agentic-access
source_filename: thebridge-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/thebridge-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 744\n  by_action_class:\n    connected: 317\n    acting: 427\n  by_consequence:\n    read: 317\n    physical: 34\n    write: 355\n    safety-critical: 38\n  human_in_the_loop_required: 38\noperations:\n- path: /\n  method: get\n  operationId: RootController_index[0]\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1\n  method: get\n  operationId: RootController_index[1]_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /tick\n  method: get\n  operationId: RootController_tick[0]\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tick\n  method: get\n  operationId: RootController_tick[1]_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sentry-test\n  method: get\n  operationId: RootController_triggerSentryError[0]\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sentry-test\n  method: get\n  operationId: RootController_triggerSentryError[1]_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sentry-test/non-http-error\n  method: get\n  operationId: RootController_triggerNonHttpError[0]\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sentry-test/non-http-error\n  method: get\n  operationId: RootController_triggerNonHttpError[1]_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sentry-test/http-error\n  method: get\n  operationId: RootController_triggerHttpError[0]\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sentry-test/http-error\n  method: get\n  operationId: RootController_triggerHttpError[1]_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: RootController_index[0]\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: get\n  operationId: RootController_index[1]_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/tick\n  method: get\n  operationId: RootController_tick[0]\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/tick\n  method: get\n  operationId: RootController_tick[1]_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/test/playwright/reddit-capi-fire\n  method: post\n  operationId: TestController_fireRedditCapiDebug[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/reddit-capi-fire\n  method: post\n  operationId: TestController_fireRedditCapiDebug[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/addTenant/{appId}\n  method: get\n  operationId: TestController_addTenant[0]\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/test/addTenant/{appId}\n  method: get\n\
  \  operationId: TestController_addTenant[1]_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/test/playwright/account\n  method: post\n  operationId: TestController_createPlaywrightAccount[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/account\n  method: delete\n  operationId: TestController_removePlaywrightAccount[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/account\n\
  \  method: post\n  operationId: TestController_createPlaywrightAccount[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/account\n  method: delete\n  operationId: TestController_removePlaywrightAccount[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/purge\n  method: post\n  operationId: TestController_purgeTestAccounts[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/purge\n  method: post\n  operationId: TestController_purgeTestAccounts[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/signup-verification-link\n  method: get\n  operationId: TestController_getSignupVerificationLink[0]\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/test/playwright/signup-verification-link\n  method: get\n  operationId: TestController_getSignupVerificationLink[1]_v1\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/test/playwright/password-reset-link\n  method: get\n  operationId: TestController_getPasswordResetLink[0]\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/test/playwright/password-reset-link\n  method: get\n  operationId: TestController_getPasswordResetLink[1]_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/test/playwright/health\n  method: get\n  operationId: TestController_playwrightHealth[0]\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/test/playwright/health\n  method: get\n  operationId: TestController_playwrightHealth[1]_v1\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/test/playwright/generate-jwt\n  method: post\n  operationId: TestController_generateJwt[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/generate-jwt\n  method: post\n  operationId: TestController_generateJwt[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/setup-admin-app-with-owner\n  method: post\n\
  \  operationId: TestController_setupAdminAppWithOwner[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/setup-admin-app-with-owner\n  method: post\n  operationId: TestController_setupAdminAppWithOwner[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/setup-test-app\n  method: post\n  operationId: TestController_setupTestApp[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/setup-test-app\n  method: post\n  operationId: TestController_setupTestApp[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/test-app\n  method: delete\n  operationId: TestController_deleteTestApp[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/test-app\n  method: delete\n  operationId: TestController_deleteTestApp[1]_v1\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/setup-sdk-app\n  method: post\n  operationId: TestController_setupSdkApp[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/setup-sdk-app\n  method: post\n  operationId: TestController_setupSdkApp[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/sdk-demos-workspace\n  method: get\n  operationId: TestController_getSdkDemosWorkspace[0]\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/test/playwright/sdk-demos-workspace\n  method: get\n  operationId: TestController_getSdkDemosWorkspace[1]_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/test/playwright/create-tenant-user\n  method: post\n  operationId: TestController_createTenantUser[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/account/test/playwright/create-tenant-user\n  method: post\n  operationId: TestController_createTenantUser[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/add-tenant-to-user\n  method: post\n  operationId: TestController_addTenantToUser[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/add-tenant-to-user\n  method: post\n  operationId: TestController_addTenantToUser[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/add-user-to-tenant\n  method: post\n  operationId: TestController_addUserToTenant[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/add-user-to-tenant\n  method: post\n  operationId: TestController_addUserToTenant[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /account/test/playwright/update-tenant-user-role\n  method: post\n  operationId: TestController_updateTenantUserRole[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/update-tenant-user-role\n  method: post\n  operationId: TestController_updateTenantUserRole[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/configure-app\n  method: post\n  operationId: TestController_configureApp[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/configure-app\n  method: post\n  operationId: TestController_configureApp[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/mfa-last-code\n  method: get\n  operationId: TestController_getLastMfaCode[0]\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/test/playwright/mfa-last-code\n\
  \  method: get\n  operationId: TestController_getLastMfaCode[1]_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/test/playwright/enable-tenant-mfa\n  method: post\n  operationId: TestController_enableTenantMfa[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/enable-tenant-mfa\n  method: post\n  operationId: TestController_enableTenantMfa[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /account/test/playwright/reset-user-mfa\n  method: post\n  operationId: TestController_resetUserMfa[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/account/test/playwright/reset-user-mfa\n  method: post\n  operationId: TestController_resetUserMfa[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /account/test/playwright/create-plan\n  method: post\n  operationId: TestController_createPlan[0]\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/create-plan\n  method: post\n  operationId: TestController_createPlan[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/ensure-plan\n  method: post\n  operationId: TestController_ensurePlan[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/ensure-plan\n  method: post\n  operationId: TestController_ensurePlan[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/expire-trial\n  method: post\n  operationId: TestController_expireTrial[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/expire-trial\n\
  \  method: post\n  operationId: TestController_expireTrial[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/delete-plan\n  method: post\n  operationId: TestController_deletePlan[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/delete-plan\n  method: post\n  operationId: TestController_deletePlan[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/sweep-plans\n  method: post\n  operationId: TestController_sweepPlans[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/sweep-plans\n  method: post\n  operationId: TestController_sweepPlans[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/set-tenant-plan\n  method:\
  \ post\n  operationId: TestController_setTenantPlan[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/test/playwright/set-tenant-plan\n  method: post\n  operationId: TestController_setTenantPlan[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/test/playwright/clear-tenant-plan\n  method: post\n  operationId: TestController_clearTenantPlan[0]\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/account/test/playwright/clear-tenant-plan\n  method: post\n  operationId: TestController_clearTenantPlan[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /account/subscription/status\n  method: get\n  operationId: SubscriptionController_getStatus[0]\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/subscription/status\n \
  \ method: get\n  operationId: SubscriptionController_getStatus[1]_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/subscription/plans\n  method: get\n  operationId: SubscriptionController_getPlans[0]\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/subscription/plans\n  method: get\n  operationId: SubscriptionController_getPlans[1]_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/subscription/checkout\n  method: post\n  operationId: SubscriptionController_startCheckout[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/subscription/checkout\n  method: post\n  operationId: SubscriptionController_startCheckout[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/subscription/select\n  method: post\n  operationId: SubscriptionController_selectFreePlan[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/account/subscription/select\n  method: post\n  operationId: SubscriptionController_selectFreePlan[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/subscription/change\n  method: post\n  operationId: SubscriptionController_changePlan[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/subscription/change\n  method: post\n  operationId: SubscriptionController_changePlan[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/subscription/portal\n  method: get\n  operationId: SubscriptionController_getBillingPortal[0]\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/subscription/portal\n  method: get\n  operationId: SubscriptionController_getBillingPortal[1]_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/app\n  method: get\n  operationId: AppController_getApp[0]\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/app\n  method: put\n  operationId: AppController_updateApp[0]\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/app\n  method: delete\n  operationId: AppController_deleteApp[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/app\n  method: get\n  operationId: AppController_getApp[1]_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/app\n  method: put\n  operationId: AppController_updateApp[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/app\n  method: delete\n  operationId: AppController_deleteApp[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/app/credentialsState\n  method: get\n  operationId: AppController_getAppCredentialsState[0]\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/app/credentialsState\n  method: get\n  operationId: AppController_getAppCredentialsState[1]_v1\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/app/credentials\n  method: put\n  operationId: AppController_updateAppCredentials[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/app/credentials\n  method: put\n  operationId: AppController_updateAppCredentials[1]_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/payments/plan\n  method: get\n  operationId: PaymentsController_listPlans[0]\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/payments/plan\n  method: post\n  operationId: PaymentsController_createPlan[0]\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/payments/plan\n  method: get\n  operationId: PaymentsController_listPlans[1]_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (235 KB total) ---\n# Full source: https://artifacts.apis.io/thebridge-dev/agentic-access/thebridge-dev-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/thebridge-dev/agentic-access/thebridge-dev-agentic-access.yml
summary_line: 744 operations · 427 acting · 38 human-in-the-loop
tags:
- Company
- Authentication
- Payments
- Subscription
- Feature Flags
- Developer Platform
---
