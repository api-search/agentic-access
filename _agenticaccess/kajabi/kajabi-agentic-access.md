---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 54
api_specs:
- filename: kajabi-authentication-api-openapi.yml
  format: yaml
  label: Kajabi Authentication API
  slug: kajabi-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-authentication-api-openapi.yml
- filename: kajabi-blog-posts-api-openapi.yml
  format: yaml
  label: Kajabi Blog posts API
  slug: kajabi-blog-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-blog-posts-api-openapi.yml
- filename: kajabi-contact-notes-api-openapi.yml
  format: yaml
  label: Kajabi Contact Notes API
  slug: kajabi-contact-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-contact-notes-api-openapi.yml
- filename: kajabi-contact-tags-api-openapi.yml
  format: yaml
  label: Kajabi Contact Tags API
  slug: kajabi-contact-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-contact-tags-api-openapi.yml
- filename: kajabi-contacts-api-openapi.yml
  format: yaml
  label: Kajabi Contacts API
  slug: kajabi-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-contacts-api-openapi.yml
- filename: kajabi-courses-api-openapi.yml
  format: yaml
  label: Kajabi Courses API
  slug: kajabi-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-courses-api-openapi.yml
- filename: kajabi-custom-fields-api-openapi.yml
  format: yaml
  label: Kajabi Custom Fields API
  slug: kajabi-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-custom-fields-api-openapi.yml
- filename: kajabi-customers-api-openapi.yml
  format: yaml
  label: Kajabi Customers API
  slug: kajabi-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-customers-api-openapi.yml
- filename: kajabi-forms-api-openapi.yml
  format: yaml
  label: Kajabi Forms API
  slug: kajabi-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-forms-api-openapi.yml
- filename: kajabi-kajabi-payments-payouts-api-openapi.yml
  format: yaml
  label: Kajabi Payments Payouts API
  slug: kajabi-kajabi-payments-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-kajabi-payments-payouts-api-openapi.yml
- filename: kajabi-landing-pages-api-openapi.yml
  format: yaml
  label: Kajabi Landing pages API
  slug: kajabi-landing-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-landing-pages-api-openapi.yml
- filename: kajabi-me-api-openapi.yml
  format: yaml
  label: Kajabi Me API
  slug: kajabi-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-me-api-openapi.yml
- filename: kajabi-offers-api-openapi.yml
  format: yaml
  label: Kajabi Offers API
  slug: kajabi-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-offers-api-openapi.yml
- filename: kajabi-orders-api-openapi.yml
  format: yaml
  label: Kajabi Orders API
  slug: kajabi-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-orders-api-openapi.yml
- filename: kajabi-podcasts-api-openapi.yml
  format: yaml
  label: Kajabi Podcasts API
  slug: kajabi-podcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-podcasts-api-openapi.yml
- filename: kajabi-products-api-openapi.yml
  format: yaml
  label: Kajabi Products API
  slug: kajabi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-products-api-openapi.yml
- filename: kajabi-purchases-api-openapi.yml
  format: yaml
  label: Kajabi Purchases API
  slug: kajabi-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-purchases-api-openapi.yml
- filename: kajabi-sites-api-openapi.yml
  format: yaml
  label: Kajabi Sites API
  slug: kajabi-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-sites-api-openapi.yml
- filename: kajabi-transactions-api-openapi.yml
  format: yaml
  label: Kajabi Transactions API
  slug: kajabi-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-transactions-api-openapi.yml
- filename: kajabi-version-api-openapi.yml
  format: yaml
  label: Kajabi Version API
  slug: kajabi-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-version-api-openapi.yml
- filename: kajabi-webhooks-api-openapi.yml
  format: yaml
  label: Kajabi Webhooks API
  slug: kajabi-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-webhooks-api-openapi.yml
- filename: kajabi-course-progress-api-openapi.yml
  format: yaml
  label: Kajabi Course Progress API
  slug: kajabi-course-progress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kajabi/openapi/kajabi-course-progress-api-openapi.yml
consequence_counts:
  physical: 3
  read: 54
  safety-critical: 3
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Kajabi Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/contacts/{contact_id}/relationships/offers
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/customers/{customer_id}/relationships/offers
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/oauth/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchases/{id}/cancel_subscription
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchases/{id}/deactivate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchases/{id}/reactivate
operation_count: 77
overview: 'Kajabi exposes 77 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 54 read, 17 write, 3 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kajabi
provider_slug: kajabi
slug: kajabi-agentic-access
source_filename: kajabi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/kajabi-authentication-api-openapi.yml, openapi/kajabi-blog-posts-api-openapi.yml,\n  openapi/kajabi-contact-notes-api-openapi.yml, openapi/kajabi-contact-tags-api-openapi.yml,\n  openapi/kajabi-contacts-api-openapi.yml, openapi/kajabi-courses-api-openapi.yml, openapi/kajabi-custom-fields-api-openapi.yml,\n  openapi/kajabi-customers-api-openapi.yml, openapi/kajabi-forms-api-openapi.yml, openapi/kajabi-kajabi-payments-payouts-api-openapi.yml,\n  openapi/kajabi-landing-pages-api-openapi.yml, openapi/kajabi-me-api-openapi.yml, openapi/kajabi-offers-api-openapi.yml,\n  openapi/kajabi-orders-api-openapi.yml, openapi/kajabi-podcasts-api-openapi.yml, openapi/kajabi-products-api-openapi.yml,\n  openapi/kajabi-purchases-api-openapi.yml, openapi/kajabi-sites-api-openapi.yml, openapi/kajabi-transactions-api-openapi.yml,\n  openapi/kajabi-version-api-openapi.yml, openapi/kajabi-webhooks-api-openapi.yml\ndescription: Recommended\
  \ x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 77\n  by_action_class:\n    acting: 23\n    connected: 54\n  by_consequence:\n    write: 17\n    safety-critical: 3\n    read: 54\n    physical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /v1/oauth/token\n  method: post\n  operationId: postV1OauthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oauth/revoke\n  method: post\n  operationId: postV1OauthRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/blog_posts\n  method: get\n  operationId: getV1BlogPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blog_posts/{id}\n  method: get\n  operationId: getV1BlogPostsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contact_notes\n  method: get\n  operationId: getV1ContactNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contact_notes\n  method: post\n  operationId: postV1ContactNotes\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contact_notes/{id}\n  method: get\n  operationId: getV1ContactNotesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contact_notes/{id}\n  method: patch\n  operationId: patchV1ContactNotesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contact_notes/{id}\n  method: delete\n  operationId: deleteV1ContactNotesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contact_tags\n  method: get\n  operationId: getV1ContactTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contact_tags/{id}\n  method: get\n  operationId: getV1ContactTagsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts\n  method: post\n  operationId: postV1Contacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts\n\
  \  method: get\n  operationId: getV1Contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{id}\n  method: get\n  operationId: getV1ContactsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{id}\n  method: patch\n  operationId: patchV1ContactsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{id}\n  method: delete\n  operationId: deleteV1ContactsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/relationships/offers\n  method: get\n  operationId: getV1ContactsByContactIdRelationshipsOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{contact_id}/relationships/offers\n  method: post\n  operationId: postV1ContactsByContactIdRelationshipsOffers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/relationships/offers\n  method: delete\n  operationId: deleteV1ContactsByContactIdRelationshipsOffers\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/contacts/{contact_id}/relationships/offers\n  method: patch\n  operationId: patchV1ContactsByContactIdRelationshipsOffers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/relationships/tags\n  method: get\n  operationId: getV1ContactsByContactIdRelationshipsTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{contact_id}/relationships/tags\n\
  \  method: post\n  operationId: postV1ContactsByContactIdRelationshipsTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/relationships/tags\n  method: delete\n  operationId: deleteV1ContactsByContactIdRelationshipsTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/relationships/tags\n  method: patch\n  operationId: patchV1ContactsByContactIdRelationshipsTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/courses\n  method: get\n  operationId: getV1Courses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/courses/{id}\n  method: get\n  operationId: getV1CoursesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/custom_fields\n  method: get\n  operationId: getV1CustomFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/custom_fields/{id}\n  method: get\n  operationId: getV1CustomFieldsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customers\n  method: get\n  operationId: getV1Customers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customers/{id}\n  method: get\n  operationId: getV1CustomersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customers/{customer_id}/relationships/offers\n  method: get\n  operationId: getV1CustomersByCustomerIdRelationshipsOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customers/{customer_id}/relationships/offers\n  method: post\n  operationId: postV1CustomersByCustomerIdRelationshipsOffers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customers/{customer_id}/relationships/offers\n  method: delete\n  operationId: deleteV1CustomersByCustomerIdRelationshipsOffers\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/customers/{customer_id}/relationships/offers\n  method: patch\n  operationId: patchV1CustomersByCustomerIdRelationshipsOffers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /v1/form_submissions\n  method: get\n  operationId: getV1FormSubmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/form_submissions/{id}\n  method: get\n  operationId: getV1FormSubmissionsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms\n  method: get\n  operationId: getV1Forms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/{id}\n  method: get\n  operationId: getV1FormsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/{id}/submit\n  method: post\n  operationId:\
  \ postV1FormsByIdSubmit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/kajabi_payments_payouts\n  method: get\n  operationId: getV1KajabiPaymentsPayouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kajabi_payments_payouts/{id}\n  method: get\n  operationId: getV1KajabiPaymentsPayoutsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/landing_pages\n  method: get\n  operationId: getV1LandingPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /v1/landing_pages/{id}\n  method: get\n  operationId: getV1LandingPagesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: getV1Me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/offers\n  method: get\n  operationId: getV1Offers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/offers/{id}\n  method: get\n  operationId: getV1OffersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/offers/{offer_id}/relationships/products\n  method: get\n  operationId: getV1OffersByOfferIdRelationshipsProducts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order_items\n  method: get\n  operationId: getV1OrderItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order_items/{id}\n  method: get\n  operationId: getV1OrderItemsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders\n  method: get\n  operationId: getV1Orders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders/{id}\n  method: get\n  operationId: getV1OrdersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/podcasts\n  method: get\n  operationId: getV1Podcasts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/podcasts/{id}\n  method: get\n  operationId: getV1PodcastsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products\n  method: get\n  operationId: getV1Products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/{id}\n  method: get\n  operationId: getV1ProductsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/purchases\n  method: get\n  operationId: getV1Purchases\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/purchases/{id}\n  method: get\n  operationId: getV1PurchasesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/purchases/{id}/reactivate\n  method: post\n  operationId: postV1PurchasesByIdReactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchases/{id}/deactivate\n  method: post\n  operationId: postV1PurchasesByIdDeactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchases/{id}/cancel_subscription\n  method: post\n  operationId: postV1PurchasesByIdCancelSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites\n  method: get\n  operationId: getV1Sites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{id}\n  method: get\n  operationId: getV1SitesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/website_pages\n  method: get\n  operationId: getV1WebsitePages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/website_pages/{id}\n  method: get\n  operationId: getV1WebsitePagesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions\n  method: get\n  operationId: getV1Transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions/{id}\n  method: get\n  operationId: getV1TransactionsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/version\n  method: get\n  operationId:\
  \ getV1Version\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hooks\n  method: get\n  operationId: getV1Hooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hooks\n  method: post\n  operationId: postV1Hooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/hooks/{id}\n  method: get\n  operationId: getV1HooksById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hooks/{id}\n  method: delete\n  operationId: deleteV1HooksById\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/hooks/tag_added_sample\n  method: get\n  operationId: getV1HooksTagAddedSample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hooks/tag_removed_sample\n  method: get\n  operationId: getV1HooksTagRemovedSample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hooks/form_submission_sample\n  method: get\n  operationId: getV1HooksFormSubmissionSample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/hooks/purchase_sample\n  method: get\n  operationId: getV1HooksPurchaseSample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hooks/payment_succeeded_sample\n  method: get\n  operationId: getV1HooksPaymentSucceededSample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hooks/order_created_sample\n  method: get\n  operationId: getV1HooksOrderCreatedSample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kajabi/agentic-access/kajabi-agentic-access.yml
summary_line: 77 operations · 23 acting · 3 human-in-the-loop
tags:
- Creator Economy
- Online Courses
- Membership
- E-Commerce
- Digital Products
- Contacts
- Webhook
- Payments
---
