---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 38
api_specs:
- filename: journeyfoods-io-admin-api-openapi.yml
  format: yaml
  label: Journey Foods Admin API
  slug: journeyfoods-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-admin-api-openapi.yml
- filename: journeyfoods-io-allergens-api-openapi.yml
  format: yaml
  label: Journey Foods Allergens API
  slug: journeyfoods-io-allergens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-allergens-api-openapi.yml
- filename: journeyfoods-io-authentication-api-openapi.yml
  format: yaml
  label: Journey Foods Authentication API
  slug: journeyfoods-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-authentication-api-openapi.yml
- filename: journeyfoods-io-default-api-openapi.yml
  format: yaml
  label: Journey Foods Default API
  slug: journeyfoods-io-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-default-api-openapi.yml
- filename: journeyfoods-io-developer-api-openapi.yml
  format: yaml
  label: Journey Foods Developer API
  slug: journeyfoods-io-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-developer-api-openapi.yml
- filename: journeyfoods-io-developer-management-api-openapi.yml
  format: yaml
  label: Journey Foods Developer Management API
  slug: journeyfoods-io-developer-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-developer-management-api-openapi.yml
- filename: journeyfoods-io-formulation-api-openapi.yml
  format: yaml
  label: Journey Foods Formulation API
  slug: journeyfoods-io-formulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-formulation-api-openapi.yml
- filename: journeyfoods-io-ingredients-api-openapi.yml
  format: yaml
  label: Journey Foods Ingredients API
  slug: journeyfoods-io-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-ingredients-api-openapi.yml
- filename: journeyfoods-io-nutrients-api-openapi.yml
  format: yaml
  label: Journey Foods Nutrients API
  slug: journeyfoods-io-nutrients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-nutrients-api-openapi.yml
- filename: journeyfoods-io-products-api-openapi.yml
  format: yaml
  label: Journey Foods Products API
  slug: journeyfoods-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-products-api-openapi.yml
- filename: journeyfoods-io-public-services-api-openapi.yml
  format: yaml
  label: Journey Foods Public Services API
  slug: journeyfoods-io-public-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-public-services-api-openapi.yml
- filename: journeyfoods-io-users-api-openapi.yml
  format: yaml
  label: Journey Foods Users API
  slug: journeyfoods-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-users-api-openapi.yml
consequence_counts:
  physical: 2
  read: 38
  safety-critical: 2
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Journey Foods Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /developer/keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /developer/keys/{key_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /developer/subscribe
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /developer/verify-payment
operation_count: 57
overview: 'Journey Foods exposes 57 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read, 15 write, 2 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Journey Foods
provider_slug: journeyfoods-io
slug: journeyfoods-io-agentic-access
source_filename: journeyfoods-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/journeyfoods-io-developer-portal-backend-swagger.yml, openapi/journeyfoods-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 57\n  by_action_class:\n    connected: 38\n    acting: 19\n  by_consequence:\n    read: 38\n    write: 15\n    safety-critical: 2\n    physical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /\n  method: get\n  operationId: get_health_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/logs\n  method: get\n  operationId: get_admin_logs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/stats\n  method: get\n  operationId: get_admin_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /allergens\n  method: get\n  operationId: get_allergen_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /allergens/search\n  method: get\n  operationId: get_allergen_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /allergens/search/{search_text}\n  method: get\n  operationId: get_allergen_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /allergens/{ingredient_id}\n  method: get\n  operationId:\
  \ get_allergen_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developer/billing\n  method: get\n  operationId: get_developer_billing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developer/billing-dashboard\n  method: get\n  operationId: get_billing_dashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developer/cancel-subscription\n  method: post\n  operationId: post_cancel_subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /developer/create-portal-session\n  method: post\n  operationId: post_create_portal_session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /developer/keys\n  method: get\n  operationId: get_key_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developer/keys\n  method: post\n  operationId: post_key_list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /developer/keys/{key_id}\n  method: delete\n  operationId:\
  \ delete_key_detail\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /developer/profile\n  method: get\n  operationId: get_developer_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developer/subscribe\n  method: post\n  operationId: post_subscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /developer/usage\n  method:\
  \ get\n  operationId: get_usage_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developer/usage/logs\n  method: get\n  operationId: get_usage_logs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developer/usage/logs/csv\n  method: get\n  operationId: get_usage_logs_csv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developer/verify-payment\n  method: post\n  operationId: post_verify_payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /developer/webhook\n  method: post\n  operationId: post_hyperline_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /formulation/substitutes\n  method: post\n  operationId: post_formulation_substitutes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingredients\n  method: get\n  operationId: get_ingredient_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingredients/search\n  method: get\n  operationId: get_ingredient_search\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingredients/search/{search_text}\n  method: get\n  operationId: get_ingredient_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingredients/{ingredient_id}\n  method: get\n  operationId: get_ingredient_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nutrients\n  method: get\n  operationId: get_nutrient_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nutrients/search\n  method: get\n  operationId: get_nutrient_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /nutrients/search/{search_text}\n  method: get\n  operationId: get_nutrient_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nutrients/{ingredient_id}\n  method: get\n  operationId: get_nutrient_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/search\n  method: get\n  operationId: get_product_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/search/{search_text}\n  method: get\n  operationId: get_product_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{product_id}/cost\n  method:\
  \ get\n  operationId: get_product_cost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{product_id}/sustainability\n  method: get\n  operationId: get_product_sustainability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/google/\n  method: post\n  operationId: post_google_auth\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/me\n  method: get\n  operationId: get_user_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /users/me\n  method: delete\n  operationId: delete_user_profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/me\n  method: put\n  operationId: put_user_profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/me/password\n  method: put\n  operationId: put_user_password\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /users/register/\n  method: post\n  operationId: post_signup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /allergens/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developer/keys\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developer/keys\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /developer/keys/{key_id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /developer/profile\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developer/usage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developer/usage/logs\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /ingredients/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingredients/{ingredient_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nutrients/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/login\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/me\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/me\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/me/password\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/register\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/journeyfoods-io/agentic-access/journeyfoods-io-agentic-access.yml
summary_line: 57 operations · 19 acting · 2 human-in-the-loop
tags:
- Company
- Food
- Consumer Packaged Goods
- Supply Chain
- Ingredients
- Nutrition
- Artificial Intelligence
---
