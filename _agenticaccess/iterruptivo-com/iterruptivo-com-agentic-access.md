---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 13
api_specs:
- filename: iterruptivo-com-admin-api-openapi.yml
  format: yaml
  label: ITERRUPTIVO Admin API
  slug: iterruptivo-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterruptivo-com/openapi/iterruptivo-com-admin-api-openapi.yml
- filename: iterruptivo-com-articles-api-openapi.yml
  format: yaml
  label: ITERRUPTIVO Articles API
  slug: iterruptivo-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterruptivo-com/openapi/iterruptivo-com-articles-api-openapi.yml
- filename: iterruptivo-com-auth-api-openapi.yml
  format: yaml
  label: ITERRUPTIVO Auth API
  slug: iterruptivo-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterruptivo-com/openapi/iterruptivo-com-auth-api-openapi.yml
- filename: iterruptivo-com-contact-api-openapi.yml
  format: yaml
  label: ITERRUPTIVO Contact API
  slug: iterruptivo-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterruptivo-com/openapi/iterruptivo-com-contact-api-openapi.yml
- filename: iterruptivo-com-events-api-openapi.yml
  format: yaml
  label: ITERRUPTIVO Events API
  slug: iterruptivo-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterruptivo-com/openapi/iterruptivo-com-events-api-openapi.yml
- filename: iterruptivo-com-health-api-openapi.yml
  format: yaml
  label: ITERRUPTIVO Health API
  slug: iterruptivo-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterruptivo-com/openapi/iterruptivo-com-health-api-openapi.yml
- filename: iterruptivo-com-newsletter-api-openapi.yml
  format: yaml
  label: ITERRUPTIVO Newsletter API
  slug: iterruptivo-com-newsletter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterruptivo-com/openapi/iterruptivo-com-newsletter-api-openapi.yml
- filename: iterruptivo-com-users-api-openapi.yml
  format: yaml
  label: ITERRUPTIVO Users API
  slug: iterruptivo-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterruptivo-com/openapi/iterruptivo-com-users-api-openapi.yml
consequence_counts:
  read: 13
  safety-critical: 1
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: ITERRUPTIVO Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/auth/logout
operation_count: 29
overview: 'ITERRUPTIVO exposes 29 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 15 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ITERRUPTIVO
provider_slug: iterruptivo-com
slug: iterruptivo-com-agentic-access
source_filename: iterruptivo-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/iterruptivo-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    acting: 16\n    connected: 13\n  by_consequence:\n    write: 15\n    safety-critical: 1\n    read: 13\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/auth/login\n  method: post\n  operationId: login_api_v1_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/refresh\n  method: post\n  operationId: refresh_api_v1_auth_refresh_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/logout\n  method: post\n  operationId: logout_api_v1_auth_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/auth/me\n  method: get\n  operationId: me_api_v1_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users\n  method: get\n  operationId: list_users_api_v1_users_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users\n  method: post\n  operationId: create_user_api_v1_users_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{user_id}\n  method: get\n  operationId: get_user_api_v1_users__user_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users/{user_id}\n  method: put\n  operationId: update_user_api_v1_users__user_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{user_id}\n  method: delete\n  operationId: delete_user_api_v1_users__user_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{user_id}/password\n  method: put\n  operationId: change_password_api_v1_users__user_id__password_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles\n  method: get\n  operationId: list_articles_api_v1_articles_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles\n  method: post\n  operationId: create_article_api_v1_articles_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/category/{category}\n  method: get\n  operationId: list_by_category_api_v1_articles_category__category__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/{slug}\n  method: get\n  operationId: get_article_api_v1_articles__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/articles/{slug}\n  method: put\n  operationId: update_article_api_v1_articles__slug__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/{slug}\n  method: delete\n  operationId: delete_article_api_v1_articles__slug__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/newsletter\n  method: get\n  operationId: list_subscribers_api_v1_newsletter_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/newsletter/subscribe\n  method: post\n  operationId: subscribe_api_v1_newsletter_subscribe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/newsletter/confirm/{token}\n  method: post\n  operationId: confirm_api_v1_newsletter_confirm__token__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/newsletter/unsubscribe\n  method: post\n  operationId: unsubscribe_api_v1_newsletter_unsubscribe_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contact\n  method: get\n  operationId: list_contacts_api_v1_contact_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contact\n  method: post\n  operationId: submit_contact_api_v1_contact_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contact/{contact_id}\n  method: get\n  operationId: get_contact_api_v1_contact__contact_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contact/{contact_id}\n  method: patch\n  operationId: update_contact_status_api_v1_contact__contact_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/events/{event_slug}/responses\n  method: post\n  operationId: submit_event_response_api_v1_events__event_slug__responses_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/events/{event_slug}/responses\n  method: get\n  operationId: list_event_responses_api_v1_events__event_slug__responses_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/{event_slug}/stats\n  method: get\n  operationId: get_event_response_stats_api_v1_events__event_slug__stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/stats\n  method: get\n  operationId: get_stats_api_v1_admin_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/iterruptivo-com/agentic-access/iterruptivo-com-agentic-access.yml
summary_line: 29 operations · 16 acting · 1 human-in-the-loop
tags:
- AI-First
- Software Factory
- Enterprise Software
- EdTech
- Cybersecurity
---
