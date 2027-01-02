---
acting_count: 95
action_class_counts:
  acting: 95
  connected: 64
api_specs:
- filename: saturation-io-budget-api-openapi.yml
  format: yaml
  label: Saturation Budget API
  slug: saturation-io-budget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-budget-api-openapi.yml
- filename: saturation-io-comments-api-openapi.yml
  format: yaml
  label: Saturation Comments API
  slug: saturation-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-comments-api-openapi.yml
- filename: saturation-io-connections-api-openapi.yml
  format: yaml
  label: Saturation Connections API
  slug: saturation-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-connections-api-openapi.yml
- filename: saturation-io-contacts-api-openapi.yml
  format: yaml
  label: Saturation Contacts API
  slug: saturation-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-contacts-api-openapi.yml
- filename: saturation-io-documents-api-openapi.yml
  format: yaml
  label: Saturation Documents API
  slug: saturation-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-documents-api-openapi.yml
- filename: saturation-io-library-api-openapi.yml
  format: yaml
  label: Saturation Library API
  slug: saturation-io-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-library-api-openapi.yml
- filename: saturation-io-meta-api-openapi.yml
  format: yaml
  label: Saturation Meta API
  slug: saturation-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-meta-api-openapi.yml
- filename: saturation-io-payment-requests-api-openapi.yml
  format: yaml
  label: Saturation Payment Requests API
  slug: saturation-io-payment-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-payment-requests-api-openapi.yml
- filename: saturation-io-payments-api-openapi.yml
  format: yaml
  label: Saturation Payments API
  slug: saturation-io-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-payments-api-openapi.yml
- filename: saturation-io-projects-api-openapi.yml
  format: yaml
  label: Saturation Projects API
  slug: saturation-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-projects-api-openapi.yml
- filename: saturation-io-purchase-orders-api-openapi.yml
  format: yaml
  label: Saturation Purchase Orders API
  slug: saturation-io-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-purchase-orders-api-openapi.yml
- filename: saturation-io-search-api-openapi.yml
  format: yaml
  label: Saturation Search API
  slug: saturation-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-search-api-openapi.yml
- filename: saturation-io-spaces-api-openapi.yml
  format: yaml
  label: Saturation Spaces API
  slug: saturation-io-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-spaces-api-openapi.yml
- filename: saturation-io-transactions-api-openapi.yml
  format: yaml
  label: Saturation Transactions API
  slug: saturation-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-transactions-api-openapi.yml
- filename: saturation-io-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Saturation Webhook Subscriptions API
  slug: saturation-io-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-webhook-subscriptions-api-openapi.yml
consequence_counts:
  physical: 14
  read: 64
  safety-critical: 2
  write: 79
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Saturation Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /library/incentive-packs/{packId}/enablement
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /library/rate-packs/{packId}/enablement
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /feedback
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /purchase-orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /purchase-orders/{purchaseOrderId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /purchase-orders/{purchaseOrderId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /purchase-orders/{purchaseOrderId}/cancel-submission
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /purchase-orders/{purchaseOrderId}/items
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /purchase-orders/{purchaseOrderId}/items/{itemId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /purchase-orders/{purchaseOrderId}/items/{itemId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /purchase-orders/{purchaseOrderId}/mark-paid
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /purchase-orders/{purchaseOrderId}/submit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /purchase-orders/{purchaseOrderId}/transactions/{transactionId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /purchase-orders/{purchaseOrderId}/transactions/{transactionId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /purchase-orders/{purchaseOrderId}/void
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/{webhookId}/test-delivery
operation_count: 159
overview: 'Saturation exposes 159 API operations that an AI agent could call, of which 95 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 64 read, 79 write, 14 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Saturation
provider_slug: saturation-io
slug: saturation-io-agentic-access
source_filename: saturation-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/saturation-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 159\n  by_action_class:\n    connected: 64\n    acting: 95\n  by_consequence:\n    read: 64\n    write: 79\n    safety-critical: 2\n    physical: 14\n  human_in_the_loop_required: 2\noperations:\n- path: /projects/{projectId}/budget\n  method: get\n  operationId: budget_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/budget/totals\n  method: get\n  operationId: budget_getTotals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/budget/lines\n  method: get\n  operationId: budget_listLines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/budget/lines\n  method: post\n  operationId: budget_createLine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/budget/lines/bulk\n  method: post\n  operationId: budget_createLinesBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /projects/{projectId}/budget/lines/phase-data/bulk\n  method: post\n  operationId: budget_updateLinePhaseDataBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/budget/lines/{lineId}\n  method: get\n  operationId: budget_getLine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/budget/lines/{lineId}\n  method: patch\n  operationId: budget_updateLine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /projects/{projectId}/budget/lines/{lineId}\n  method: delete\n  operationId: budget_deleteLine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/budget/lines/{lineId}/phase-data/{phaseId}\n  method: put\n  operationId: budget_updateLinePhaseData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/budget/phases\n  method: get\n  operationId: budget_listPhases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/budget/phases\n  method: post\n  operationId: budget_createPhase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/budget/phases/{phaseId}\n  method: get\n  operationId: budget_getPhase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/budget/phases/{phaseId}\n  method: patch\n  operationId: budget_updatePhase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/budget/phases/{phaseId}\n  method: delete\n  operationId: budget_deletePhase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/bank-accounts\n  method: get\n  operationId: connections_listBankAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/bank-accounts/{bankAccountId}/access\n  method: put\n  operationId: connections_updateBankAccountAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents\n  method: post\n  operationId: documents_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents\n  method: get\n  operationId: documents_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{documentId}\n  method: get\n  operationId: documents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{documentId}\n  method: patch\n  operationId: documents_update\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/{documentId}\n  method: delete\n  operationId: documents_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/{documentId}/content\n  method: get\n  operationId: documents_getContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{documentId}/links/{kind}\n  method: put\n  operationId: documents_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/{documentId}/links/{kind}\n  method: delete\n  operationId: documents_unlink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/{documentId}/extraction\n  method: get\n  operationId: documents_getExtraction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/rate-packs\n  method: get\n  operationId: library_listRatePacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /library/rate-packs\n  method: post\n  operationId: library_createRatePack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/rate-packs/{packId}\n  method: get\n  operationId: library_getRatePack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/rate-packs/{packId}\n  method: patch\n  operationId: library_updateRatePack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /library/rate-packs/{packId}\n  method: delete\n  operationId: library_deleteRatePack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/rate-packs/{packId}/enablement\n  method: post\n  operationId: library_enableRatePack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/rate-packs/{packId}/enablement\n  method: delete\n  operationId: library_disableRatePack\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /library/rate-packs/{packId}/items\n  method: get\n  operationId: library_listRatePackItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/rate-packs/{packId}/items\n  method: post\n  operationId: library_createRatePackItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/rate-packs/{packId}/items/{itemId}\n  method: patch\n  operationId: library_updateRatePackItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/rate-packs/{packId}/items/{itemId}\n  method: delete\n  operationId: library_deleteRatePackItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/incentive-packs\n  method: get\n  operationId: library_listIncentivePacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/incentive-packs/{packId}\n  method: get\n  operationId: library_getIncentivePack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/incentive-packs/{packId}/programs\n  method: get\n  operationId: library_listIncentivePrograms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/incentive-packs/{packId}/enablement\n  method: post\n  operationId: library_enableIncentivePack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/incentive-packs/{packId}/enablement\n  method: delete\n  operationId: library_disableIncentivePack\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n     \
  \ exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /library/fringes\n  method: get\n  operationId: library_listFringes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/fringes\n  method: post\n  operationId: library_createFringe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/fringes/{fringeId}\n  method: get\n  operationId: library_getFringe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/fringes/{fringeId}\n\
  \  method: patch\n  operationId: library_updateFringe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/fringes/{fringeId}\n  method: delete\n  operationId: library_deleteFringe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/globals\n  method: get\n  operationId: library_listGlobals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/globals\n  method: post\n  operationId: library_createGlobal\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/globals/{globalId}\n  method: get\n  operationId: library_getGlobal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/globals/{globalId}\n  method: patch\n  operationId: library_updateGlobal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/globals/{globalId}\n  method: delete\n  operationId: library_deleteGlobal\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/currencies\n  method: get\n  operationId: library_listCurrencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/currencies\n  method: post\n  operationId: library_createCurrency\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/currencies/{currencyId}\n  method: get\n  operationId: library_getCurrency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/currencies/{currencyId}\n  method: patch\n  operationId: library_updateCurrency\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/currencies/{currencyId}\n  method: delete\n  operationId: library_deleteCurrency\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/fringe-groups\n  method: get\n  operationId: library_listFringeGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/fringe-groups\n  method: post\n  operationId: library_createFringeGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/fringe-groups/{fringeGroupId}\n  method: get\n  operationId: library_getFringeGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/fringe-groups/{fringeGroupId}\n  method: patch\n  operationId: library_updateFringeGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /library/fringe-groups/{fringeGroupId}\n  method: delete\n  operationId: library_deleteFringeGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/tags\n  method: get\n  operationId: library_listTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/tags\n  method: post\n  operationId: library_createTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /library/tags/{tagId}\n  method: get\n  operationId: library_getTag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/tags/{tagId}\n  method: patch\n  operationId: library_updateTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/tags/{tagId}\n  method: delete\n  operationId: library_deleteTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/units\n  method: get\n  operationId: library_listUnits\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/units\n  method: post\n  operationId: library_createUnit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/units/{unitId}\n  method: get\n  operationId: library_getUnit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/units/{unitId}\n  method: patch\n  operationId: library_updateUnit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/units/{unitId}\n  method: delete\n  operationId: library_deleteUnit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/library/incentives\n  method: get\n  operationId: library_listProjectIncentives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/library/incentives\n  method: post\n  operationId: library_addProjectIncentive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/library/incentives/{incentiveId}\n  method: get\n  operationId: library_getProjectIncentive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/library/incentives/{incentiveId}\n  method: patch\n  operationId: library_updateProjectIncentive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/library/incentives/{incentiveId}\n  method: delete\n  operationId: library_deleteProjectIncentive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/library/fringes\n  method: get\n  operationId: library_listProjectFringes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/library/fringes\n  method: post\n  operationId: library_addProjectFringe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/library/fringes/{fringeId}\n  method: get\n  operationId: library_getProjectFringe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/library/fringes/{fringeId}\n  method: patch\n  operationId: library_updateProjectFringe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/library/fringes/{fringeId}\n  method: delete\n  operationId: library_deleteProjectFringe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/library/globals\n  method: get\n  operationId: library_listProjectGlobals\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/library/globals\n  method: post\n  operationId: library_addProjectGlobal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/library/globals/{globalId}\n  method: get\n  operationId: library_getProjectGlobal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/library/globals/{globalId}\n  method: patch\n  operationId: library_updateProjectGlobal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/library/globals/{globalId}\n  method: delete\n  operationId: library_deleteProjectGlobal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/library/currencies\n  method: get\n  operationId: library_listProjectCurrencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/library/currencies\n  method: post\n  operationId: library_addProjectCurrency\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/library/currencies/{currencyId}\n  method: get\n  operationId: library_getProjectCurrency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/library/currencies/{currencyId}\n  method: patch\n  operationId: library_updateProjectCurrency\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/library/currencies/{currencyId}\n  method: delete\n  operationId: library_deleteProjectCurrency\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/library/fringe-groups\n  method: get\n  operationId: library_listProjectFringeGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/library/fringe-groups\n  method: post\n  operationId: library_addProjectFringeGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/library/fringe-groups/{fringeGroupId}\n  method: get\n  operationId: library_getProjectFringeGroup\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/library/fringe-groups/{fringeGroupId}\n  method: patch\n  operationId: library_updateProjectFringeGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/library/fringe-groups/{fringeGroupId}\n  method: delete\n  operationId: library_deleteProjectFringeGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/library/tags\n\
  \  method: get\n  operationId: library_listProjectTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: get\n  operationId: projects_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: post\n  operationId: projects_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}\n  method: get\n  operationId: projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}\n\
  \  method: patch\n  operationId: projects_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /spaces\n  method: get\n  operationId: spaces_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spaces\n  method: post\n  operationId: spaces_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (48 KB total) ---\n# Full source: https://artifacts.apis.io/saturation-io/agentic-access/saturation-io-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/saturation-io/agentic-access/saturation-io-agentic-access.yml
summary_line: 159 operations · 95 acting · 2 human-in-the-loop
tags:
- Film
- Production
- Finance
- Software-as-a-Service
- Media
---
