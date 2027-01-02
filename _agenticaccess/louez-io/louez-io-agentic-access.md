---
acting_count: 86
action_class_counts:
  acting: 86
  connected: 47
api_specs:
- filename: louez-io-account-api-openapi.yml
  format: yaml
  label: Louez Account API
  slug: louez-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-account-api-openapi.yml
- filename: louez-io-billing-api-openapi.yml
  format: yaml
  label: Louez Billing API
  slug: louez-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-billing-api-openapi.yml
- filename: louez-io-categories-api-openapi.yml
  format: yaml
  label: Louez Categories API
  slug: louez-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-categories-api-openapi.yml
- filename: louez-io-handoffs-api-openapi.yml
  format: yaml
  label: Louez Handoffs API
  slug: louez-io-handoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-handoffs-api-openapi.yml
- filename: louez-io-inbox-api-openapi.yml
  format: yaml
  label: Louez Inbox API
  slug: louez-io-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-inbox-api-openapi.yml
- filename: louez-io-jobs-api-openapi.yml
  format: yaml
  label: Louez Jobs API
  slug: louez-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-jobs-api-openapi.yml
- filename: louez-io-online-store-api-openapi.yml
  format: yaml
  label: Louez Online store API
  slug: louez-io-online-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-online-store-api-openapi.yml
- filename: louez-io-partners-api-openapi.yml
  format: yaml
  label: Louez Partners API
  slug: louez-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-partners-api-openapi.yml
- filename: louez-io-payments-api-openapi.yml
  format: yaml
  label: Louez Payments API
  slug: louez-io-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-payments-api-openapi.yml
- filename: louez-io-products-api-openapi.yml
  format: yaml
  label: Louez Products API
  slug: louez-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-products-api-openapi.yml
- filename: louez-io-reservations-api-openapi.yml
  format: yaml
  label: Louez Reservations API
  slug: louez-io-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-reservations-api-openapi.yml
- filename: louez-io-search-api-openapi.yml
  format: yaml
  label: Louez Search API
  slug: louez-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-search-api-openapi.yml
- filename: louez-io-seasonal-pricing-api-openapi.yml
  format: yaml
  label: Louez Seasonal pricing API
  slug: louez-io-seasonal-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-seasonal-pricing-api-openapi.yml
- filename: louez-io-settings-api-openapi.yml
  format: yaml
  label: Louez Settings API
  slug: louez-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-settings-api-openapi.yml
- filename: louez-io-statistics-api-openapi.yml
  format: yaml
  label: Louez Statistics API
  slug: louez-io-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-statistics-api-openapi.yml
- filename: louez-io-stores-api-openapi.yml
  format: yaml
  label: Louez Stores API
  slug: louez-io-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-stores-api-openapi.yml
- filename: louez-io-stripe-api-openapi.yml
  format: yaml
  label: Louez Stripe API
  slug: louez-io-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-stripe-api-openapi.yml
- filename: louez-io-team-api-openapi.yml
  format: yaml
  label: Louez Team API
  slug: louez-io-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-team-api-openapi.yml
- filename: louez-io-units-api-openapi.yml
  format: yaml
  label: Louez Units API
  slug: louez-io-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-units-api-openapi.yml
- filename: louez-io-variants-api-openapi.yml
  format: yaml
  label: Louez Variants API
  slug: louez-io-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-variants-api-openapi.yml
consequence_counts:
  physical: 9
  read: 47
  safety-critical: 1
  write: 76
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Louez Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /reservations/{id}/signing-links/{linkId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/stripe/dashboard
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/stripe/onboarding
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/stripe/sync
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /payments/{paymentId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{paymentId}/refund-records
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{paymentId}/refunds
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /reservations/{reservationId}/deposit-returns
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /reservations/{reservationId}/payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /variants/{id}/withdraw
operation_count: 133
overview: 'Louez exposes 133 API operations that an AI agent could call, of which 86 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 47 read, 76 write, 9 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Louez
provider_slug: louez-io
slug: louez-io-agentic-access
source_filename: louez-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/louez-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 133\n  by_action_class:\n    connected: 47\n    acting: 86\n  by_consequence:\n    read: 47\n    write: 76\n    physical: 9\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /categories\n  method: get\n  operationId: categories_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: post\n  operationId: categories_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /categories/{id}\n  method: get\n  operationId: categories_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories/{id}\n  method: patch\n  operationId: categories_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /categories/{id}\n  method: delete\n  operationId: categories_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /categories/reorder\n  method: post\n  operationId: categories_reorder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /categories/image-uploads\n  method: post\n  operationId: categories_create_image_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /categories/image-uploads/complete\n  method: post\n  operationId: categories_complete_image_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /categories/images\n  method: post\n  operationId: categories_upload_image\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products\n  method: get\n  operationId: products_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: post\n  operationId: products_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/{id}\n  method: get\n  operationId: products_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{id}\n  method: patch\n  operationId: products_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/{id}\n  method: delete\n  operationId: products_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /products/{id}/units\n  method: get\n  operationId: products_list_units\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{id}/status\n  method: post\n  operationId: products_update_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/{id}/duplicate\n  method: post\n  operationId: products_duplicate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/reorder\n  method: post\n  operationId:\
  \ products_reorder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/image-uploads\n  method: post\n  operationId: products_create_image_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/image-uploads/complete\n  method: post\n  operationId: products_complete_image_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /products/images\n  method: post\n  operationId: products_upload_image\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/{id}/images/enhance\n  method: post\n  operationId: products_enhance_image\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/{id}/images/remove-background\n  method: post\n  operationId: products_remove_image_background\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/{id}/images/use-version\n  method: post\n  operationId: products_use_image_version\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/{id}/activity\n  method: get\n  operationId: products_get_activity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{id}/reservation-timeline\n  method: get\n  operationId: products_get_reservation_timeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /products/{productId}/seasonal-pricings\n  method: get\n  operationId: products_list_seasonal_pricings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{productId}/seasonal-pricings\n  method: post\n  operationId: products_create_seasonal_pricing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/seasonal-pricings/{id}\n  method: patch\n  operationId: products_update_seasonal_pricing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /products/seasonal-pricings/{id}\n  method: delete\n  operationId: products_delete_seasonal_pricing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/seasonal-pricings/{id}/duplicate\n  method: post\n  operationId: products_duplicate_seasonal_pricing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/units/{unitId}/history\n  method: get\n  operationId: products_get_unit_history\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/units/{unitId}/downtimes\n  method: post\n  operationId: products_declare_downtime\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/downtimes/{downtimeId}\n  method: patch\n  operationId: products_update_downtime\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/downtimes/{downtimeId}\n  method: delete\n  operationId: products_delete_downtime\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/downtimes/{downtimeId}/close\n  method: post\n  operationId: products_close_downtime\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/units/{unitId}/retire\n  method: post\n  operationId: products_retire_unit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/units/{unitId}/reinstate\n\
  \  method: post\n  operationId: products_reinstate_unit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/units/{unitId}\n  method: patch\n  operationId: products_update_unit_details\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /variants\n  method: get\n  operationId: products_list_variants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /variants\n  method: post\n  operationId: products_create_variant\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /variants/{id}\n  method: patch\n  operationId: products_update_variant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /variants/{id}\n  method: delete\n  operationId: products_delete_variant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /variants/{id}/active\n  method: post\n  operationId: products_set_variant_active\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /variants/usage\n  method: get\n  operationId: products_get_variant_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /variants/{id}/withdraw\n  method: post\n  operationId: products_withdraw_variant\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /variants/{definitionId}/values\n  method: post\n  operationId: products_create_variant_value\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /variants/values/{id}\n  method: patch\n  operationId: products_update_variant_value\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /variants/values/{id}\n  method: delete\n  operationId: products_delete_variant_value\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations\n  method: get\n  operationId: reservations_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reservations\n  method: post\n  operationId: reservations_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations/{id}\n  method: get\n  operationId: reservations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reservations/{id}\n  method: post\n  operationId: reservations_update\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations/{id}/preparation-sheet\n  method: get\n  operationId: reservations_get_preparation_sheet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reservations/counters\n  method: get\n  operationId: reservations_poll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reservations/calendar\n  method: get\n  operationId: reservations_list_calendar_period\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /reservations/planning\n  method: get\n  operationId: reservations_get_planning_timeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reservations/upcoming\n  method: get\n  operationId: reservations_list_upcoming\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reservations/overdue\n  method: get\n  operationId: reservations_list_overdue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reservations/{id}/status\n  method: post\n  operationId: reservations_update_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations/{id}/cancel\n  method: post\n  operationId: reservations_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations/{id}/notes\n  method: patch\n  operationId: reservations_update_notes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations/{id}/archive\n  method: post\n  operationId: reservations_archive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations/{id}/restore\n  method: post\n  operationId: reservations_restore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations/archive/years\n  method: get\n  operationId: reservations_list_archive_years\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reservations/{id}/returns\n  method: post\n  operationId: reservations_record_return\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations/{id}/returns\n  method: get\n  operationId: reservations_list_returns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reservations/{id}/returns/{returnId}/cancel\n  method: post\n  operationId: reservations_cancel_return\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations/{id}/preparation\n  method: post\n  operationId: reservations_set_prepared\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations/{id}/signing-links\n  method: post\n  operationId: reservations_create_signing_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations/{id}/signing-links/{linkId}\n  method: get\n  operationId: reservations_get_signing_link\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reservations/{id}/signing-links/{linkId}\n  method: delete\n  operationId: reservations_revoke_signing_link\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /reservations/{id}/signed-documents/{documentId}\n  method: get\n  operationId: reservations_get_signed_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reservations/{id}/inspections/{inspectionType}/reopen\n  method: post\n  operationId: reservations_reopen_inspection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /online-store\n  method: patch\n  operationId: online_store_update\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /online-store/slug-availability\n  method: get\n  operationId: online_store_check_slug_availability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /online-store/slug\n  method: post\n  operationId: online_store_update_slug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /online-store/appearance\n  method: patch\n  operationId: online_store_update_appearance\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /online-store/image-uploads\n  method: post\n  operationId: online_store_create_image_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /online-store/image-uploads/complete\n  method: post\n  operationId: online_store_complete_image_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /online-store/images\n  method: post\n  operationId: online_store_upload_image\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search\n  method: get\n  operationId: search_global\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/dashboard\n  method: get\n  operationId: get_dashboard_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/revenue\n  method: get\n  operationId: get_revenue_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /analytics/products\n  method: get\n  operationId: get_product_performance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners\n  method: get\n  operationId: partners_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/{partnerId}/statement\n  method: get\n  operationId: partners_get_statement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings\n  method: get\n  operationId: settings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings/store-info\n  method: patch\n  operationId: settings_update_store_info\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/company\n  method: patch\n  operationId: settings_update_company\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/legal\n  method: patch\n  operationId: settings_update_legal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /settings/reservation-rules\n  method: patch\n  operationId: settings_update_reservation_rules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/reservation-list\n  method: patch\n  operationId: settings_update_reservation_list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/business-hours\n  method: patch\n  operationId: settings_update_business_hours\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/delivery\n  method: patch\n  operationId: settings_update_delivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/locations\n  method: post\n  operationId: settings_create_location\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/locations/{id}\n  method: patch\n  operationId: settings_update_location\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/locations/{id}/active\n  method: post\n  operationId: settings_set_location_active\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/taxes\n  method: patch\n  operationId: settings_update_taxes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/legal-profile\n  method:\
  \ get\n  operationId: settings_get_legal_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings/legal-profile\n  method: patch\n  operationId: settings_update_legal_profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/company-registry\n  method: get\n  operationId: settings_search_company_registry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings/customer-notifications\n  method: get\n  operationId: settings_get_customer_notifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (40 KB total) ---\n# Full source: https://artifacts.apis.io/louez-io/agentic-access/louez-io-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/louez-io/agentic-access/louez-io-agentic-access.yml
summary_line: 133 operations · 86 acting · 1 human-in-the-loop
tags:
- Company
- Equipment Rental
- Rental Management
- Software-as-a-Service
- Booking
- Payments
- E-Signature
- Open Source
- MCP
---
