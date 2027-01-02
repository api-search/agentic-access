---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 37
api_specs:
- filename: swipify-fr-brands-api-openapi.yml
  format: yaml
  label: SWIPIFY Brands API
  slug: swipify-fr-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-brands-api-openapi.yml
- filename: swipify-fr-catalog-api-openapi.yml
  format: yaml
  label: SWIPIFY Catalog API
  slug: swipify-fr-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-catalog-api-openapi.yml
- filename: swipify-fr-clients-api-openapi.yml
  format: yaml
  label: SWIPIFY Clients API
  slug: swipify-fr-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-clients-api-openapi.yml
- filename: swipify-fr-compliance-api-openapi.yml
  format: yaml
  label: SWIPIFY Compliance API
  slug: swipify-fr-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-compliance-api-openapi.yml
- filename: swipify-fr-creditnotes-api-openapi.yml
  format: yaml
  label: SWIPIFY Credit Notes API
  slug: swipify-fr-creditnotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-creditnotes-api-openapi.yml
- filename: swipify-fr-inbox-api-openapi.yml
  format: yaml
  label: SWIPIFY Inbox API
  slug: swipify-fr-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-inbox-api-openapi.yml
- filename: swipify-fr-invoices-api-openapi.yml
  format: yaml
  label: SWIPIFY Invoices API
  slug: swipify-fr-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-invoices-api-openapi.yml
- filename: swipify-fr-meta-api-openapi.yml
  format: yaml
  label: SWIPIFY Meta API
  slug: swipify-fr-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-meta-api-openapi.yml
- filename: swipify-fr-projects-api-openapi.yml
  format: yaml
  label: SWIPIFY Projects API
  slug: swipify-fr-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-projects-api-openapi.yml
- filename: swipify-fr-quotes-api-openapi.yml
  format: yaml
  label: SWIPIFY Quotes API
  slug: swipify-fr-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-quotes-api-openapi.yml
- filename: swipify-fr-recurringinvoices-api-openapi.yml
  format: yaml
  label: SWIPIFY Recurring Invoices API
  slug: swipify-fr-recurringinvoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-recurringinvoices-api-openapi.yml
- filename: swipify-fr-showcase-api-openapi.yml
  format: yaml
  label: SWIPIFY Showcase API
  slug: swipify-fr-showcase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-showcase-api-openapi.yml
- filename: swipify-fr-stats-api-openapi.yml
  format: yaml
  label: SWIPIFY Stats API
  slug: swipify-fr-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-stats-api-openapi.yml
- filename: swipify-fr-tasks-api-openapi.yml
  format: yaml
  label: SWIPIFY Tasks API
  slug: swipify-fr-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-tasks-api-openapi.yml
- filename: swipify-fr-webhooks-api-openapi.yml
  format: yaml
  label: SWIPIFY Webhooks API
  slug: swipify-fr-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-webhooks-api-openapi.yml
consequence_counts:
  physical: 7
  read: 37
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SWIPIFY Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoices/draft
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoices/draft/from-document
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /invoices/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /invoices/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoices/{id}/credit-note-draft
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /quotes/{id}/invoice-draft
operation_count: 59
overview: 'SWIPIFY exposes 59 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 37 read, 15 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SWIPIFY
provider_slug: swipify-fr
slug: swipify-fr-agentic-access
source_filename: swipify-fr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/swipify-fr-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 59\n  by_action_class:\n    connected: 37\n    acting: 22\n  by_consequence:\n    read: 37\n    physical: 7\n    write: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /openapi.yaml\n  method: get\n  operationId: getOpenapiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenapiSpecJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n\
  \  method: get\n  operationId: getLlmsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: getLlmsFull\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - invoices:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices\n  method: post\n  operationId: createInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    scope:\n    - invoices:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoices/{id}\n  method: get\n  operationId: getInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - invoices:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices/{id}\n  method: patch\n  operationId: updateInvoiceDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - invoices:draft\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoices/{id}\n  method: delete\n\
  \  operationId: deleteInvoiceDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - invoices:draft\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoices/draft\n  method: post\n  operationId: createInvoiceDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - invoices:draft\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoices/draft/from-document\n  method: post\n  operationId: createInvoiceDraftFromDocument\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    scope:\n    - invoices:draft\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /catalog\n  method: get\n  operationId: listCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - catalog:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog\n  method: post\n  operationId: createCatalogItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - catalog:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients\n  method: get\n  operationId: listClients\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - clients:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients\n  method: post\n  operationId: upsertClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - clients:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - stats:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /objective\n  method: get\n  operationId: getObjective\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - stats:read\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /objective\n  method: put\n  operationId: setObjective\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - stats:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brand-profiles\n  method: get\n  operationId: listBrandProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - brands:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /showcase\n  method: get\n  operationId: getShowcase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - showcase:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /showcase/draft\n  method: put\n  operationId: updateShowcaseDraft\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - showcase:draft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoices/{id}/pdf\n  method: get\n  operationId: getInvoicePdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - invoices:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices/{id}/preview\n  method: get\n  operationId: getInvoicePreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - invoices:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes\n  method: get\n  operationId: listQuotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - quotes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /quotes/{id}\n  method: get\n  operationId: getQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - quotes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes/{id}\n  method: patch\n  operationId: updateQuoteDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - quotes:draft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quotes/{id}\n  method: delete\n  operationId: deleteQuoteDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - quotes:draft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /quotes/{id}/pdf\n  method: get\n  operationId: getQuotePdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - quotes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes/{id}/preview\n  method: get\n  operationId: getQuotePreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - quotes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes/{id}/invoice-draft\n  method: post\n  operationId: createInvoiceFromQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - invoices:draft\n    - quotes:read\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoices/{id}/credit-note-draft\n\
  \  method: post\n  operationId: createCreditNoteFromInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - creditnotes:draft\n    - invoices:read\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /preview/{token}\n  method: get\n  operationId: getPreviewByToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes/draft\n  method: post\n  operationId: createQuoteDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - quotes:draft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /quotes/draft/from-document\n  method: post\n  operationId: createQuoteDraftFromDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - quotes:draft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credit-notes\n  method: get\n  operationId: listCreditNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - creditnotes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credit-notes/{id}\n  method: get\n  operationId: getCreditNote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - creditnotes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credit-notes/{id}\n  method:\
  \ delete\n  operationId: deleteCreditNoteDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - creditnotes:draft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credit-notes/{id}/preview\n  method: get\n  operationId: getCreditNotePreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - creditnotes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credit-notes/{id}/pdf\n  method: get\n  operationId: getCreditNotePdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - creditnotes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inbox\n  method: get\n  operationId: listInbox\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - inbox:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inbox/{id}\n  method: get\n  operationId: getInboxItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inbox:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inbox/{id}/pdf\n  method: get\n  operationId: getInboxItemPdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inbox:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compliance\n  method: get\n  operationId: getCompliance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - compliance:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - webhooks:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - webhooks:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}\n  method: put\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/rotate-secret\n  method: post\n  operationId: rotateWebhookSecret\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - webhooks:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}/deliveries/{deliveryId}/replay\n  method: post\n  operationId: replayWebhookDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{id}\n  method: get\n\
  \  operationId: getClient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - clients:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{id}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recurring-invoices\n  method: get\n  operationId: listRecurringInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - invoices:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recurring-invoices/{id}\n  method: get\n\
  \  operationId: getRecurringInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - invoices:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks\n  method: get\n  operationId: listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - tasks:read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/swipify-fr/agentic-access/swipify-fr-agentic-access.yml
summary_line: 59 operations · 22 acting
tags:
- Company
---
