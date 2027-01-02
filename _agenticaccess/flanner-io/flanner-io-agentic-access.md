---
acting_count: 29
action_class_counts:
  acting: 29
  connected: 15
api_specs:
- filename: flanner-io-audit-api-openapi.yml
  format: yaml
  label: Flanner Audit API
  slug: flanner-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-audit-api-openapi.yml
- filename: flanner-io-auth-api-openapi.yml
  format: yaml
  label: Flanner Auth API
  slug: flanner-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-auth-api-openapi.yml
- filename: flanner-io-billing-api-openapi.yml
  format: yaml
  label: Flanner Billing API
  slug: flanner-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-billing-api-openapi.yml
- filename: flanner-io-devices-api-openapi.yml
  format: yaml
  label: Flanner Devices API
  slug: flanner-io-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-devices-api-openapi.yml
- filename: flanner-io-entitlements-api-openapi.yml
  format: yaml
  label: Flanner Entitlements API
  slug: flanner-io-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-entitlements-api-openapi.yml
- filename: flanner-io-flanner-control-plane-api-openapi.yml
  format: yaml
  label: Flanner Flanner Control Plane API
  slug: flanner-io-flanner-control-plane-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-flanner-control-plane-api-openapi.yml
- filename: flanner-io-health-api-openapi.yml
  format: yaml
  label: Flanner Health API
  slug: flanner-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-health-api-openapi.yml
- filename: flanner-io-invitations-api-openapi.yml
  format: yaml
  label: Flanner Invitations API
  slug: flanner-io-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-invitations-api-openapi.yml
- filename: flanner-io-members-api-openapi.yml
  format: yaml
  label: Flanner Members API
  slug: flanner-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-members-api-openapi.yml
- filename: flanner-io-privacy-api-openapi.yml
  format: yaml
  label: Flanner Privacy API
  slug: flanner-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-privacy-api-openapi.yml
- filename: flanner-io-relay-api-openapi.yml
  format: yaml
  label: Flanner Relay API
  slug: flanner-io-relay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-relay-api-openapi.yml
- filename: flanner-io-sign-in-api-openapi.yml
  format: yaml
  label: Flanner Sign In API
  slug: flanner-io-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-sign-in-api-openapi.yml
- filename: flanner-io-sign-out-api-openapi.yml
  format: yaml
  label: Flanner Sign Out API
  slug: flanner-io-sign-out-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-sign-out-api-openapi.yml
- filename: flanner-io-workspaces-api-openapi.yml
  format: yaml
  label: Flanner Workspaces API
  slug: flanner-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-workspaces-api-openapi.yml
- filename: flanner-io-signup-api-openapi.yml
  format: yaml
  label: Flanner Signup API
  slug: flanner-io-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-signup-api-openapi.yml
consequence_counts:
  physical: 1
  read: 15
  safety-critical: 2
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Flanner Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /devices/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/devices/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
operation_count: 44
overview: 'Flanner exposes 44 API operations that an AI agent could call, of which 29 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 26 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Flanner
provider_slug: flanner-io
slug: flanner-io-agentic-access
source_filename: flanner-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/flanner-io-control-plane-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    acting: 29\n    connected: 15\n  by_consequence:\n    write: 26\n    read: 15\n    safety-critical: 2\n    physical: 1\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/invitations/accept\n  method: post\n  operationId: accept_v1_invitations_accept_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/devices/enroll\n  method:\
  \ post\n  operationId: enroll_v1_devices_enroll_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/entitlements\n  method: post\n  operationId: refresh_v1_entitlements_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/devices/codes\n  method: post\n  operationId: mint_code_v1_devices_codes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/devices/list\n  method: post\n  operationId: list_own_devices_v1_devices_list_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/devices/keyring\n  method: post\n  operationId: keyring_v1_devices_keyring_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/devices/revoke\n  method: post\n  operationId: revoke_v1_devices_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n\
  \    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/auth/link\n  method: post\n  operationId: request_link_v1_auth_link_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/sign-up\n  method: post\n  operationId: sign_up_v1_auth_sign_up_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/redeem\n  method: post\n  operationId: redeem_v1_auth_redeem_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/relay/access\n  method: post\n  operationId: relay_access_v1_relay_access_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/webhook\n  method: post\n  operationId: named_v1_billing_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/webhook/paystack\n  method: post\n  operationId: named_v1_billing_webhook_paystack_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/checkout\n  method: post\n  operationId: billing_checkout_v1_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/status\n  method: post\n  operationId: billing_status_v1_billing_status_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members/invite\n  method: post\n  operationId: invite_v1_members_invite_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members/list\n  method: post\n  operationId: list_org_members_v1_members_list_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/remove\n  method: post\n  operationId: remove_v1_members_remove_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /sign-in\n  method: get\n  operationId: sign_in_page_sign_in_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sign-in\n  method: post\n  operationId: sign_in_sign_in_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/{token}\n  method: get\n  operationId: redeem_auth__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sign-up\n  method: get\n  operationId: sign_up_page_sign_up_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sign-up\n  method: post\n  operationId: sign_up_request_sign_up_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sign-up/team\n  method: post\n  operationId: sign_up_complete_sign_up_team_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sign-out\n  method: post\n  operationId: sign_out_sign_out_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: overview__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /members\n  method: get\n  operationId: members_page_members_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /members/invite\n  method: post\n  operationId: invite_members_invite_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /members/resend\n  method: post\n  operationId: resend_members_resend_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /members/remove\n  method: post\n  operationId: remove_members_remove_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices\n  method: get\n  operationId: devices_page_devices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/revoke\n  method: post\n  operationId: revoke_devices_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /devices/add\n  method: post\n  operationId: add_device_devices_add_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces\n  method: get\n  operationId: workspaces_page_workspaces_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/grant\n  method: post\n  operationId: grant_workspaces_grant_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/create\n  method: post\n  operationId: create_workspace_workspaces_create_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing\n  method: get\n  operationId: billing_page_billing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/subscribe\n  method: post\n  operationId: subscribe_billing_subscribe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/portal\n  method: post\n  operationId: portal_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/done\n  method: get\n  operationId: billing_done_billing_done_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/cancelled\n  method: get\n  operationId: billing_cancelled_billing_cancelled_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /audit\n  method: get\n  operationId: audit_page_audit_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /privacy\n  method: get\n  operationId: privacy_privacy_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/flanner-io/agentic-access/flanner-io-agentic-access.yml
summary_line: 44 operations · 29 acting · 2 human-in-the-loop
tags:
- Company
- AI Agents
- MCP
- Developer Tools
- Command Line Interface
- Open Source
- Claude Code
- Codex
- Plan Management
---
