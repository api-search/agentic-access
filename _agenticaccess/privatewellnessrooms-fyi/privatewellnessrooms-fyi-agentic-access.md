---
acting_count: 170
action_class_counts:
  acting: 170
  connected: 104
api_specs:
- filename: privatewellnessrooms-fyi-academy-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Academy API
  slug: privatewellnessrooms-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-academy-api-openapi.yml
- filename: privatewellnessrooms-fyi-admin-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Admin API
  slug: privatewellnessrooms-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-admin-api-openapi.yml
- filename: privatewellnessrooms-fyi-categories-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Categories API
  slug: privatewellnessrooms-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-categories-api-openapi.yml
- filename: privatewellnessrooms-fyi-certificates-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Certificates API
  slug: privatewellnessrooms-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-certificates-api-openapi.yml
- filename: privatewellnessrooms-fyi-listings-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Listings API
  slug: privatewellnessrooms-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-listings-api-openapi.yml
- filename: privatewellnessrooms-fyi-places-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Places API
  slug: privatewellnessrooms-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-places-api-openapi.yml
- filename: privatewellnessrooms-fyi-product-categories-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Product Categories API
  slug: privatewellnessrooms-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-product-categories-api-openapi.yml
- filename: privatewellnessrooms-fyi-products-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Products API
  slug: privatewellnessrooms-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-products-api-openapi.yml
- filename: privatewellnessrooms-fyi-sources-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Sources API
  slug: privatewellnessrooms-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-sources-api-openapi.yml
- filename: privatewellnessrooms-fyi-sponsor-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Sponsor API
  slug: privatewellnessrooms-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-sponsor-api-openapi.yml
- filename: privatewellnessrooms-fyi-stats-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Stats API
  slug: privatewellnessrooms-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-stats-api-openapi.yml
consequence_counts:
  physical: 27
  read: 104
  safety-critical: 20
  write: 123
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 20
kind: agentic-access
layout: agentic-access
method: generated
name: PrivateWellnessRooms Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/academy/certificates/{code}/extend
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/academy/certificates/{code}/reinstate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/academy/certificates/{code}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /admin/academy/memberships/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/billing/invoices/{id}/refund
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /admin/claims/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/leads/dispatch
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/leads/drips
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /admin/listings/{id}/owner
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /admin/listings/{slug}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /admin/listings/{slug}/menu-items/{rowId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/newsletter/api-keys
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /admin/outreach/sender
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/social/control
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /admin/store-content/{contentSlug}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /admin/store-content/{contentSlug}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /admin/tokens/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /admin/users/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /admin/users/{id}/sessions
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /admin/video/jobs/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /admin/academy/courses/{slug}/images
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /admin/academy/courses/{slug}/publish
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /admin/academy/courses/{slug}/questions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /admin/ad-engine
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /admin/billing/retry
operation_count: 274
overview: 'PrivateWellnessRooms exposes 274 API operations that an AI agent could call, of which 170 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 104 read, 123 write, 27 physical, and 20 safety-critical.


  20 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PrivateWellnessRooms
provider_slug: privatewellnessrooms-fyi
slug: privatewellnessrooms-fyi-agentic-access
source_filename: privatewellnessrooms-fyi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/privatewellnessrooms-fyi-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 274\n  by_action_class:\n    connected: 104\n    acting: 170\n  by_consequence:\n    read: 104\n    physical: 27\n    write: 123\n    safety-critical: 20\n  human_in_the_loop_required: 20\noperations:\n- path: /listings\n  method: get\n  operationId: getListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/{slug}\n  method: get\n  operationId: getListingsBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /places\n  method: get\n  operationId: getPlaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: get\n  operationId: getCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sources\n  method: get\n  operationId: getSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: get\n  operationId: getProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{slug}\n  method: get\n  operationId: getProductsBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product-categories\n  method: get\n  operationId: getProductCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /academy/courses\n  method: get\n  operationId: getAcademyCourses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /academy/courses/{slug}\n  method: get\n  operationId: getAcademyCoursesBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /certificates/{code}\n  method: get\n\
  \  operationId: getCertificatesByCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sponsor/checkout\n  method: post\n  operationId: postSponsorCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sponsor/intake\n  method: post\n  operationId: postSponsorIntake\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /admin/ad-engine\n  method: post\n  operationId: postAdminAdEngine\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/social\n  method: get\n  operationId: getAdminSocial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/social\n  method: post\n  operationId: postAdminSocial\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/social/control\n\
  \  method: get\n  operationId: getAdminSocialControl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/social/control\n  method: post\n  operationId: postAdminSocialControl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/social/delivery\n  method: post\n  operationId: postAdminSocialDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/backlinks/export\n \
  \ method: get\n  operationId: getAdminBacklinksExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/test-sends\n  method: post\n  operationId: postAdminTestSends\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/voice/preview\n  method: post\n  operationId: postAdminVoicePreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/agent-runs\n\
  \  method: get\n  operationId: getAdminAgentRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/agent-runs\n  method: post\n  operationId: postAdminAgentRuns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/agent-runs/{id}\n  method: patch\n  operationId: patchAdminAgentRunsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/apps/{slug}\n  method: put\n  operationId: putAdminAppsBySlug\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/apps/{slug}\n  method: delete\n  operationId: deleteAdminAppsBySlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/audit-log\n  method: get\n  operationId: getAdminAuditLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/backup/export\n  method: post\n  operationId: postAdminBackupExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/backup/status\n  method: get\n  operationId: getAdminBackupStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/categories/{slug}\n  method: put\n  operationId: putAdminCategoriesBySlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/categories/{slug}\n  method: delete\n  operationId: deleteAdminCategoriesBySlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/billing/subscriptions\n  method: get\n  operationId: getAdminBillingSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/sponsorships\n  method: get\n  operationId: getAdminSponsorships\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/billing/subscriptions/{id}\n  method: patch\n  operationId: patchAdminBillingSubscriptionsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /admin/billing/invoices\n  method: get\n  operationId: getAdminBillingInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/billing/invoices/{id}/refund\n  method: post\n  operationId: postAdminBillingInvoicesByIdRefund\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/billing/retry\n  method: post\n  operationId: postAdminBillingRetry\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{id}\n  method: post\n  operationId: postAdminClaimsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claims/{id}\n  method: delete\n  operationId: deleteAdminClaimsById\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/listings/{id}/owner\n  method: post\n  operationId: postAdminListingsByIdOwner\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/listings/{id}/owner\n  method: delete\n  operationId: deleteAdminListingsByIdOwner\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/claims\n  method: get\n  operationId: getAdminClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/guides\n  method: get\n  operationId: getAdminGuides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/guides\n  method: post\n  operationId: postAdminGuides\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/guides/{slug}\n  method: get\n  operationId: getAdminGuidesBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/guides/{slug}\n  method: put\n  operationId: putAdminGuidesBySlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/guides/{slug}\n\
  \  method: patch\n  operationId: patchAdminGuidesBySlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/guides/{slug}\n  method: delete\n  operationId: deleteAdminGuidesBySlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/tools\n  method: get\n  operationId: getAdminTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/tools\n  method: post\n  operationId: postAdminTools\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/tools/{slug}\n  method: get\n  operationId: getAdminToolsBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/tools/{slug}\n  method: patch\n  operationId: patchAdminToolsBySlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/tools/{slug}\n  method: delete\n  operationId: deleteAdminToolsBySlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/crm/export\n  method: get\n  operationId: getAdminCrmExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/store-content\n  method: get\n  operationId: getAdminStoreContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/store-content\n  method: post\n  operationId: postAdminStoreContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /admin/store-content/{contentSlug}\n  method: get\n  operationId: getAdminStoreContentByContentSlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/store-content/{contentSlug}\n  method: put\n  operationId: putAdminStoreContentByContentSlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/store-content/{contentSlug}\n  method: patch\n  operationId: patchAdminStoreContentByContentSlug\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/store-content/{contentSlug}\n  method: delete\n  operationId: deleteAdminStoreContentByContentSlug\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/crm/{id}\n  method: patch\n  operationId: patchAdminCrmById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/crm/{id}\n  method: post\n  operationId: postAdminCrmById\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/crm/{id}\n  method: delete\n  operationId: deleteAdminCrmById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edits/{id}\n  method: post\n  operationId: postAdminEditsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/enrichment/requests\n  method: get\n  operationId: getAdminEnrichmentRequests\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/enrichment/requests/{id}\n  method: patch\n  operationId: patchAdminEnrichmentRequestsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/ads/campaigns\n  method: post\n  operationId: postAdminAdsCampaigns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/ads/campaigns/{id}/status\n  method: post\n  operationId: postAdminAdsCampaignsByIdStatus\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/enrichment/run\n  method: post\n  operationId: postAdminEnrichmentRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/enrichment/runs\n  method: get\n  operationId: getAdminEnrichmentRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/enrichment/observations\n  method: get\n  operationId: getAdminEnrichmentObservations\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/enrichment/observations\n  method: post\n  operationId: postAdminEnrichmentObservations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/forms/export.csv\n  method: get\n  operationId: getAdminFormsExportCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/mail\n  method: post\n  operationId: postAdminMail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/mail/recent\n  method: get\n  operationId: getAdminMailRecent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/support/tickets\n  method: get\n  operationId: getAdminSupportTickets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/support/canned\n  method: get\n  operationId: getAdminSupportCanned\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/support/refund\n  method: post\n  operationId: postAdminSupportRefund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/support/takedown\n  method: post\n  operationId: postAdminSupportTakedown\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/support/legal\n  method: post\n  operationId: postAdminSupportLegal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/support/requests\n  method: get\n  operationId:\
  \ getAdminSupportRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/support/tickets/{id}\n  method: patch\n  operationId: patchAdminSupportTicketsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/support/tickets/{id}/escalate\n  method: post\n  operationId: postAdminSupportTicketsByIdEscalate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /admin/support/tickets/{id}/reply\n  method: post\n  operationId: postAdminSupportTicketsByIdReply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/mail/{messageId}/attachments/{attachmentId}\n  method: get\n  operationId: getAdminMailByMessageIdAttachmentsByAttachmentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/monitoring/alerts\n  method: get\n  operationId: getAdminMonitoringAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/monitoring/sites\n  method: get\n  operationId: getAdminMonitoringSites\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/domains/{domain}/status\n  method: get\n  operationId: getAdminDomainsByDomainStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/domains/{domain}/verify\n  method: post\n  operationId: postAdminDomainsByDomainVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/leads/dispatch\n  method: post\n  operationId: postAdminLeadsDispatch\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n    \
  \  exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/leads/drips\n  method: post\n  operationId: postAdminLeadsDrips\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/leads/{id}\n  method: post\n  operationId: postAdminLeadsById\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/leads/kb\n  method: post\n\
  \  operationId: postAdminLeadsKb\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/leads/reconcile\n  method: get\n  operationId: getAdminLeadsReconcile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/leads/scripts\n  method: post\n  operationId: postAdminLeadsScripts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/leads/templates\n  method: post\n  operationId: postAdminLeadsTemplates\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/link-exchanges\n  method: get\n  operationId: getAdminLinkExchanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/link-exchanges\n  method: post\n  operationId: postAdminLinkExchanges\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/link-exchanges/{id}\n  method: get\n  operationId: getAdminLinkExchangesById\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/link-exchanges/{id}\n  method: patch\n  operationId: patchAdminLinkExchangesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/link-exchanges/{id}\n  method: delete\n  operationId: deleteAdminLinkExchangesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/link-exchanges/{id}\n  method: post\n  operationId: postAdminLinkExchangesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/listings\n  method: get\n  operationId: getAdminListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/listings/{slug}\n  method: get\n  operationId: getAdminListingsBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/listings/{slug}\n  method: delete\n  operationId: deleteAdminListingsBySlug\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (84 KB total) ---\n# Full source: https://artifacts.apis.io/privatewellnessrooms-fyi/agentic-access/privatewellnessrooms-fyi-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/privatewellnessrooms-fyi/agentic-access/privatewellnessrooms-fyi-agentic-access.yml
summary_line: 274 operations · 170 acting · 20 human-in-the-loop
tags:
- Company
- Wellness
- Sauna
- Steam Room
- Cold Plunge
---
