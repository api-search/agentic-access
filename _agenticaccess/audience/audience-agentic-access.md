---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 18
api_specs:
- filename: audience-account-api-openapi.yml
  format: yaml
  label: Audience Account API
  slug: audience-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audience/openapi/audience-account-api-openapi.yml
- filename: audience-admin-api-openapi.yml
  format: yaml
  label: Audience Admin API
  slug: audience-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audience/openapi/audience-admin-api-openapi.yml
- filename: audience-qr-api-openapi.yml
  format: yaml
  label: Audience Qr API
  slug: audience-qr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audience/openapi/audience-qr-api-openapi.yml
- filename: audience-user-api-openapi.yml
  format: yaml
  label: Audience User API
  slug: audience-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audience/openapi/audience-user-api-openapi.yml
- filename: audience-version-api-openapi.yml
  format: yaml
  label: Audience Version API
  slug: audience-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audience/openapi/audience-version-api-openapi.yml
consequence_counts:
  read: 18
  safety-critical: 1
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Audience Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/user/reset-password
operation_count: 36
overview: 'Audience exposes 36 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 17 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Audience
provider_slug: audience
slug: audience-agentic-access
source_filename: audience-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/audience-api-settings-api-openapi.yml, openapi/audience-aptivada-api-v2-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    acting: 18\n    connected: 18\n  by_consequence:\n    write: 17\n    read: 18\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /:version/admin/login\n  method: post\n  operationId: admin-login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/account/:client_id/account/by-keyword\n\
  \  method: get\n  operationId: search-child-accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/account/:client_id/stats/calendar\n  method: get\n  operationId: account-calendar-stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/account/{client_id}\n  method: get\n  operationId: get-account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/account/{client_id}/accounts\n  method: get\n  operationId: get-child-accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/account/{client_id}/app/create\n  method: post\n  operationId: create-app\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/account/{client_id}/app/{app_id}\n  method: get\n  operationId: get-campaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/account/{client_id}/app/{app_id}/choose-keyword-winner\n  method: post\n  operationId: choose-keyword-winner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/account/{client_id}/app/{app_id}/choose-winner\n  method: post\n  operationId: choose-winner\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/account/{client_id}/app/{app_id}/chooseInstantWinnerByOdds\n  method: post\n  operationId: choose-instant-winner-by-odds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/account/{client_id}/app/{app_id}/complete-entry\n  method: post\n  operationId: complete-entry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/account/{client_id}/app/{app_id}/keyword-submissions\n  method: get\n  operationId: get-countdown-keyword-submission-totals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/account/{client_id}/app/{app_id}/response-stats\n  method: get\n  operationId: get-quiz-response-stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/account/{client_id}/app/{app_id}/stats\n  method: get\n  operationId: get-campaign-stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/account/{client_id}/app/{app_id}/submit-countdown-keyword\n  method: post\n  operationId: submit-countdown-keyword\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/account/{client_id}/app/{app_id}/submit-entry\n  method: post\n  operationId: submit-entry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/account/{client_id}/app/{app_id}/syndicate\n  method: get\n  operationId: get-campaign-syndicate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/account/{client_id}/app/{app_id}/update\n  method: post\n  operationId: update-campaign\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/account/{client_id}/app/{app_id}/validate-countdown-keyword\n  method: post\n  operationId: validate-countdown-keyword\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/account/{client_id}/app/{app_id}/winners\n  method: get\n  operationId: get-winners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/account/{client_id}/apps\n  method: get\n  operationId: account-campaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v2/account/{client_id}/oauth/token\n  method: post\n  operationId: get-admin-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/account/{client_id}/stats/network\n  method: get\n  operationId: accounts-network-stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/account/{client_id}/user\n  method: get\n  operationId: get-user-1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/account/{client_id}/user-attributes\n  method: get\n  operationId: get-user-attributes\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/account/{client_id}/user-search\n  method: get\n  operationId: account-user-search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/account/{client_id}/user/forget\n  method: post\n  operationId: forget-user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/account/{client_id}/user/update\n  method: post\n  operationId: update-user-1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/admin/token/verify\n  method: post\n  operationId: verify-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/qr/{type}\n  method: post\n  operationId: generate-qr-code\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/user/\n  method: get\n  operationId: get-user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/user/login\n\
  \  method: post\n  operationId: login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/user/oauth/token\n  method: post\n  operationId: get-user-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/user/reset-password\n  method: post\n  operationId: reset-password\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n- path: /v2/user/update\n  method: post\n  operationId: update-user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/{client_id}/apps\n  method: get\n  operationId: get-campaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/audience/agentic-access/audience-agentic-access.yml
summary_line: 36 operations · 18 acting · 1 human-in-the-loop
tags:
- Company
- Audiences
- Engagement
- Marketing
- Software-as-a-Service
---
