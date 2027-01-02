---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 16
api_specs:
- filename: 1pass-dev-developer-api-openapi.yml
  format: yaml
  label: 1pass Developer API
  slug: 1pass-dev-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-developer-api-openapi.yml
- filename: 1pass-dev-devices-api-openapi.yml
  format: yaml
  label: 1pass Devices API
  slug: 1pass-dev-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-devices-api-openapi.yml
- filename: 1pass-dev-oauth-2-0-api-openapi.yml
  format: yaml
  label: 1pass OAuth 2.0 API
  slug: 1pass-dev-oauth-2-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-oauth-2-0-api-openapi.yml
- filename: 1pass-dev-oauth-2-0-qr-login-api-openapi.yml
  format: yaml
  label: 1pass OAuth 2.0 / QR Login API
  slug: 1pass-dev-oauth-2-0-qr-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-oauth-2-0-qr-login-api-openapi.yml
- filename: 1pass-dev-oidc-api-openapi.yml
  format: yaml
  label: 1pass OIDC API
  slug: 1pass-dev-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-oidc-api-openapi.yml
- filename: 1pass-dev-passkey-api-openapi.yml
  format: yaml
  label: 1pass Passkey API
  slug: 1pass-dev-passkey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-passkey-api-openapi.yml
- filename: 1pass-dev-personal-api-api-openapi.yml
  format: yaml
  label: 1pass Personal API
  slug: 1pass-dev-personal-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-personal-api-api-openapi.yml
- filename: 1pass-dev-push-api-openapi.yml
  format: yaml
  label: 1pass Push API
  slug: 1pass-dev-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-push-api-openapi.yml
- filename: 1pass-dev-qr-login-internal-mobile-app-api-openapi.yml
  format: yaml
  label: 1pass QR Login (Internal — Mobile App) API
  slug: 1pass-dev-qr-login-internal-mobile-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-qr-login-internal-mobile-app-api-openapi.yml
- filename: 1pass-dev-session-api-openapi.yml
  format: yaml
  label: 1pass Session API
  slug: 1pass-dev-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-session-api-openapi.yml
- filename: 1pass-dev-sso-api-openapi.yml
  format: yaml
  label: 1pass SSO API
  slug: 1pass-dev-sso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-sso-api-openapi.yml
- filename: 1pass-dev-verification-api-openapi.yml
  format: yaml
  label: 1pass Verification API
  slug: 1pass-dev-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-verification-api-openapi.yml
consequence_counts:
  read: 16
  safety-critical: 1
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: 1pass Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/revoke
operation_count: 39
overview: '1pass exposes 39 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 22 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 1pass
provider_slug: 1pass-dev
slug: 1pass-dev-agentic-access
source_filename: 1pass-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/1pass-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    acting: 23\n    connected: 16\n  by_consequence:\n    write: 22\n    read: 16\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /signup\n  method: post\n  operationId: post-signup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /session\n  method: post\n  operationId: post-session\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /session\n  method: delete\n  operationId: delete-session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  operationId: get-me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize\n  method: get\n  operationId: get-oauth-authorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /oauth/qr/start\n  method: post\n  operationId: post-oauth-qr-start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/qr/{id}/status\n  method: get\n  operationId: get-oauth-qr-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/qr/{id}/complete\n  method: get\n  operationId: get-oauth-qr-complete\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/oauth/qr/{id}\n  method: get\n  operationId: get-api-v1-oauth-qr-show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/oauth/qr/{id}/scan\n  method: post\n  operationId: post-api-v1-oauth-qr-scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/oauth/qr/{id}/approve\n  method: post\n  operationId: post-api-v1-oauth-qr-approve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/oauth/qr/{id}/deny\n  method: post\n  operationId: post-api-v1-oauth-qr-deny\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/token\n  method: post\n  operationId: post-oauth-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/revoke\n  method: post\n  operationId: post-oauth-revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /oauth/introspect\n  method: post\n  operationId: post-oauth-introspect\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/userinfo\n  method: get\n  operationId: get-oauth-userinfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/jwks.json\n  method: get\n  operationId: get-well-known-jwks-json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/passkeys/authentication_options\n  method: post\n  operationId: post-api-v1-passkeys-authenticationoptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/passkeys/authenticate\n  method: post\n  operationId: post-api-v1-passkeys-authenticate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/api_keys\n  method: get\n  operationId: get-api-v1-me-apikeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/api_keys\n  method: post\n  operationId: post-api-v1-me-apikeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/login_logs\n  method: get\n  operationId: get-api-v1-me-loginlogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/passkeys\n  method: get\n  operationId: get-api-v1-me-passkeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/applications\n  method: get\n  operationId: get-api-v1-applications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/applications\n  method: post\n  operationId: post-api-v1-applications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/applications/{id}/rotate_secret\n  method: post\n  operationId: post-api-v1-applications-by-id-rotatesecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/apple/session\n  method: post\n  operationId: post-auth-apple-session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/google/session\n  method: post\n  operationId: post-auth-google-session\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/devices\n  method: post\n  operationId: post-api-v1-devices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/logout\n  method: get\n  operationId: get-oauth-logout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/logout\n  method: post\n  operationId: post-oauth-logout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /oauth/device_authorization\n  method: post\n  operationId: post-oauth-device-authorization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/push/start\n  method: post\n  operationId: post-oauth-push-start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/push/{id}/status\n  method: get\n  operationId: get-oauth-push-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /oauth/push/{id}/complete\n  method: get\n  operationId: get-oauth-push-complete\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rp/v1/verifications\n  method: post\n  operationId: create-verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rp/v1/verifications/{auth_req_id}\n  method: get\n  operationId: get-verification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rp/v1/verifications/{auth_req_id}/consume\n  method: post\n  operationId: consume-verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rp/v1/verifications/{auth_req_id}/cancel\n  method: post\n  operationId: cancel-verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/1pass-dev/agentic-access/1pass-dev-agentic-access.yml
summary_line: 39 operations · 23 acting · 1 human-in-the-loop
tags:
- Company
- Identity
- Authentication
- OAuth
- OpenID Connect
- Passkeys
- Social Login
- SSO
- MCP
- South Korea
---
