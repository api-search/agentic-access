---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 37
api_specs:
- filename: maginary-ai-api-keys-api-openapi.yml
  format: yaml
  label: Maginary API Keys API
  slug: maginary-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-api-keys-api-openapi.yml
- filename: maginary-ai-auth-api-openapi.yml
  format: yaml
  label: Maginary Auth API
  slug: maginary-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-auth-api-openapi.yml
- filename: maginary-ai-checkout-stripe-api-openapi.yml
  format: yaml
  label: Maginary Checkout Stripe API
  slug: maginary-ai-checkout-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-checkout-stripe-api-openapi.yml
- filename: maginary-ai-credit-check-api-openapi.yml
  format: yaml
  label: Maginary Credit Check API
  slug: maginary-ai-credit-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-credit-check-api-openapi.yml
- filename: maginary-ai-credits-config-api-openapi.yml
  format: yaml
  label: Maginary Credits Config API
  slug: maginary-ai-credits-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-credits-config-api-openapi.yml
- filename: maginary-ai-events-api-openapi.yml
  format: yaml
  label: Maginary Events API
  slug: maginary-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-events-api-openapi.yml
- filename: maginary-ai-faqs-api-openapi.yml
  format: yaml
  label: Maginary Faqs API
  slug: maginary-ai-faqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-faqs-api-openapi.yml
- filename: maginary-ai-gens-api-openapi.yml
  format: yaml
  label: Maginary Gens API
  slug: maginary-ai-gens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-gens-api-openapi.yml
- filename: maginary-ai-image-of-the-day-api-openapi.yml
  format: yaml
  label: Maginary Image Of The Day API
  slug: maginary-ai-image-of-the-day-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-image-of-the-day-api-openapi.yml
- filename: maginary-ai-products-api-openapi.yml
  format: yaml
  label: Maginary Products API
  slug: maginary-ai-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-products-api-openapi.yml
- filename: maginary-ai-profiles-api-openapi.yml
  format: yaml
  label: Maginary Profiles API
  slug: maginary-ai-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-profiles-api-openapi.yml
- filename: maginary-ai-public-api-openapi.yml
  format: yaml
  label: Maginary Public API
  slug: maginary-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-public-api-openapi.yml
- filename: maginary-ai-recipes-api-openapi.yml
  format: yaml
  label: Maginary Recipes API
  slug: maginary-ai-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-recipes-api-openapi.yml
- filename: maginary-ai-reviews-api-openapi.yml
  format: yaml
  label: Maginary Reviews API
  slug: maginary-ai-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-reviews-api-openapi.yml
- filename: maginary-ai-seo-api-openapi.yml
  format: yaml
  label: Maginary Seo API
  slug: maginary-ai-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-seo-api-openapi.yml
consequence_counts:
  physical: 2
  read: 37
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Maginary Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /auth/wallet-account/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout-stripe/create-session/
operation_count: 57
overview: 'Maginary exposes 57 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 37 read, 18 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Maginary
provider_slug: maginary-ai
slug: maginary-ai-agentic-access
source_filename: maginary-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/maginary-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 57\n  by_action_class:\n    connected: 37\n    acting: 20\n  by_consequence:\n    read: 37\n    write: 18\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api-keys/\n  method: get\n  operationId: api-keys_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys/\n  method: post\n  operationId: api-keys_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/{key_prefix}/\n  method: delete\n  operationId: api-keys_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/account-status/\n  method: get\n  operationId: auth_account-status_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/register/\n  method: post\n  operationId: auth_register_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /auth/wallet-account/\n  method: post\n  operationId: auth_wallet-account_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkout-stripe/create-session/\n  method: post\n  operationId: checkout-stripe_create_session\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credit-check/\n  method: post\n  operationId: credit-check_create\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credits-config/\n  method: get\n  operationId: credits-config_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/active/\n  method: get\n  operationId: events_active_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{event_keyword}/templates/\n  method: get\n  operationId: events_templates_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /faqs/\n  method: get\n  operationId: faqs_list\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /faqs/category/{category}/\n  method: get\n  operationId: faqs_by_category\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /faqs/{slug}/\n  method: get\n  operationId: faqs_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gens/\n  method: get\n  operationId: gens_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gens/\n  method: post\n  operationId: gens_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gens/check-slug/\n  method: get\n  operationId: gens_check_slug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gens/current/\n  method: get\n  operationId: gens_get_current_generation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gens/demo-prompts/\n  method: get\n  operationId: gens_demo_prompts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gens/discover/\n  method: get\n  operationId: gens_discover_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /gens/{uuid}/\n  method: get\n  operationId: gens_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gens/{uuid}/actions/\n  method: post\n  operationId: gens_execute_action\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gens/{uuid}/progress/\n  method: get\n  operationId: gens_get_progress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /image-of-the-day/\n  method: get\n  operationId: image-of-the-day_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/\n  method: get\n  operationId: products_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{id}/\n  method: get\n  operationId: products_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiles/me/\n  method: get\n  operationId: profiles_me_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiles/me/\n  method: put\n  operationId: profiles_me_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /profiles/me/\n  method: patch\n  operationId: profiles_me_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiles/me/toggle-privacy/\n  method: post\n  operationId: profiles_me_toggle_privacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiles/upload-avatar/\n  method: post\n  operationId: profiles_upload_avatar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiles/{username}/\n  method: get\n  operationId: profiles_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiles/{username}/generations/\n  method: get\n  operationId: profiles_generations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiles/{username}/recipes/\n  method: get\n  operationId: profiles_recipes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/active-event/\n  method: get\n  operationId: public_active-event_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes/\n  method: get\n  operationId: recipes_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes/\n  method: post\n  operationId: recipes_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recipes/favorites/\n  method: get\n  operationId: recipes_favorites_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes/featured/\n  method: get\n  operationId: recipes_featured\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes/my/\n  method: get\n  operationId: recipes_my_recipes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes/trending/\n  method: get\n  operationId: recipes_trending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes/{uuid}/\n  method: get\n  operationId: recipes_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes/{uuid}/\n  method: put\n  operationId: recipes_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /recipes/{uuid}/\n  method: delete\n  operationId: recipes_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recipes/{uuid}/bake/\n  method: post\n  operationId: recipes_bake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recipes/{uuid}/comment/\n  method: post\n  operationId: recipes_comment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recipes/{uuid}/comments/\n  method: get\n  operationId: recipes_comments_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes/{uuid}/favorite/\n  method: post\n  operationId: recipes_favorite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recipes/{uuid}/steal/\n  method: post\n  operationId: recipes_steal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /recipes/{uuid}/use/\n  method: post\n  operationId: recipes_use\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reviews/\n  method: get\n  operationId: reviews_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reviews/stats/\n  method: get\n  operationId: reviews_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seo/daily-images/\n  method: get\n  operationId: seo_daily-images_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seo/daily-images/{date_str}/\n  method: get\n  operationId: seo_daily-images_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seo/generations/\n  method: get\n  operationId: seo_generations_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seo/profiles/\n  method: get\n  operationId: seo_profiles_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seo/recipes/\n  method: get\n  operationId: seo_recipes_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/maginary-ai/agentic-access/maginary-ai-agentic-access.yml
summary_line: 57 operations · 20 acting
tags:
- AI Generation
- Image Generation
- Video Generation
- Creative Tools
---
