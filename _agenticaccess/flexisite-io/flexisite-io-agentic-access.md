---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 18
api_specs:
- filename: flexisite-io-blocks-api-openapi.yml
  format: yaml
  label: FlexiSite.io Blocks API
  slug: flexisite-io-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-blocks-api-openapi.yml
- filename: flexisite-io-commerce-api-openapi.yml
  format: yaml
  label: FlexiSite.io Commerce API
  slug: flexisite-io-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-commerce-api-openapi.yml
- filename: flexisite-io-drafts-api-openapi.yml
  format: yaml
  label: FlexiSite.io Drafts API
  slug: flexisite-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-drafts-api-openapi.yml
- filename: flexisite-io-facts-api-openapi.yml
  format: yaml
  label: FlexiSite.io Facts API
  slug: flexisite-io-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-facts-api-openapi.yml
- filename: flexisite-io-me-api-openapi.yml
  format: yaml
  label: FlexiSite.io Me API
  slug: flexisite-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-me-api-openapi.yml
- filename: flexisite-io-media-api-openapi.yml
  format: yaml
  label: FlexiSite.io Media API
  slug: flexisite-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-media-api-openapi.yml
- filename: flexisite-io-quick-build-api-openapi.yml
  format: yaml
  label: FlexiSite.io Quick Build API
  slug: flexisite-io-quick-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-quick-build-api-openapi.yml
- filename: flexisite-io-subdomains-api-openapi.yml
  format: yaml
  label: FlexiSite.io Subdomains API
  slug: flexisite-io-subdomains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-subdomains-api-openapi.yml
- filename: flexisite-io-templates-api-openapi.yml
  format: yaml
  label: FlexiSite.io Templates API
  slug: flexisite-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-templates-api-openapi.yml
- filename: flexisite-io-validate-api-openapi.yml
  format: yaml
  label: FlexiSite.io Validate API
  slug: flexisite-io-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-validate-api-openapi.yml
consequence_counts:
  physical: 7
  read: 18
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: FlexiSite.io Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /me/settings
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /commerce/checkout/booking
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /commerce/checkout/shop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /commerce/inquiries
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /commerce/quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /drafts/{id}/send-claim-email
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /me/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /me/stripe-onboarding
operation_count: 32
overview: 'FlexiSite.io exposes 32 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 6 write, 7 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FlexiSite.io
provider_slug: flexisite-io
slug: flexisite-io-agentic-access
source_filename: flexisite-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/flexisite-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 18\n    acting: 14\n  by_consequence:\n    read: 18\n    write: 6\n    physical: 7\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /facts\n  method: get\n  operationId: getPlatformFacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /blocks\n  method: get\n  operationId: listBlocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subdomains\n  method: get\n  operationId: checkSubdomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media\n  method: get\n  operationId: searchStockImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /validate\n  method: post\n  operationId: validateSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quick-build\n  method: post\n  operationId: quickBuildSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts\n  method: post\n  operationId: createSiteDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts/{id}\n  method: get\n  operationId: getSiteDraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drafts/{id}/ops\n  method: post\n  operationId: editSiteDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts/{id}/send-claim-email\n  method: post\n  operationId: sendClaimEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/site\n  method: get\n  operationId: getMySite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - site:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/site/ops\n  method: post\n  operationId: updateMySite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - site:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/setup-status\n  method: get\n  operationId: getSetupStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - site:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/stripe-onboarding\n  method: post\n  operationId: startStripeOnboarding\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - payments:setup\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/settings\n  method: post\n  operationId: configureStoreSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - site:write\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /me/summary\n  method: get\n  operationId: getBusinessSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ops:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/orders\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ops:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/orders\n  method: post\n  operationId: fulfillOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - ops:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/bookings\n  method: get\n  operationId: listBookings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ops:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/bookings\n  method: post\n  operationId: respondBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ops:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/inquiries\n  method: get\n  operationId: listInquiries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ops:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/inquiries\n  method:\
  \ post\n  operationId: replyInquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ops:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /commerce/businesses\n  method: get\n  operationId: discoverBusinesses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /commerce/businesses/{slug}/record\n  method: get\n  operationId: getBusinessRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /commerce/businesses/{slug}/catalog\n  method: get\n  operationId: getBusinessCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /commerce/businesses/{slug}/availability\n  method: get\n  operationId: checkAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /commerce/quote\n  method: post\n  operationId: quotePurchase\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /commerce/checkout/shop\n  method: post\n  operationId: createShopCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /commerce/checkout/booking\n  method: post\n  operationId: createBookingCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /commerce/checkout/status\n  method: get\n  operationId: getCheckoutStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /commerce/inquiries\n  method: post\n  operationId: submitInquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/flexisite-io/agentic-access/flexisite-io-agentic-access.yml
summary_line: 32 operations · 14 acting · 1 human-in-the-loop
tags:
- Company
- Website Builder
- Booking
- E-Commerce
- Payments
- MCP
- Small Business
- AI Agents
---
