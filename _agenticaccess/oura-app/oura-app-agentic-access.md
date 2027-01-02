---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 7
api_specs:
- filename: oura-app-account-api-openapi.yml
  format: yaml
  label: Oura App Account API
  slug: oura-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oura-app/openapi/oura-app-account-api-openapi.yml
- filename: oura-app-auth-cookie-api-openapi.yml
  format: yaml
  label: Oura App Auth Cookie API
  slug: oura-app-auth-cookie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oura-app/openapi/oura-app-auth-cookie-api-openapi.yml
- filename: oura-app-auth-flow-api-openapi.yml
  format: yaml
  label: Oura App Auth Flow API
  slug: oura-app-auth-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oura-app/openapi/oura-app-auth-flow-api-openapi.yml
- filename: oura-app-me-api-openapi.yml
  format: yaml
  label: Oura App Me API
  slug: oura-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oura-app/openapi/oura-app-me-api-openapi.yml
- filename: oura-app-xsrf-api-openapi.yml
  format: yaml
  label: Oura App Xsrf API
  slug: oura-app-xsrf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oura-app/openapi/oura-app-xsrf-api-openapi.yml
consequence_counts:
  read: 7
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Oura App Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/account/reset-password
operation_count: 14
overview: 'Oura App exposes 14 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 6 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Oura App
provider_slug: oura-app
slug: oura-app-agentic-access
source_filename: oura-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: generated\nsource: openapi/cloud.ouraring.com-openapi.json, openapi/oura-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 7\n    acting: 7\n  by_consequence:\n    read: 7\n    write: 6\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/xsrf\n  method: get\n  operationId: get_api_xsrf_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/support-access\n  method: get\n  operationId: get_api_account_support_access_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/support-access\n  method: put\n  operationId: put_api_account_support_access_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/chatbot-access\n  method: get\n  operationId: get_api_account_chatbot_access_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/chatbot-access\n  method: put\n  operationId: put_api_account_chatbot_access_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth-flow\n  method: post\n  operationId: post_api_auth_flow_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth-cookie\n  method: post\n  operationId: post_api_auth_cookie_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/me\n  method: get\n  operationId: get_api_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me/support-access\n\
  \  method: get\n  operationId: get_api_me_support_access_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me/support-access/{right_uid}\n  method: delete\n  operationId: delete_api_me_support_access__right_uid__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/verify-email\n  method: post\n  operationId: post_api_account_verify_email_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/reset-password\n\
  \  method: post\n  operationId: post_api_account_reset_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/account/logout\n  method: get\n  operationId: get_v2_account_logout_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/xsrf\n  method: get\n  operationId: get_api_xsrf_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/oura-app/agentic-access/oura-app-agentic-access.yml
summary_line: 14 operations · 7 acting · 1 human-in-the-loop
tags:
- Fitness
- Heart Health
- Women's Health
---
