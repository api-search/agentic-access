---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 9
api_specs:
- filename: obsideo-io-account-api-openapi.yml
  format: yaml
  label: Obsideo Account API
  slug: obsideo-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-account-api-openapi.yml
- filename: obsideo-io-auth-api-openapi.yml
  format: yaml
  label: Obsideo Auth API
  slug: obsideo-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-auth-api-openapi.yml
- filename: obsideo-io-billing-api-openapi.yml
  format: yaml
  label: Obsideo Billing API
  slug: obsideo-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-billing-api-openapi.yml
- filename: obsideo-io-health-api-openapi.yml
  format: yaml
  label: Obsideo Health API
  slug: obsideo-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-health-api-openapi.yml
- filename: obsideo-io-import-api-openapi.yml
  format: yaml
  label: Obsideo Import API
  slug: obsideo-io-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-import-api-openapi.yml
- filename: obsideo-io-notices-api-openapi.yml
  format: yaml
  label: Obsideo Notices API
  slug: obsideo-io-notices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-notices-api-openapi.yml
- filename: obsideo-io-shares-api-openapi.yml
  format: yaml
  label: Obsideo Shares API
  slug: obsideo-io-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-shares-api-openapi.yml
- filename: obsideo-io-trial-api-openapi.yml
  format: yaml
  label: Obsideo Trial API
  slug: obsideo-io-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-trial-api-openapi.yml
consequence_counts:
  physical: 1
  read: 9
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Obsideo Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
operation_count: 26
overview: 'Obsideo exposes 26 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 16 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Obsideo
provider_slug: obsideo-io
slug: obsideo-io-agentic-access
source_filename: obsideo-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/obsideo-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 9\n    acting: 17\n  by_consequence:\n    read: 9\n    write: 16\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/start\n  method: post\n  operationId: auth_start_v1_auth_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/verify\n  method: post\n  operationId: auth_verify_v1_auth_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/logout\n  method: post\n  operationId: auth_logout_v1_auth_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/logout-all\n  method: post\n  operationId: auth_logout_all_v1_auth_logout_all_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/me\n  method: get\n  operationId: account_me_v1_account_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trial/start\n  method: post\n  operationId: trial_start_v1_trial_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trial/redeem\n  method: post\n  operationId: trial_redeem_v1_trial_redeem_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trial/claim/start\n  method: post\n  operationId: trial_claim_start_v1_trial_claim_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trial/claim/verify\n  method: post\n  operationId: trial_claim_verify_v1_trial_claim_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/usage\n  method: get\n  operationId:\
  \ account_usage_v1_account_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing\n  method: get\n  operationId: billing_get_v1_billing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/checkout\n  method: post\n  operationId: billing_checkout_v1_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/portal\n  method: post\n  operationId: billing_portal_v1_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/stepup\n  method: post\n  operationId: billing_stepup_v1_billing_stepup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/referral\n  method: get\n  operationId: account_referral_v1_account_referral_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/broadcast-request\n  method: post\n  operationId: account_broadcast_request_v1_account_broadcast_request_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/import/x/lookup\n  method: post\n  operationId: import_x_lookup_v1_import_x_lookup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/email-preferences\n  method: get\n  operationId: get_email_preferences_v1_account_email_preferences_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/email-preferences\n  method: post\n  operationId: set_email_preferences_v1_account_email_preferences_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/shares/invites\n  method: post\n  operationId: share_invite_create_v1_shares_invites_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/shares/invites\n  method: get\n  operationId: share_invite_list_v1_shares_invites_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shares/invites/{invite_id}\n  method: delete\n  operationId: share_invite_cancel_v1_shares_invites__invite_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notices\n  method: get\n  operationId: notices_v1_notices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/questionnaire\n  method: get\n  operationId: account_questionnaire_v1_account_questionnaire_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/questionnaire\n  method: post\n  operationId: account_questionnaire_submit_v1_account_questionnaire_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/obsideo-io/agentic-access/obsideo-io-agentic-access.yml
summary_line: 26 operations · 17 acting
tags:
- Company
- Storage
- Object Storage
- S3 Compatible
- Encryption
- Backups
- Decentralized Storage
- MCP
---
