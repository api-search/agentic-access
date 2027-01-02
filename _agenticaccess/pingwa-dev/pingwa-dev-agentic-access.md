---
acting_count: 49
action_class_counts:
  acting: 49
  connected: 31
api_specs:
- filename: pingwa-dev-account-api-openapi.yml
  format: yaml
  label: Pingwa Account API
  slug: pingwa-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-account-api-openapi.yml
- filename: pingwa-dev-actions-api-openapi.yml
  format: yaml
  label: Pingwa Actions API
  slug: pingwa-dev-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-actions-api-openapi.yml
- filename: pingwa-dev-ask-api-openapi.yml
  format: yaml
  label: Pingwa Ask API
  slug: pingwa-dev-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-ask-api-openapi.yml
- filename: pingwa-dev-auth-api-openapi.yml
  format: yaml
  label: Pingwa Auth API
  slug: pingwa-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-auth-api-openapi.yml
- filename: pingwa-dev-billing-api-openapi.yml
  format: yaml
  label: Pingwa Billing API
  slug: pingwa-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-billing-api-openapi.yml
- filename: pingwa-dev-c-api-openapi.yml
  format: yaml
  label: Pingwa C API
  slug: pingwa-dev-c-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-c-api-openapi.yml
- filename: pingwa-dev-checks-api-openapi.yml
  format: yaml
  label: Pingwa Checks API
  slug: pingwa-dev-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-checks-api-openapi.yml
- filename: pingwa-dev-guests-api-openapi.yml
  format: yaml
  label: Pingwa Guests API
  slug: pingwa-dev-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-guests-api-openapi.yml
- filename: pingwa-dev-health-api-openapi.yml
  format: yaml
  label: Pingwa Health API
  slug: pingwa-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-health-api-openapi.yml
- filename: pingwa-dev-hooks-api-openapi.yml
  format: yaml
  label: Pingwa Hooks API
  slug: pingwa-dev-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-hooks-api-openapi.yml
- filename: pingwa-dev-inbox-api-openapi.yml
  format: yaml
  label: Pingwa Inbox API
  slug: pingwa-dev-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-inbox-api-openapi.yml
- filename: pingwa-dev-keys-api-openapi.yml
  format: yaml
  label: Pingwa Keys API
  slug: pingwa-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-keys-api-openapi.yml
- filename: pingwa-dev-me-api-openapi.yml
  format: yaml
  label: Pingwa Me API
  slug: pingwa-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-me-api-openapi.yml
- filename: pingwa-dev-media-api-openapi.yml
  format: yaml
  label: Pingwa Media API
  slug: pingwa-dev-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-media-api-openapi.yml
- filename: pingwa-dev-messages-api-openapi.yml
  format: yaml
  label: Pingwa Messages API
  slug: pingwa-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-messages-api-openapi.yml
- filename: pingwa-dev-notify-api-openapi.yml
  format: yaml
  label: Pingwa Notify API
  slug: pingwa-dev-notify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-notify-api-openapi.yml
- filename: pingwa-dev-oauth-api-openapi.yml
  format: yaml
  label: Pingwa OAuth API
  slug: pingwa-dev-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-oauth-api-openapi.yml
- filename: pingwa-dev-registrations-api-openapi.yml
  format: yaml
  label: Pingwa Registrations API
  slug: pingwa-dev-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-registrations-api-openapi.yml
- filename: pingwa-dev-schedules-api-openapi.yml
  format: yaml
  label: Pingwa Schedules API
  slug: pingwa-dev-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-schedules-api-openapi.yml
- filename: pingwa-dev-team-api-openapi.yml
  format: yaml
  label: Pingwa Team API
  slug: pingwa-dev-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-team-api-openapi.yml
- filename: pingwa-dev-webhooks-api-openapi.yml
  format: yaml
  label: Pingwa Webhooks API
  slug: pingwa-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 31
  safety-critical: 1
  write: 45
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Pingwa Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/keys/{key_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/packs/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/hooks/{hook_id}/test
operation_count: 80
overview: 'Pingwa exposes 80 API operations that an AI agent could call, of which 49 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read, 45 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pingwa
provider_slug: pingwa-dev
slug: pingwa-dev-agentic-access
source_filename: pingwa-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pingwa-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 80\n  by_action_class:\n    acting: 49\n    connected: 31\n  by_consequence:\n    write: 45\n    read: 31\n    safety-critical: 1\n    physical: 3\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/notify\n  method: post\n  operationId: notify_v1_notify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ask\n  method: post\n  operationId: ask_v1_ask_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inbox\n  method: get\n  operationId: inbox_v1_inbox_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages/{message_id}/reply\n  method: get\n  operationId: message_reply_v1_messages__message_id__reply_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages\n  method: get\n  operationId: messages_v1_messages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: get\n  operationId:\
  \ list_keys_v1_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: create_key_v1_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{key_id}\n  method: delete\n  operationId: revoke_key_v1_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/me\n  method: delete\n  operationId: delete_me_v1_me_delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me\n  method: patch\n  operationId: update_me_v1_me_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me\n  method: get\n  operationId: me_v1_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/numbers\n  method: get\n  operationId: account_numbers_v1_account_numbers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/switch\n  method: post\n  operationId: account_switch_v1_account_switch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team/invites\n  method: post\n  operationId: create_invite_v1_team_invites_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team\n  method: get\n  operationId: get_team_v1_team_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /v1/team/members/{member_id}\n  method: delete\n  operationId: remove_member_v1_team_members__member_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team/invites/{invite_id}\n  method: delete\n  operationId: delete_invite_v1_team_invites__invite_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team/policies\n  method: post\n  operationId: save_policy_v1_team_policies_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team/policies\n  method: get\n  operationId: list_policies_v1_team_policies_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/team/policies/{name}\n  method: delete\n  operationId: delete_policy_v1_team_policies__name__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/guests\n  method: post\n  operationId: create_guest_v1_guests_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/guests\n  method: get\n  operationId: list_guests_v1_guests_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/guests/{guest_id}\n  method: patch\n  operationId: update_guest_v1_guests__guest_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/guests/{guest_id}\n  method: delete\n  operationId: remove_guest_v1_guests__guest_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/signup\n  method: post\n  operationId: signup_v1_auth_signup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/login\n  method: post\n  operationId: login_v1_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/password\n  method: post\n  operationId: set_password_v1_auth_password_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/oauth/providers\n  method: get\n  operationId: providers_v1_auth_oauth_providers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/oauth/link-intent\n  method: post\n  operationId: link_intent_v1_auth_oauth_link_intent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/oauth/{provider}/start\n  method: get\n  operationId: start_v1_auth_oauth__provider__start_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/oauth/{provider}/callback\n  method: get\n  operationId: callback_v1_auth_oauth__provider__callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize\n  method: get\n  operationId: authorize_oauth_authorize_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize/social/{provider}\n  method: get\n  operationId: authorize_social_oauth_authorize_social__provider__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: token_oauth_token_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/authorize/direct\n  method: post\n  operationId: authorize_direct_oauth_authorize_direct_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/authorize/select\n  method: post\n  operationId: select_number_oauth_authorize_select_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /oauth/authorize/verify-complete\n  method: post\n  operationId: verify_complete_oauth_authorize_verify_complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/checkout\n  method: post\n  operationId: checkout_v1_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/packs/checkout\n  method: post\n  operationId: pack_checkout_v1_billing_packs_checkout_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/portal\n  method: post\n  operationId: portal_v1_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/registrations\n  method: post\n  operationId: create_registration_v1_registrations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n \
  \     - abnormal\n      - high-value\n    audit: required\n- path: /v1/registrations/{rid}\n  method: get\n  operationId: get_registration_v1_registrations__rid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/registrations/{rid}/claim\n  method: post\n  operationId: claim_registration_v1_registrations__rid__claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: post\n  operationId: create_webhook_v1_webhooks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: list_webhooks_v1_webhooks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{webhook_id}\n  method: delete\n  operationId: delete_webhook_v1_webhooks__webhook_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/hooks\n  method: post\n  operationId: create_hook_v1_hooks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /v1/hooks\n  method: get\n  operationId: list_hooks_v1_hooks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hooks/presets\n  method: get\n  operationId: list_presets_v1_hooks_presets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hooks/{hook_id}\n  method: patch\n  operationId: update_hook_v1_hooks__hook_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/hooks/{hook_id}\n  method: delete\n  operationId: delete_hook_v1_hooks__hook_id__delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/hooks/{hook_id}/test\n  method: post\n  operationId: send_test_v1_hooks__hook_id__test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/hooks/{hook_id}/deliveries\n  method: get\n  operationId: list_deliveries_v1_hooks__hook_id__deliveries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/actions\n  method: post\n \
  \ operationId: create_action_v1_actions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/actions\n  method: get\n  operationId: list_actions_v1_actions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/actions/runs\n  method: get\n  operationId: list_action_runs_v1_actions_runs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/actions/pause\n  method: post\n  operationId: pause_actions_v1_actions_pause_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/actions/resume\n  method: post\n  operationId: resume_actions_v1_actions_resume_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/actions/{action_id}\n  method: patch\n  operationId: update_action_v1_actions__action_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/actions/{action_id}\n  method: delete\n  operationId: delete_action_v1_actions__action_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/actions/{action_id}/rotate-secret\n  method: post\n  operationId: rotate_action_secret_v1_actions__action_id__rotate_secret_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/actions/events\n  method: get\n  operationId: action_events_poll_v1_actions_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/actions/events/{run_id}/result\n  method: post\n\
  \  operationId: action_event_result_v1_actions_events__run_id__result_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules\n  method: post\n  operationId: create_schedule_v1_schedules_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules\n  method: get\n  operationId: list_schedules_v1_schedules_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schedules/{schedule_id}\n  method: patch\n\
  \  operationId: update_schedule_v1_schedules__schedule_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules/{schedule_id}\n  method: delete\n  operationId: delete_schedule_v1_schedules__schedule_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checks\n  method: post\n  operationId: create_check_v1_checks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checks\n  method: get\n  operationId: list_checks_v1_checks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checks/{check_id}\n  method: patch\n  operationId: update_check_v1_checks__check_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checks/{check_id}\n  method: delete\n  operationId: delete_check_v1_checks__check_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /c/{token}\n  method: head\n  operationId: ping_check_c__token__head\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /c/{token}\n  method: post\n  operationId: ping_check_c__token__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /c/{token}\n  method: get\n  operationId: ping_check_c__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /c/{token}/fail\n  method: head\n  operationId: fail_check_c__token__fail_head\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /c/{token}/fail\n  method: post\n  operationId: fail_check_c__token__fail_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /c/{token}/fail\n  method: get\n  operationId: fail_check_c__token__fail_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/media/{message_id}\n  method: get\n  operationId: get_media_v1_media__message_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: head\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pingwa-dev/agentic-access/pingwa-dev-agentic-access.yml
summary_line: 80 operations · 49 acting · 1 human-in-the-loop
tags:
- Company
- WhatsApp
- Alerts
- Integration
- OpenAPI
---
