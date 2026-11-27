---
acting_count: 87
action_class_counts:
  acting: 87
  connected: 58
api_specs:
- filename: axway-aca-api-openapi.yml
  format: yaml
  label: Axway Aca API
  slug: axway-aca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-aca-api-openapi.yml
- filename: axway-activity-api-openapi.yml
  format: yaml
  label: Axway Activity API
  slug: axway-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-activity-api-openapi.yml
- filename: axway-analytics-api-openapi.yml
  format: yaml
  label: Axway Analytics API
  slug: axway-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-analytics-api-openapi.yml
- filename: axway-app-api-openapi.yml
  format: yaml
  label: Axway App API
  slug: axway-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-app-api-openapi.yml
- filename: axway-auth-api-openapi.yml
  format: yaml
  label: Axway Auth API
  slug: axway-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-auth-api-openapi.yml
- filename: axway-client-api-openapi.yml
  format: yaml
  label: Axway Client API
  slug: axway-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-client-api-openapi.yml
- filename: axway-domain-api-openapi.yml
  format: yaml
  label: Axway Domain API
  slug: axway-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-domain-api-openapi.yml
- filename: axway-entitlement-api-openapi.yml
  format: yaml
  label: Axway Entitlement API
  slug: axway-entitlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-entitlement-api-openapi.yml
- filename: axway-env-api-openapi.yml
  format: yaml
  label: Axway Env API
  slug: axway-env-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-env-api-openapi.yml
- filename: axway-export-api-openapi.yml
  format: yaml
  label: Axway Export API
  slug: axway-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-export-api-openapi.yml
- filename: axway-idp-api-openapi.yml
  format: yaml
  label: Axway Idp API
  slug: axway-idp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-idp-api-openapi.yml
- filename: axway-org-api-openapi.yml
  format: yaml
  label: Axway Org API
  slug: axway-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-org-api-openapi.yml
- filename: axway-provider-api-openapi.yml
  format: yaml
  label: Axway Provider API
  slug: axway-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-provider-api-openapi.yml
- filename: axway-role-api-openapi.yml
  format: yaml
  label: Axway Role API
  slug: axway-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-role-api-openapi.yml
- filename: axway-session-api-openapi.yml
  format: yaml
  label: Axway Session API
  slug: axway-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-session-api-openapi.yml
- filename: axway-subscription-api-openapi.yml
  format: yaml
  label: Axway Subscription API
  slug: axway-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-subscription-api-openapi.yml
- filename: axway-team-api-openapi.yml
  format: yaml
  label: Axway Team API
  slug: axway-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-team-api-openapi.yml
- filename: axway-telemetry-api-openapi.yml
  format: yaml
  label: Axway Telemetry API
  slug: axway-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-telemetry-api-openapi.yml
- filename: axway-usage-api-openapi.yml
  format: yaml
  label: Axway Usage API
  slug: axway-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-usage-api-openapi.yml
- filename: axway-user-api-openapi.yml
  format: yaml
  label: Axway User API
  slug: axway-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axway/openapi/axway-user-api-openapi.yml
consequence_counts:
  physical: 3
  read: 58
  safety-critical: 2
  write: 82
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Axway Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/activate/forgot
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /auth/service/{service}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /analytics
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /auth/forgot
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /auth/mfa/send
operation_count: 145
overview: 'Axway exposes 145 API operations that an AI agent could call, of which 87 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 58 read, 82 write, 3 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Axway
provider_slug: axway
slug: axway-agentic-access
source_filename: axway-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/axway-aca-api-openapi.yml, openapi/axway-activity-api-openapi.yml, openapi/axway-analytics-api-openapi.yml,\n  openapi/axway-app-api-openapi.yml, openapi/axway-auth-api-openapi.yml, openapi/axway-client-api-openapi.yml,\n  openapi/axway-domain-api-openapi.yml, openapi/axway-entitlement-api-openapi.yml, openapi/axway-env-api-openapi.yml,\n  openapi/axway-export-api-openapi.yml, openapi/axway-idp-api-openapi.yml, openapi/axway-org-api-openapi.yml,\n  openapi/axway-provider-api-openapi.yml, openapi/axway-role-api-openapi.yml, openapi/axway-session-api-openapi.yml,\n  openapi/axway-subscription-api-openapi.yml, openapi/axway-team-api-openapi.yml, openapi/axway-telemetry-api-openapi.yml,\n  openapi/axway-usage-api-openapi.yml, openapi/axway-user-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to\
  \ AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 145\n  by_action_class:\n    acting: 87\n    connected: 58\n  by_consequence:\n    write: 82\n    read: 58\n    physical: 3\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /aca/{app_id}/crash/{aca_id}/metadata/{name}\n  method: put\n  operationId: aca_setMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /aca/{app_id}/crash/{aca_id}\n  method: get\n  operationId: aca_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /activity/event\n  method: get\n  operationId: activity_findEvents\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /activity\n  method: get\n  operationId: activity_find\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/query\n  method: get\n  operationId: analytics_query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/error\n  method: post\n  operationId: analytics_error\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analytics/custom_query\n  method: post\n  operationId: analytics_customCreate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analytics/custom_queries\n  method: get\n  operationId: analytics_customFind\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/custom_query/{query_id}\n  method: delete\n  operationId: analytics_customRemove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analytics/custom_query/{query_id}\n  method: put\n  operationId: analytics_customUpdate\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analytics/custom_queries/{query_id}\n  method: get\n  operationId: analytics_customFindOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /app\n  method: post\n  operationId: app_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /app\n  method: get\n  operationId: app_find\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /app/{app_id}\n  method: get\n  operationId: app_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /app/{app_id}\n  method: delete\n  operationId: app_remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /app/{app_id}\n  method: put\n  operationId: app_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/validatePassword\n  method: post\n  operationId:\
  \ auth_validatePassword\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/terms\n  method: put\n  operationId: auth_acceptTerms\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/switchLoggedInOrg\n  method: post\n  operationId: auth_sessionSwitchOrg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /auth/signup\n  method: post\n  operationId: auth_signup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/password_policy\n  method: get\n  operationId: auth_findPasswordPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/onboarding\n  method: put\n  operationId: auth_onboarding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/mfa/verify\n  method: post\n  operationId: auth_mfaVerify\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/mfa/send\n  method: post\n  operationId: auth_mfaSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/logout\n  method: get\n  operationId: auth_logout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/login\n  method: post\n  operationId: auth_login\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/impersonate\n  method: delete\n  operationId: auth_unimpersonate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/forgot\n  method: post\n  operationId: auth_forgot\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/findSession\n\
  \  method: get\n  operationId: auth_sessionFind\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/deviceauth/resend\n  method: post\n  operationId: auth_deviceauthResend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/deviceauth\n  method: post\n  operationId: auth_deviceauthValidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/checkSession\n  method: get\n  operationId: auth_sessionCheck\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/authenticator\n  method: post\n  operationId: auth_deviceauthConfirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/authenticator\n  method: get\n  operationId: auth_deviceauthCreate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/authenticator\n  method: delete\n  operationId: auth_deviceauthRemoveApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/activate/signup\n  method: post\n  operationId: auth_activationSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/activate/resend\n  method: post\n  operationId: auth_activationResend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/activate/forgot\n  method: post\n  operationId: auth_activationForgot\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /auth/activate\n  method: post\n  operationId: auth_activationConfirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/unlock/{activation_id}\n  method: put\n  operationId: auth_activationUnlock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/service/{service}\n  method: delete\n  operationId: auth_revokeOauth\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /auth/deviceauth/{user_id}\n  method: get\n  operationId: auth_deviceauthFind\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/deviceauth/{device_id}\n  method: delete\n  operationId: auth_deviceauthRemove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/activation/{activation_id}\n  method: get\n  operationId: auth_activationFind\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /client\n  method: post\n  operationId: client_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /client\n  method: get\n  operationId: client_find\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /client/{client_id}/json\n  method: get\n  operationId: client_download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /client/{client_id}\n  method: get\n  operationId: client_findOne\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /client/{client_id}\n  method: delete\n  operationId: client_remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /client/{client_id}\n  method: put\n  operationId: client_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/domain/verify\n  method: post\n  operationId: org_domainAssociate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/domain/subdomain\n  method: post\n  operationId: org_domainAssociateSubdomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/domain/enable\n  method: post\n  operationId: org_domainEnable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/domain/dissociate\n  method: post\n  operationId:\
  \ org_domainDissociate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/domain/consolidate\n  method: post\n  operationId: org_domainConsolidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/domain/confirm\n  method: post\n  operationId: org_domainConfirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /org/{org_id}/domain/{domain}\n  method: delete\n  operationId: org_domainRemove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/domain\n  method: put\n  operationId: org_domainAssociateConfirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/domain\n  method: post\n  operationId: org_domainCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/domain\n  method: get\n  operationId: org_domainFind\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entitlement\n  method: get\n  operationId: entitlement_find\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /env\n  method: post\n  operationId: env_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /env\n  method: get\n  operationId: env_find\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /env/{env_id}\n  method: get\n  operationId: env_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /env/{env_id}\n  method: delete\n  operationId: env_remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /env/{env_id}\n  method: put\n  operationId: env_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /export\n  method: post\n  operationId: export_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /export\n  method: get\n  operationId: export_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /export/download/{export_id}\n  method: get\n  operationId: export_download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /export/{export_id}\n  method: delete\n  operationId: export_remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider/{provider_id}/idp/saml\n  method: post\n  operationId: provider_idpCreateSAML\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider/{provider_id}/idp/oidc\n  method: post\n  operationId: provider_idpCreateOIDC\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider/{provider_id}/idp\n  method: get\n  operationId: provider_idpFind\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /provider/{provider_id}/idp\n  method: delete\n  operationId: provider_idpRemove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider/{provider_id}/idp\n  method: put\n  operationId: provider_idpUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/idp/saml\n  method: post\n  operationId: org_idpCreateSAML\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/idp/oidc\n  method: post\n  operationId: org_idpCreateOIDC\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/idp/{idp_id}/reload-keys\n  method: get\n  operationId: org_idpReloadKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org/{org_id}/idp/{idp_id}/descriptor\n  method: get\n  operationId: org_idpDownloadDescriptor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /org/{org_id}/idp/{idp_id}/certificate\n  method: get\n  operationId: org_idpDownloadCert\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org/{org_id}/idp/{idp_id}\n  method: post\n  operationId: org_idpAssociate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/idp/{idp_id}\n  method: get\n  operationId: org_idpFindOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org/{org_id}/idp/{idp_id}\n  method: delete\n  operationId: org_idpRemove\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/idp/{idp_id}\n  method: put\n  operationId: org_idpUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/idp\n  method: get\n  operationId: org_idpFind\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org/env\n  method: get\n  operationId: org_findEnvs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /org/{org_id}/user/{user_guid}/primary\n  method: put\n  operationId: org_userPrimary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/user/{user_guid}\n  method: get\n  operationId: org_userFindOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org/{org_id}/user/{user_guid}\n  method: delete\n  operationId: org_userRemove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/user/{user_guid}\n\
  \  method: put\n  operationId: org_userUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/user\n  method: post\n  operationId: org_userCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}/user\n  method: get\n  operationId: org_userFind\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org/{org_id}/stats\n  method: get\n  operationId: org_stats\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org/{org_id}\n  method: get\n  operationId: org_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org/{org_id}\n  method: delete\n  operationId: org_remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{org_id}\n  method: put\n  operationId: org_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /provider\n  method: post\n  operationId: provider_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider\n  method: get\n  operationId: provider_find\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /provider/{provider_id}/onboarding\n  method: get\n  operationId: provider_findOnboarding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /provider/{provider_id}/oauth/{service}/confirm\n  method: post\n  operationId: provider_oauthConfirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider/{provider_id}/oauth/{service}/callback\n  method: get\n  operationId: provider_oauthCallback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /provider/{provider_id}/oauth/{service}/authorize\n  method: get\n  operationId: provider_oauthAuthorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /provider/{provider_id}/idp/saml\n  method: post\n  operationId: provider_idpCreateSAML\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider/{provider_id}/idp/oidc\n  method: post\n  operationId: provider_idpCreateOIDC\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider/{provider_id}/idp\n  method: delete\n  operationId: provider_idpRemove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (42 KB total) ---\n# Full source: https://artifacts.apis.io/axway/agentic-access/axway-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/axway/agentic-access/axway-agentic-access.yml
summary_line: 145 operations · 87 acting · 2 human-in-the-loop
tags:
- API Management
- Enterprise
- Integration
- Security
- Managed File Transfer
- B2B Integration
- Financial Accounting
- Enterprise Integration
---
