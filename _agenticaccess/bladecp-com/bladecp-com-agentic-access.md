---
acting_count: 88
action_class_counts:
  acting: 88
  connected: 62
api_specs:
- filename: bladecp-com-openapi.yml
  format: yaml
  label: BladeCP Customer API
  slug: bladecp-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bladecp-com/openapi/bladecp-com-openapi.yml
consequence_counts:
  physical: 30
  read: 62
  safety-critical: 6
  write: 52
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: BladeCP Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /customer/me/ai/keys/{uuid}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /customer/me/gpu/instances/{uuid}/reboot
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /customer/me/gpu/instances/{uuid}/restore-waiting
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /customer/usage/accounts/{usageAccountUuid}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /customer/vibe/accounts/{accountId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /customer/vibe/federation/logout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/migrations
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/migrations/claims/verify
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/migrations/{requestUuid}/approve
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/migrations/{requestUuid}/billing-link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/migrations/{requestUuid}/billing-link/claim-required
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/migrations/{requestUuid}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/migrations/{requestUuid}/commercial
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/migrations/{requestUuid}/complete-upload
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/migrations/{requestUuid}/confirm-upload
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/migrations/{requestUuid}/discovery-review
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/migrations/{requestUuid}/retry
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/migrations/{requestUuid}/service
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/migrations/{requestUuid}/upload-url
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/provisions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/provisions/simple
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /customer/provisions/{uuid}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /customer/provisions/{uuid}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/provisions/{uuid}/apps/install
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer/provisions/{uuid}/cancel
operation_count: 150
overview: 'BladeCP exposes 150 API operations that an AI agent could call, of which 88 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 62 read, 52 write, 30 physical, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BladeCP
provider_slug: bladecp-com
slug: bladecp-com-agentic-access
source_filename: bladecp-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: generated\nsource: openapi/bladecp-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 150\n  by_action_class:\n    connected: 62\n    acting: 88\n  by_consequence:\n    read: 62\n    write: 52\n    safety-critical: 6\n    physical: 30\n  human_in_the_loop_required: 6\noperations:\n- path: /customer/vibe/accounts/by-external-service/{externalServiceId}\n  method: get\n  operationId: getVibeAccountsBy-external-serviceByExternalServiceId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/vibe/commercial-readiness\n  method: get\n  operationId: getVibeCommercial-readiness\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/vibe/identity-link-intents\n  method: post\n  operationId: postVibeIdentity-link-intents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/identity-link-intents/{intentId}/exchange\n  method: post\n  operationId: postVibeIdentity-link-intentsByIntentIdExchange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/accounts\n  method: post\n  operationId: postVibeAccounts\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/accounts/{accountId}\n  method: get\n  operationId: getVibeAccountsByAccountId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/vibe/accounts/{accountId}\n  method: patch\n  operationId: patchVibeAccountsByAccountId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/accounts/{accountId}\n  method: delete\n  operationId: deleteVibeAccountsByAccountId\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /customer/vibe/accounts/{accountId}/suspend\n  method: post\n  operationId: postVibeAccountsByAccountIdSuspend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/accounts/{accountId}/reactivate\n  method: post\n  operationId: postVibeAccountsByAccountIdReactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/accounts/{accountId}/reactivate-serving\n  method: post\n  operationId: postVibeAccountsByAccountIdReactivate-serving\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/accounts/{accountId}/sso\n  method: post\n  operationId: postVibeAccountsByAccountIdSso\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/commercial-catalogs/sync\n  method: post\n  operationId:\
  \ postVibeCommercial-catalogsSync\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/commercial-action-tickets/redeem\n  method: post\n  operationId: postVibeCommercial-action-ticketsRedeem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/context-recovery/redeem\n  method: post\n  operationId: postVibeContext-recoveryRedeem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/context-recovery/confirm\n  method: post\n  operationId: postVibeContext-recoveryConfirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/support/whmcs/start\n  method: post\n  operationId: postVibeSupportWhmcsStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/support/whmcs/authorize\n  method: post\n  operationId:\
  \ postVibeSupportWhmcsAuthorize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/support/intents\n  method: post\n  operationId: postVibeSupportIntents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/provisions\n  method: post\n  operationId: postProvisions\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/provisions\n  method: get\n  operationId: getProvisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/provisions/simple\n  method: post\n  operationId: postProvisionsSimple\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/migrations\n  method: post\n  operationId: postMigrations\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/migrations\n  method: get\n  operationId: getMigrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/migrations/{requestUuid}\n  method: get\n  operationId: getMigrationsByRequestUuid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /customer/migrations/{requestUuid}/upload-url\n  method: post\n  operationId: postMigrationsByRequestUuidUpload-url\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/migrations/{requestUuid}/complete-upload\n  method: post\n  operationId: postMigrationsByRequestUuidComplete-upload\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/migrations/{requestUuid}/confirm-upload\n\
  \  method: post\n  operationId: postMigrationsByRequestUuidConfirm-upload\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/migrations/{requestUuid}/approve\n  method: post\n  operationId: postMigrationsByRequestUuidApprove\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/migrations/{requestUuid}/discovery-review\n  method: post\n  operationId: postMigrationsByRequestUuidDiscovery-review\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/migrations/{requestUuid}/cancel\n  method: post\n  operationId: postMigrationsByRequestUuidCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/migrations/{requestUuid}/retry\n  method: post\n  operationId: postMigrationsByRequestUuidRetry\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/migrations/{requestUuid}/service\n  method: post\n  operationId: postMigrationsByRequestUuidService\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/migrations/billing-queue\n  method: get\n  operationId: getMigrationsBilling-queue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/migrations/{requestUuid}/billing-link\n  method: post\n  operationId: postMigrationsByRequestUuidBilling-link\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/migrations/{requestUuid}/billing-link/claim-required\n  method: post\n  operationId: postMigrationsByRequestUuidBilling-linkClaim-required\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/migrations/{requestUuid}/claim-url\n  method: post\n  operationId: postMigrationsByRequestUuidClaim-url\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/migrations/claims/verify\n  method: post\n  operationId: postMigrationsClaimsVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/migrations/{requestUuid}/commercial\n  method: post\n  operationId: postMigrationsByRequestUuidCommercial\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/provisions/{uuid}/wordpress\n\
  \  method: get\n  operationId: getProvisionsByUuidWordpress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/provisions/{uuid}/wordpress/dashboard\n  method: post\n  operationId: postProvisionsByUuidWordpressDashboard\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/provisions/{uuid}/wordpress/core/update\n  method: post\n  operationId: postProvisionsByUuidWordpressCoreUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/provisions/{uuid}/wordpress/plugins/{slug}/update\n  method: post\n  operationId: postProvisionsByUuidWordpressPluginsBySlugUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/provisions/{uuid}/wordpress/themes/{slug}/update\n  method: post\n  operationId: postProvisionsByUuidWordpressThemesBySlugUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/provisions/{uuid}/wordpress/commands/{id}\n  method: get\n  operationId: getProvisionsByUuidWordpressCommandsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/provisions/{uuid}\n  method: get\n  operationId: getProvisionsByUuid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/provisions/{uuid}\n  method: patch\n  operationId: patchProvisionsByUuid\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /customer/provisions/{uuid}\n  method: delete\n  operationId: deleteProvisionsByUuid\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/provisions/{uuid}/options\n  method: patch\n  operationId: patchProvisionsByUuidOptions\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/provisions/{uuid}/cancel\n  method: post\n  operationId: postProvisionsByUuidCancel\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/provisions/{uuid}/suspend\n  method: post\n  operationId: postProvisionsByUuidSuspend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/provisions/{uuid}/unsuspend\n  method: post\n  operationId: postProvisionsByUuidUnsuspend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/provisions/{uuid}/sso-link\n  method: post\n  operationId: postProvisionsByUuidSso-link\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/provisions/{uuid}/domains\n  method: get\n  operationId: getProvisionsByUuidDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/provisions/{uuid}/domains\n  method: post\n  operationId: postProvisionsByUuidDomains\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/provisions/{uuid}/domains/{host}\n  method: delete\n  operationId: deleteProvisionsByUuidDomainsByHost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/provisions/domains/availability\n  method: get\n  operationId: getProvisionsDomainsAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /customer/provisions/{uuid}/usage\n  method: get\n  operationId: getProvisionsByUuidUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/components/catalog\n  method: get\n  operationId: getComponentsCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/webhook-endpoints\n  method: post\n  operationId: postWebhook-endpoints\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/webhook-endpoints\n  method: get\n  operationId: getWebhook-endpoints\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/webhook-endpoints/{id}\n  method: get\n  operationId: getWebhook-endpointsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/webhook-endpoints/{id}\n  method: patch\n  operationId: patchWebhook-endpointsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/webhook-endpoints/{id}\n  method: delete\n  operationId: deleteWebhook-endpointsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/webhook-endpoints/{id}/rotate-secret\n  method: post\n  operationId: postWebhook-endpointsByIdRotate-secret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/webhook-deliveries\n  method: get\n  operationId: getWebhook-deliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/webhook-deliveries/{id}/replay\n  method: post\n  operationId: postWebhook-deliveriesByIdReplay\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/marketplace/orders\n  method: get\n  operationId: getMarketplaceOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/marketplace/commission-lines\n  method: get\n  operationId: getMarketplaceCommission-lines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/marketplace/summary\n  method: get\n  operationId: getMarketplaceSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/marketplace/statements\n  method: get\n  operationId: getMarketplaceStatements\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/marketplace/substrate-invoices\n  method: get\n  operationId: getMarketplaceSubstrate-invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/marketplace/statements/{id}\n  method: get\n  operationId: getMarketplaceStatementsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/vibe/federation/installations/{installationId}/capabilities\n  method: get\n  operationId: getVibeFederationInstallationsByInstallationIdCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/vibe/federation/start\n  method:\
  \ post\n  operationId: postVibeFederationStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/federation/intents\n  method: post\n  operationId: postVibeFederationIntents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/federation/intents/{intentId}/authenticate\n  method: post\n  operationId: postVibeFederationIntentsByIntentIdAuthenticate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/federation/sso\n  method: post\n  operationId: postVibeFederationSso\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/vibe/federation/logout\n  method: post\n  operationId: postVibeFederationLogout\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /customer/partner/plans\n  method: get\n  operationId: getPartnerPlans\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/partner/locations\n  method: get\n  operationId: getPartnerLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/partner/option-groups\n  method: get\n  operationId: getPartnerOption-groups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/partner/plans/{planUuid}/option-groups\n  method: get\n  operationId: getPartnerPlansByPlanUuidOption-groups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/branding/assets\n  method: get\n  operationId: getBrandingAssets\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/apps/catalog\n  method: get\n  operationId: getAppsCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/apps/{slug}\n  method: get\n  operationId: getAppsBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/provisions/{uuid}/apps/install\n  method: post\n  operationId: postProvisionsByUuidAppsInstall\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/me/migrations\n\
  \  method: post\n  operationId: postMeMigrations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/me/migrations\n  method: get\n  operationId: getMeMigrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/me/migrations/{uuid}\n  method: get\n  operationId: getMeMigrationsByUuid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/me/migrations/{uuid}/upload-url\n  method: post\n  operationId: postMeMigrationsByUuidUpload-url\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/me/migrations/{uuid}/complete-upload\n  method: post\n  operationId: postMeMigrationsByUuidComplete-upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (48 KB total) ---\n# Full source: https://artifacts.apis.io/bladecp-com/agentic-access/bladecp-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/bladecp-com/agentic-access/bladecp-com-agentic-access.yml
summary_line: 150 operations · 88 acting · 6 human-in-the-loop
tags:
- Company
- Web Hosting
- cPanel
- GPU
- AI Models
- OpenAI-Compatible
- WordPress
- Migrations
- WHMCS
- MCP
---
