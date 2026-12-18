---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 17
api_specs:
- filename: cyberqp-account-api-openapi.yml
  format: yaml
  label: CyberQP Account API
  slug: cyberqp-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-account-api-openapi.yml
- filename: cyberqp-auth-api-openapi.yml
  format: yaml
  label: CyberQP Auth API
  slug: cyberqp-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-auth-api-openapi.yml
- filename: cyberqp-customer-api-openapi.yml
  format: yaml
  label: CyberQP Customer API
  slug: cyberqp-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-customer-api-openapi.yml
- filename: cyberqp-events-api-openapi.yml
  format: yaml
  label: CyberQP Events API
  slug: cyberqp-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-events-api-openapi.yml
- filename: cyberqp-identityverification-api-openapi.yml
  format: yaml
  label: CyberQP Identity Verification API
  slug: cyberqp-identityverification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-identityverification-api-openapi.yml
- filename: cyberqp-jit-api-openapi.yml
  format: yaml
  label: CyberQP Jit API
  slug: cyberqp-jit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-jit-api-openapi.yml
- filename: cyberqp-jit-policies-api-openapi.yml
  format: yaml
  label: CyberQP Jit Policies API
  slug: cyberqp-jit-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-jit-policies-api-openapi.yml
- filename: cyberqp-tenant-api-openapi.yml
  format: yaml
  label: CyberQP Tenant API
  slug: cyberqp-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-tenant-api-openapi.yml
consequence_counts:
  read: 17
  safety-critical: 2
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: CyberQP Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/auth/revoke-token
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/v1/jit/customer/{customerId}/account/{accountId}/disable
operation_count: 28
overview: 'CyberQP exposes 28 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 9 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CyberQP
provider_slug: cyberqp
slug: cyberqp-agentic-access
source_filename: cyberqp-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/cyberqp-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 17\n    acting: 11\n  by_consequence:\n    read: 17\n    write: 9\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/account/{accountId}/password\n  method: get\n  operationId: AccountController_getAccountPassword_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/customers\n  method: get\n  operationId: CustomerController_getTechnicianCustomers_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/customers/{id}/accounts\n  method: get\n  operationId: CustomerController_getCustomerAccounts_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/customers/{id}/accounts/count\n  method: get\n  operationId: CustomerController_getCustomerAccountsCountPerAccountType_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/customers/installer\n  method: get\n  operationId: CustomerController_downloadAgent_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/event/types\n  method: get\n  operationId: EventController_getEventTypes_v1\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/event\n  method: get\n  operationId: EventController_getEvents_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/event\n  method: post\n  operationId: EventController_processGenericEvent_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tenants/install-token\n  method: get\n  operationId: TenantController_getInstallToken_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tenants/company-data\n  method: get\n\
  \  operationId: TenantController_getTenantCompanyData_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/login\n  method: get\n  operationId: AuthController_oauth2Login_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/status\n  method: get\n  operationId: AuthController_user_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/refresh-token\n  method: post\n  operationId: AuthController_refreshToken_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/auth/revoke-token\n  method: post\n  operationId: AuthController_revokeToken_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/auth/notification-engine-token\n  method: post\n  operationId: AuthController_generateNotificationEngineToken_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/identity-verification/self-serve-notification\n  method: post\n  operationId: IdentityVerificationController_triggerSelfServePushIdentityVerification_v1\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jit/customer/{customerId}\n  method: get\n  operationId: JitController_getCustomerJitAccounts_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jit/tenant\n  method: get\n  operationId: JitController_getTenantJitAccounts_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jit/customer/{customerId}/account/check\n  method: get\n  operationId: JitController_checkJitAccountExists_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jit/customer/{customerId}/account/{accountId}/password\n  method: get\n  operationId: JitController_getJitAccountPassword_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jit/customer/{customerId}/account/{accountId}/otp\n  method: get\n  operationId: JitController_getJitAccountOTP_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jit/customer/{customerId}/account/{accountId}/otp\n  method: post\n  operationId: JitController_saveJitAccountOtpSecret_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /api/v1/jit/customer/{customerId}/account/{accountId}/otp\n  method: delete\n  operationId: JitController_deleteJitAccountOtpSecret_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jit/customer/{customerId}/account/{accountId}/enable\n  method: patch\n  operationId: JitController_enableJitAccount_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jit/customer/{customerId}/account/{accountId}/disable\n  method: patch\n  operationId: JitController_disableJitAccount_v1\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/jit/customer/{customerId}/account/{accountId}\n  method: delete\n  operationId: JitController_deleteJitAccount_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jit/customer/{customerId}/account\n  method: post\n  operationId: JitController_createJitAccount_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jit-policies/account\n  method: get\n  operationId: JitPoliciesController_getJitPoliciesForCustomerByAccountType_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/cyberqp/agentic-access/cyberqp-agentic-access.yml
summary_line: 28 operations · 11 acting · 2 human-in-the-loop
tags:
- Company
- Cybersecurity
- Privileged Access Management
- Identity And Access Management
- Managed Service Providers
- Just-In-Time Access
- Password Management
---
