---
acting_count: 77
action_class_counts:
  acting: 77
  connected: 39
api_specs:
- filename: elaan-io-api-keys-api-openapi.yml
  format: yaml
  label: Elaan API Keys API
  slug: elaan-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-api-keys-api-openapi.yml
- filename: elaan-io-auth-api-openapi.yml
  format: yaml
  label: Elaan Auth API
  slug: elaan-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-auth-api-openapi.yml
- filename: elaan-io-billing-api-openapi.yml
  format: yaml
  label: Elaan Billing API
  slug: elaan-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-billing-api-openapi.yml
- filename: elaan-io-brandings-api-openapi.yml
  format: yaml
  label: Elaan Brandings API
  slug: elaan-io-brandings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-brandings-api-openapi.yml
- filename: elaan-io-contacts-api-openapi.yml
  format: yaml
  label: Elaan Contacts API
  slug: elaan-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-contacts-api-openapi.yml
- filename: elaan-io-email-templates-api-openapi.yml
  format: yaml
  label: Elaan Email Templates API
  slug: elaan-io-email-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-email-templates-api-openapi.yml
- filename: elaan-io-email-transport-api-openapi.yml
  format: yaml
  label: Elaan Email Transport API
  slug: elaan-io-email-transport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-email-transport-api-openapi.yml
- filename: elaan-io-health-api-openapi.yml
  format: yaml
  label: Elaan Health API
  slug: elaan-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-health-api-openapi.yml
- filename: elaan-io-inbox-templates-api-openapi.yml
  format: yaml
  label: Elaan Inbox Templates API
  slug: elaan-io-inbox-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-inbox-templates-api-openapi.yml
- filename: elaan-io-meta-api-openapi.yml
  format: yaml
  label: Elaan Meta API
  slug: elaan-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-meta-api-openapi.yml
- filename: elaan-io-notification-types-api-openapi.yml
  format: yaml
  label: Elaan Notification Types API
  slug: elaan-io-notification-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-notification-types-api-openapi.yml
- filename: elaan-io-notifications-api-openapi.yml
  format: yaml
  label: Elaan Notifications API
  slug: elaan-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-notifications-api-openapi.yml
- filename: elaan-io-push-templates-api-openapi.yml
  format: yaml
  label: Elaan Push Templates API
  slug: elaan-io-push-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-push-templates-api-openapi.yml
- filename: elaan-io-push-transport-api-openapi.yml
  format: yaml
  label: Elaan Push Transport API
  slug: elaan-io-push-transport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-push-transport-api-openapi.yml
- filename: elaan-io-sender-domains-api-openapi.yml
  format: yaml
  label: Elaan Sender Domains API
  slug: elaan-io-sender-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-sender-domains-api-openapi.yml
- filename: elaan-io-web-push-api-openapi.yml
  format: yaml
  label: Elaan Web Push API
  slug: elaan-io-web-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-web-push-api-openapi.yml
- filename: elaan-io-web-push-templates-api-openapi.yml
  format: yaml
  label: Elaan Web Push Templates API
  slug: elaan-io-web-push-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-web-push-templates-api-openapi.yml
- filename: elaan-io-webhooks-api-openapi.yml
  format: yaml
  label: Elaan Webhooks API
  slug: elaan-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 39
  safety-critical: 4
  write: 71
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Elaan Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/api-keys/{api_key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/auth/password-reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/auth/password-reset/confirm
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/auth/tenants/{tenant_id}/invitations/{invitation_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/email-transport/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/push-transport/{provider}/test
operation_count: 116
overview: 'Elaan exposes 116 API operations that an AI agent could call, of which 77 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 39 read, 71 write, 2 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Elaan
provider_slug: elaan-io
slug: elaan-io-agentic-access
source_filename: elaan-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/elaan-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 116\n  by_action_class:\n    connected: 39\n    acting: 77\n  by_consequence:\n    read: 39\n    write: 71\n    safety-critical: 4\n    physical: 2\n  human_in_the_loop_required: 4\noperations:\n- path: /health\n  method: get\n  operationId: root_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: get\n  operationId: list_api_keys_v1_api_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/api-keys\n  method: post\n  operationId: issue_api_key_v1_api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys/{api_key_id}\n  method: delete\n  operationId: revoke_api_key_v1_api_keys__api_key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/auth/invitations/{token}\n  method: get\n  operationId: preview_invitation_v1_auth_invitations__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/invitations/{token}/accept\n  method: post\n  operationId: accept_invitation_as_new_user_v1_auth_invitations__token__accept_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/invitations/{token}/accept-existing\n  method: post\n  operationId: accept_invitation_as_existing_user_v1_auth_invitations__token__accept_existing_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/login\n  method: post\n  operationId: login_v1_auth_login_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/password-reset\n  method: post\n  operationId: request_password_reset_v1_auth_password_reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/auth/password-reset/confirm\n  method: post\n  operationId: confirm_password_reset_v1_auth_password_reset_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n   \
  \   exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/auth/password-reset/{token}\n  method: get\n  operationId: check_password_reset_token_v1_auth_password_reset__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/register\n  method: post\n  operationId: register_v1_auth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/resend-verification\n  method: post\n  operationId: resend_verification_v1_auth_resend_verification_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/session\n  method: post\n  operationId: start_session_v1_auth_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/tenants\n  method: get\n  operationId: list_tenants_v1_auth_tenants_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/tenants\n  method: post\n  operationId: create_tenant_v1_auth_tenants_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/tenants/{tenant_id}\n  method: patch\n  operationId: rename_tenant_v1_auth_tenants__tenant_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/tenants/{tenant_id}/archive\n  method: post\n  operationId: archive_tenant_v1_auth_tenants__tenant_id__archive_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/tenants/{tenant_id}/data-requests\n\
  \  method: post\n  operationId: submit_data_request_v1_auth_tenants__tenant_id__data_requests_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/tenants/{tenant_id}/invitations\n  method: get\n  operationId: list_invitations_v1_auth_tenants__tenant_id__invitations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/tenants/{tenant_id}/invitations\n  method: post\n  operationId: invite_member_v1_auth_tenants__tenant_id__invitations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/tenants/{tenant_id}/invitations/{invitation_id}\n  method: delete\n  operationId: revoke_invitation_v1_auth_tenants__tenant_id__invitations__invitation_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/auth/tenants/{tenant_id}/members\n  method: get\n  operationId: list_members_v1_auth_tenants__tenant_id__members_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/tenants/{tenant_id}/members/{user_id}\n  method: delete\n  operationId: remove_member_v1_auth_tenants__tenant_id__members__user_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/tenants/{tenant_id}/members/{user_id}\n  method: patch\n  operationId: change_member_role_v1_auth_tenants__tenant_id__members__user_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/tenants/{tenant_id}/unarchive\n  method: post\n  operationId: unarchive_tenant_v1_auth_tenants__tenant_id__unarchive_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/verify-email\n  method: post\n  operationId: verify_email_v1_auth_verify_email_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing\n  method: get\n  operationId: get_billing_overview_v1_billing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/change-plan\n  method: post\n  operationId: change_plan_v1_billing_change_plan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/change-plan/preview\n  method: post\n  operationId: preview_plan_change_v1_billing_change_plan_preview_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/portal\n  method: post\n  operationId: create_portal_session_v1_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brandings\n  method: get\n  operationId: list_brandings_v1_brandings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/brandings\n  method: post\n  operationId: create_branding_v1_brandings_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brandings/{key}\n  method: delete\n  operationId: delete_branding_v1_brandings__key__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brandings/{key}\n  method: get\n  operationId: get_branding_v1_brandings__key__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/brandings/{key}/sender\n  method: put\n  operationId: set_branding_sender_v1_brandings__key__sender_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brandings/{key}/values\n  method: put\n  operationId: set_branding_values_v1_brandings__key__values_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts\n  method: get\n  operationId: list_contacts_v1_contacts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/contacts\n  method: post\n  operationId: create_contact_v1_contacts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/bulk\n  method: post\n  operationId: import_contacts_v1_contacts_bulk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/tokens\n  method: post\n  operationId: issue_contact_token_v1_contacts_tokens_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}\n  method: delete\n  operationId: delete_contact_v1_contacts__contact_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}\n  method: get\n  operationId: get_contact_v1_contacts__contact_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{contact_id}\n  method: put\n  operationId: update_contact_v1_contacts__contact_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/attributes/{key}\n  method: delete\n  operationId: remove_attribute_v1_contacts__contact_id__attributes__key__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/attributes/{key}\n  method: put\n  operationId: set_attribute_v1_contacts__contact_id__attributes__key__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/contacts/{contact_id}/emails\n  method: delete\n  operationId: remove_email_v1_contacts__contact_id__emails_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/emails\n  method: post\n  operationId: add_email_v1_contacts__contact_id__emails_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/language\n  method: put\n  operationId: set_language_v1_contacts__contact_id__language_put\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/notifications\n  method: get\n  operationId: list_notifications_v1_contacts__contact_id__notifications_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{contact_id}/notifications/read-all\n  method: post\n  operationId: mark_all_read_v1_contacts__contact_id__notifications_read_all_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/notifications/unread-count\n\
  \  method: get\n  operationId: unread_count_v1_contacts__contact_id__notifications_unread_count_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{contact_id}/notifications/{notification_id}\n  method: delete\n  operationId: delete_notification_v1_contacts__contact_id__notifications__notification_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/notifications/{notification_id}/read\n  method: post\n  operationId: mark_read_v1_contacts__contact_id__notifications__notification_id__read_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/notifications/{notification_id}/unread\n  method: post\n  operationId: mark_unread_v1_contacts__contact_id__notifications__notification_id__unread_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/phones\n  method: delete\n  operationId: remove_phone_v1_contacts__contact_id__phones_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/phones\n  method: post\n  operationId: add_phone_v1_contacts__contact_id__phones_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/preferences\n  method: get\n  operationId: get_contact_preferences_v1_contacts__contact_id__preferences_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{contact_id}/preferences\n  method: put\n  operationId: set_preference_v1_contacts__contact_id__preferences_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/preferences/{notification_type_key}/{channel}\n  method: delete\n  operationId: clear_preference_v1_contacts__contact_id__preferences__notification_type_key___channel__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/push-subscriptions\n  method: delete\n  operationId: remove_push_subscription_v1_contacts__contact_id__push_subscriptions_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/push-subscriptions\n  method: post\n  operationId: add_push_subscription_v1_contacts__contact_id__push_subscriptions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/stream\n  method: get\n  operationId: stream_notifications_v1_contacts__contact_id__stream_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deliveries\n  method: get\n  operationId: list_deliveries_v1_deliveries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/deliveries/{channel}/{delivery_id}\n  method: get\n  operationId: get_delivery_v1_deliveries__channel___delivery_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-templates\n  method: get\n  operationId: list_email_templates_v1_email_templates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-templates\n  method: post\n  operationId: create_email_template_v1_email_templates_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email-templates/affected-by/{notification_type_key}\n  method: get\n  operationId:\
  \ list_affected_templates_v1_email_templates_affected_by__notification_type_key__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-templates/render\n  method: post\n  operationId: render_email_v1_email_templates_render_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email-templates/{template_id}\n  method: delete\n  operationId: delete_email_template_v1_email_templates__template_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /v1/email-templates/{template_id}\n  method: get\n  operationId: get_email_template_v1_email_templates__template_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-templates/{template_id}\n  method: put\n  operationId: update_email_template_v1_email_templates__template_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email-transport\n  method: delete\n  operationId: delete_email_transport_v1_email_transport_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email-transport\n  method: get\n  operationId: get_email_transport_v1_email_transport_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-transport\n  method: put\n  operationId: put_email_transport_v1_email_transport_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email-transport/test\n  method: post\n  operationId: send_test_email_v1_email_transport_test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/erasures\n  method: post\n  operationId: erase_recipient_v1_erasures_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inbox-templates\n  method: get\n  operationId: list_inbox_templates_v1_inbox_templates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inbox-templates\n  method: post\n  operationId: create_inbox_template_v1_inbox_templates_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inbox-templates/{template_id}\n  method: delete\n  operationId: delete_inbox_template_v1_inbox_templates__template_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inbox-templates/{template_id}\n  method: get\n  operationId: get_inbox_template_v1_inbox_templates__template_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inbox-templates/{template_id}\n  method: put\n  operationId: update_inbox_template_v1_inbox_templates__template_id__put\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/meta\n  method: get\n  operationId: meta_v1_meta_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notification-types\n  method: get\n  operationId: list_notification_types_v1_notification_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notification-types\n  method: post\n  operationId: create_notification_type_v1_notification_types_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notification-types/{key}\n  method: delete\n  operationId: delete_notification_type_v1_notification_types__key__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notification-types/{key}\n  method: get\n  operationId: get_notification_type_v1_notification_types__key__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notification-types/{key}/channel-defaults\n  method: patch\n  operationId: update_channel_defaults_v1_notification_types__key__channel_defaults_patch\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notification-types/{key}/opt-out-policy\n  method: patch\n  operationId: set_opt_out_policy_v1_notification_types__key__opt_out_policy_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notification-types/{key}/restore\n  method: post\n  operationId: restore_notification_type_v1_notification_types__key__restore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notification-types/{key}/variables\n  method: put\n  operationId: set_variables_v1_notification_types__key__variables_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notifications\n  method: post\n  operationId: trigger_notification_v1_notifications_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (39 KB total) ---\n# Full source: https://artifacts.apis.io/elaan-io/agentic-access/elaan-io-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/elaan-io/agentic-access/elaan-io-agentic-access.yml
summary_line: 116 operations · 77 acting · 4 human-in-the-loop
tags:
- Company
- Notification
- In-App Inbox
- Email
- Push Notifications
- Messaging
- Real-Time
- Server-Sent Events
- Multi-Tenant
- Self-Hosted
- MCP
---
