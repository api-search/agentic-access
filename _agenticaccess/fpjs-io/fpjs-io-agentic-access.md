---
acting_count: 41
action_class_counts:
  acting: 41
  connected: 28
api_specs:
- filename: fpjs-io-api-keys-api-openapi.yml
  format: yaml
  label: Fingerprint API Keys API
  slug: fpjs-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-api-keys-api-openapi.yml
- filename: fpjs-io-edge-api-openapi.yml
  format: yaml
  label: Fingerprint Edge API
  slug: fpjs-io-edge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-edge-api-openapi.yml
- filename: fpjs-io-encryption-keys-api-openapi.yml
  format: yaml
  label: Fingerprint Encryption Keys API
  slug: fpjs-io-encryption-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-encryption-keys-api-openapi.yml
- filename: fpjs-io-environments-api-openapi.yml
  format: yaml
  label: Fingerprint Environments API
  slug: fpjs-io-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-environments-api-openapi.yml
- filename: fpjs-io-events-api-openapi.yml
  format: yaml
  label: Fingerprint Events API
  slug: fpjs-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-events-api-openapi.yml
- filename: fpjs-io-filtering-rules-api-openapi.yml
  format: yaml
  label: Fingerprint Filtering Rules API
  slug: fpjs-io-filtering-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-filtering-rules-api-openapi.yml
- filename: fpjs-io-fingerprint-api-openapi.yml
  format: yaml
  label: Fingerprint Fingerprint API
  slug: fpjs-io-fingerprint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-fingerprint-api-openapi.yml
- filename: fpjs-io-health-api-openapi.yml
  format: yaml
  label: Fingerprint Health API
  slug: fpjs-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-health-api-openapi.yml
- filename: fpjs-io-labels-api-openapi.yml
  format: yaml
  label: Fingerprint Labels API
  slug: fpjs-io-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-labels-api-openapi.yml
- filename: fpjs-io-marketplace-vercel-api-openapi.yml
  format: yaml
  label: Fingerprint Marketplace Vercel API
  slug: fpjs-io-marketplace-vercel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-marketplace-vercel-api-openapi.yml
- filename: fpjs-io-subdomains-api-openapi.yml
  format: yaml
  label: Fingerprint Subdomains API
  slug: fpjs-io-subdomains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-subdomains-api-openapi.yml
- filename: fpjs-io-visitors-api-openapi.yml
  format: yaml
  label: Fingerprint Visitors API
  slug: fpjs-io-visitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-visitors-api-openapi.yml
- filename: fpjs-io-webhook-rules-api-openapi.yml
  format: yaml
  label: Fingerprint Webhook Rules API
  slug: fpjs-io-webhook-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-webhook-rules-api-openapi.yml
- filename: fpjs-io-webhooks-api-openapi.yml
  format: yaml
  label: Fingerprint Webhooks API
  slug: fpjs-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 28
  write: 40
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fingerprint Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /marketplace/vercel/v1/installations/{installationId}/resources
operation_count: 69
overview: 'Fingerprint exposes 69 API operations that an AI agent could call, of which 41 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read, 40 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fingerprint
provider_slug: fpjs-io
slug: fpjs-io-agentic-access
source_filename: fpjs-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/fpjs-io-management-api-openapi.yml, openapi/fpjs-io-server-api-openapi.yml,\n  openapi/fpjs-io-server-api-v3-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 69\n  by_action_class:\n    connected: 28\n    acting: 41\n  by_consequence:\n    read: 28\n    write: 40\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: HealthCheckController_getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys\n  method: get\n  operationId: ApiKeysController_findAll\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys\n  method: post\n  operationId: ApiKeysController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/{id}\n  method: get\n  operationId: ApiKeysController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys/{id}\n  method: patch\n  operationId: ApiKeysController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /api-keys/{id}\n  method: delete\n  operationId: ApiKeysController_deleteApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /environments\n  method: get\n  operationId: EnvironmentController_findAllV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /environments\n  method: post\n  operationId: EnvironmentController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /environments/{id}\n  method: post\n  operationId: EnvironmentController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /environments/{id}\n  method: delete\n  operationId: EnvironmentController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /filtering-rules\n  method: get\n  operationId: FilteringRulesV2Controller_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /filtering-rules\n  method:\
  \ post\n  operationId: FilteringRulesV2Controller_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /filtering-rules/v2-migration\n  method: get\n  operationId: FilteringRulesV2Controller_migrateV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /filtering-rules/{id}\n  method: get\n  operationId: FilteringRulesV2Controller_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /filtering-rules/{id}\n  method: delete\n  operationId: FilteringRulesV2Controller_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /filtering-rules/{id}\n  method: post\n  operationId: FilteringRulesV2Controller_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /filtering-rules/bulk\n  method: post\n  operationId: FilteringRulesV2Controller_bulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /filtering-rules/test\n  method: post\n\
  \  operationId: FilteringRulesV2Controller_test\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhookId}/rules\n  method: get\n  operationId: WebhookRulesController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhookId}/rules\n  method: post\n  operationId: WebhookRulesController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhookId}/rules/{id}\n  method: delete\n\
  \  operationId: WebhookRulesController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  operationId: WebhooksController_findAllV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: WebhooksController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: get\n  operationId: WebhooksController_findOne\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}\n  method: patch\n  operationId: WebhooksController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  operationId: WebhooksController_remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/verification\n  method: post\n  operationId: WebhooksController_verify\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /encryption-keys\n  method: get\n  operationId: EncryptionKeysController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /encryption-keys/{id}\n  method: get\n  operationId: EncryptionKeysController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /encryption-keys/{id}\n  method: patch\n  operationId: EncryptionKeysController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /encryption-keys/{id}/rotate\n  method: post\n  operationId: EncryptionKeysController_rotate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /encryption-keys/{id}/revert\n  method: post\n  operationId: EncryptionKeysController_revert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace/vercel/v1/installations/{installationId}\n  method: put\n  operationId: InstallationsController_upsert\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace/vercel/v1/installations/{installationId}\n  method: get\n  operationId: InstallationsController_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/vercel/v1/installations/{installationId}\n  method: delete\n  operationId: InstallationsController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace/vercel/v1/installations/{installationId}/resources\n  method: post\n  operationId: ResourcesController_provisionResource\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace/vercel/v1/installations/{installationId}/resources/{resourceId}\n  method: get\n  operationId: ResourcesController_getResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/vercel/v1/installations/{installationId}/resources/{resourceId}\n  method: patch\n  operationId: ResourcesController_updateResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace/vercel/v1/installations/{installationId}/resources/{resourceId}\n  method: delete\n  operationId: ResourcesController_deleteResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace/vercel/v1/products/{productSlug}/plans\n  method: get\n  operationId: BillingPlansController_listProductPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/vercel/v1/installations/{installationId}/resources/{resourceId}/plans\n  method: get\n  operationId: BillingPlansController_listResourcePlans\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/vercel/v1/installations/{installationId}/plans\n  method: get\n  operationId: BillingPlansController_listInstallationPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/vercel/v1/installations/{installationId}/resources/{resourceId}/secrets/rotate\n  method: post\n  operationId: SecretsController_rotateSecrets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace/vercel/callback\n  method: get\n  operationId: CallbackController_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/vercel/callback\n  method: post\n  operationId: CallbackController_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace/vercel/webhook\n  method: post\n  operationId: WebhookController_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subdomains\n  method: get\n  operationId: SubdomainsController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /subdomains\n  method: post\n  operationId: SubdomainsController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subdomains/{id}\n  method: get\n  operationId: SubdomainsController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subdomains/{id}\n  method: delete\n  operationId: SubdomainsController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subdomains/{id}/domain-connect\n\
  \  method: post\n  operationId: SubdomainsController_createDomainConnectUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subdomains/{id}/verify\n  method: post\n  operationId: SubdomainsController_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /edge\n  method: post\n  operationId: analyzeRequestForAutomationIntelligence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/{event_id}\n  method: get\n  operationId: getEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{event_id}\n  method: patch\n  operationId: updateEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/{event_id}/feedback\n  method: post\n  operationId: submitEventFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /events\n  method: get\n  operationId: searchEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /visitors/{visitor_id}\n  method: delete\n  operationId: deleteVisitorData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /labels\n  method: post\n  operationId: submitEventFraudLabels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /labels/upload\n  method: post\n  operationId: startFraudLabelsUpload\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /labels/bulk\n  method: post\n  operationId: submitBulkFraudLabels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /label-submissions\n  method: get\n  operationId: listLabelSubmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /label-submissions/{source_id}\n  method: get\n  operationId: getLabelSubmission\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{request_id}\n  method: get\n  operationId: getEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{request_id}\n  method: put\n  operationId: updateEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/search\n  method: get\n  operationId: searchEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /visitors/{visitor_id}\n  method: get\n  operationId: getVisits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /visitors/{visitor_id}\n  method: delete\n  operationId: deleteVisitorData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /related-visitors\n  method: get\n  operationId: getRelatedVisitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fpjs-io/agentic-access/fpjs-io-agentic-access.yml
summary_line: 69 operations · 41 acting
tags:
- Company
- Device Intelligence
- Fraud Prevention
- Browser Fingerprinting
- Bot Detection
- Identity
- Security
- Mobile SDK
---
