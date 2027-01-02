---
acting_count: 112
action_class_counts:
  acting: 112
  connected: 65
api_specs:
- filename: bind-co-contacts-api-openapi.yml
  format: yaml
  label: bind.co Contacts API
  slug: bind-co-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-contacts-api-openapi.yml
- filename: bind-co-drafts-api-openapi.yml
  format: yaml
  label: bind.co Drafts API
  slug: bind-co-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-drafts-api-openapi.yml
- filename: bind-co-emails-api-openapi.yml
  format: yaml
  label: bind.co Emails API
  slug: bind-co-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-emails-api-openapi.yml
- filename: bind-co-oauth2-api-openapi.yml
  format: yaml
  label: bind.co O Auth2 API
  slug: bind-co-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-oauth2-api-openapi.yml
- filename: bind-co-oauth2-client-webhook-management-developer-api-openapi.yml
  format: yaml
  label: bind.co OAuth2 Client Webhook Management (Developer) API
  slug: bind-co-oauth2-client-webhook-management-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-oauth2-client-webhook-management-developer-api-openapi.yml
- filename: bind-co-operations-catalogue-api-openapi.yml
  format: yaml
  label: bind.co Operations Catalogue API
  slug: bind-co-operations-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-catalogue-api-openapi.yml
- filename: bind-co-operations-cra-eligible-expenses-api-openapi.yml
  format: yaml
  label: bind.co Operations:cra Eligible Expenses API
  slug: bind-co-operations-cra-eligible-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-cra-eligible-expenses-api-openapi.yml
- filename: bind-co-operations-expenses-api-openapi.yml
  format: yaml
  label: bind.co Operations:expenses API
  slug: bind-co-operations-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-expenses-api-openapi.yml
- filename: bind-co-operations-payroll-operations-api-openapi.yml
  format: yaml
  label: bind.co Operations:payroll Operations API
  slug: bind-co-operations-payroll-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-payroll-operations-api-openapi.yml
- filename: bind-co-operations-to-dos-api-openapi.yml
  format: yaml
  label: bind.co Operations:to Dos API
  slug: bind-co-operations-to-dos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-to-dos-api-openapi.yml
- filename: bind-co-profile-api-openapi.yml
  format: yaml
  label: bind.co Profile API
  slug: bind-co-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-profile-api-openapi.yml
consequence_counts:
  physical: 2
  read: 65
  safety-critical: 11
  write: 99
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 11
kind: agentic-access
layout: agentic-access
method: generated
name: bind.co Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /contacts/{contact_id}/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth2/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /operations/cra-eligible-expenses/{operation_id}/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /operations/expenses/{operation_id}/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /operations/payroll-operations/{operation_id}/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /operations/to-dos/v19/{operation_id}/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /operations/to-dos/{operation_id}/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /profile/company-profile/{company_id}/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /profile/user-profile/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /roles/{role_id}/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /webhook-endpoints/{public_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /drafts/{draft_id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhook-endpoints/{public_id}/test
operation_count: 177
overview: 'bind.co exposes 177 API operations that an AI agent could call, of which 112 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 65 read, 99 write, 2 physical, and 11 safety-critical.


  11 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: bind.co
provider_slug: bind-co
slug: bind-co-agentic-access
source_filename: bind-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/bind-co-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 177\n  by_action_class:\n    connected: 65\n    acting: 112\n  by_consequence:\n    read: 65\n    write: 99\n    safety-critical: 11\n    physical: 2\n  human_in_the_loop_required: 11\noperations:\n- path: /oauth2/clients/me\n  method: get\n  operationId: get_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth2/token\n  method: post\n  operationId: oauth2_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth2/revoke\n  method: post\n  operationId: oauth2_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /oauth2/introspect\n  method: post\n  operationId: oauth2_introspect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth2/authorize/preflight\n  method: get\n  operationId: oauth2_authorize_preflight\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth2/authorize\n  method: get\n  operationId: oauth2_authorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: oauth_authorization_server_metadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-endpoints\n  method: post\n  operationId: create_webhook_endpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-endpoints\n\
  \  method: get\n  operationId: list_webhook_endpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-endpoints/{public_id}\n  method: get\n  operationId: get_webhook_endpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-endpoints/{public_id}\n  method: patch\n  operationId: update_webhook_endpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-endpoints/{public_id}\n  method: delete\n  operationId: delete_webhook_endpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /webhook-endpoints/{public_id}/rotate-secret\n  method: post\n  operationId: rotate_webhook_endpoint_secret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-endpoints/{public_id}/test\n  method: post\n  operationId: test_webhook_endpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /webhook-deliveries\n  method: get\n  operationId: list_webhook_deliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-deliveries/{public_id}\n  method: get\n  operationId: get_webhook_delivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-deliveries/{public_id}/redeliver\n  method: post\n  operationId: redeliver_webhook_delivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-events\n  method: get\n  operationId: list_webhook_events\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-events/{public_id}\n  method: get\n  operationId: get_webhook_event\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-events/{public_id}/redeliver\n  method: post\n  operationId: redeliver_webhook_event\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile/user\n  method: get\n  operationId: user_get_one\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profile/user\n  method: patch\n\
  \  operationId: user_edit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - profile:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile/user-profile\n  method: get\n  operationId: user_profile_get_one\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profile/user-profile\n  method: patch\n  operationId: user_profile_edit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - profile:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile/user-profile/confirm\n\
  \  method: post\n  operationId: user_profile_confirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - profile:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile/user-profile/reset\n  method: post\n  operationId: user_profile_reset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - profile:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /profile/user-profile/suggestions\n  method: get\n  operationId: user_profile_suggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n\
  \    - profile:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profile/company/search\n  method: post\n  operationId: company_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profile/company/{company_id}\n  method: get\n  operationId: company_get_one\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profile/company/{company_id}\n  method: patch\n  operationId: company_edit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - profile:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile/company-profile/{company_id}\n\
  \  method: get\n  operationId: company_profile_get_one\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profile/company-profile/{company_id}\n  method: patch\n  operationId: company_profile_edit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - profile:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile/company-profile/{company_id}/confirm\n  method: post\n  operationId: company_profile_confirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - profile:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /profile/company-profile/{company_id}/reset\n  method: post\n  operationId: company_profile_reset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - profile:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /profile/company-profile/{company_id}/suggestions\n  method: get\n  operationId: company_profile_suggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts\n  method: get\n  operationId: list_contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts\n  method: post\n  operationId: contact_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/search\n  method: post\n  operationId: search_contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{contact_id}\n  method: get\n  operationId: contact_get_one\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{contact_id}\n  method: patch\n  operationId:\
  \ contact_edit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{contact_id}/primary-email\n  method: post\n  operationId: contact_set_primary_email\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{contact_id}/email-addresses/{email_address}/company\n  method: post\n  operationId: contact_set_address_company\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{contact_id}/confirm\n  method: post\n  operationId: contact_confirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{contact_id}/reject\n  method: post\n  operationId: contact_reject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{contact_id}/restore\n\
  \  method: post\n  operationId: contact_restore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{contact_id}/merge\n  method: post\n  operationId: contact_merge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{contact_id}/unmerge\n  method: post\n  operationId: contact_unmerge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{contact_id}/suggestions\n  method: get\n  operationId: contact_suggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{contact_id}/reset\n  method: post\n  operationId: contact_reset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /roles\n  method: get\n  operationId: list_roles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - contacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /roles\n  method: post\n  operationId: role_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /roles/search\n  method: post\n  operationId: search_roles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /roles/families\n  method: get\n  operationId: role_families_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /roles/{role_id}\n  method:\
  \ get\n  operationId: role_get_one\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /roles/{role_id}\n  method: patch\n  operationId: role_edit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /roles/{role_id}/confirm\n  method: post\n  operationId: role_confirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /roles/{role_id}/reject\n\
  \  method: post\n  operationId: role_reject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /roles/{role_id}/restore\n  method: post\n  operationId: role_restore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /roles/{role_id}/suggestions\n  method: get\n  operationId: role_suggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /roles/{role_id}/reset\n  method: post\n  operationId: role_reset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /drafts\n  method: get\n  operationId: list_drafts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - drafts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drafts/count\n  method: get\n  operationId: count_drafts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - drafts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drafts/{draft_id}\n  method: patch\n  operationId: update_draft\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - drafts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts/{draft_id}\n  method: get\n  operationId: get_draft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - drafts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drafts/{draft_id}/later\n  method: post\n  operationId: move_draft_to_later\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - drafts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts/{draft_id}/reject\n  method: post\n  operationId: reject_draft\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - drafts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts/{draft_id}/save\n  method: post\n  operationId: save_draft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - drafts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts/{draft_id}/send\n  method: post\n  operationId: send_draft\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - drafts:send\n    - drafts:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts/goals\n  method: get\n  operationId: list_draft_goals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - drafts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drafts/goals\n  method: post\n  operationId: create_draft_goal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - drafts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts/goals/{goal_id}\n  method: patch\n  operationId: update_draft_goal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - drafts:write\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts/goals/{goal_id}\n  method: delete\n  operationId: delete_draft_goal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - drafts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts/goals/{goal_id}\n  method: get\n  operationId: draft_goal_get_one\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - drafts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drafts/goals/available-roles\n  method: get\n  operationId: list_goal_available_roles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - drafts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emails/{email_id}/web-link\n  method: get\n  operationId: get_email_web_link\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /operations\n  method: get\n  operationId: list_operations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /operations/{operation_type}/schema\n  method: get\n  operationId: get_operation_schema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /operations/cra-eligible-expenses/search\n  method: post\n  operationId: cra_eligible_expenses_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - operations:cra_eligible_expenses:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /operations/cra-eligible-expenses/{operation_id}\n  method: get\n  operationId: cra_eligible_expenses_get_one\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - operations:cra_eligible_expenses:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /operations/cra-eligible-expenses/{operation_id}\n  method: patch\n  operationId: cra_eligible_expenses_edit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - operations:cra_eligible_expenses:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /operations/cra-eligible-expenses/{operation_id}\n  method: delete\n  operationId: cra_eligible_expenses_delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - operations:cra_eligible_expenses:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /operations/cra-eligible-expenses\n  method: post\n  operationId: cra_eligible_expenses_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - operations:cra_eligible_expenses:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /operations/cra-eligible-expenses/{operation_id}/confirm\n  method: post\n  operationId: cra_eligible_expenses_confirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  scope:\n    - operations:cra_eligible_expenses:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /operations/cra-eligible-expenses/{operation_id}/reject\n  method: post\n  operationId: cra_eligible_expenses_reject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - operations:cra_eligible_expenses:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /operations/cra-eligible-expenses/{operation_id}/restore\n  method: post\n  operationId: cra_eligible_expenses_restore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - operations:cra_eligible_expenses:write\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /operations/cra-eligible-expenses/{operation_id}/reset\n  method: post\n  operationId: cra_eligible_expenses_reset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - operations:cra_eligible_expenses:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /operations/cra-eligible-expenses/{operation_id}/merge\n  method: post\n  operationId: cra_eligible_expenses_merge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - operations:cra_eligible_expenses:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /operations/cra-eligible-expenses/{operation_id}/unmerge\n  method: post\n  operationId: cra_eligible_expenses_unmerge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - operations:cra_eligible_expenses:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /operations/cra-eligible-expenses/{operation_id}/chaser\n  method: get\n  operationId: cra_eligible_expenses_chaser_view\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - operations:cra_eligible_expenses:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /operations/cra-eligible-expenses/chaser/self-help\n  method: get\n  operationId:\
  \ cra_eligible_expenses_self_help_queue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - operations:cra_eligible_expenses:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /operations/cra-eligible-expenses/chaser/owner-escalation\n  method: get\n  operationId: cra_eligible_expenses_owner_escalation_queue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - operations:cra_eligible_expenses:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /operations/cra-eligible-expenses/chaser/outreach-approval\n  method: get\n  operationId: cra_eligible_expenses_outreach_approval_queue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - drafts:read\n    - operations:cra_eligible_expenses:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /operations/cra-eligible-expenses/{operation_id}/chaser/self-help/confirm\n\
  \  method: post\n  operationId: cra_eligible_expenses_self_help_confirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - operations:cra_eligible_expenses:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /operations/cra-eligible-expenses/{operation_id}/chaser/self-help/reject\n  method: post\n  operationId: cra_eligible_expenses_self_help_reject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - operations:cra_eligible_expenses:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /operations/cra-eligible-expenses/{operation_id}/chaser/owner-escalation/dismiss\n  method: post\n\
  \  operationId: cra_eligible_expenses_owner_escalation_dismiss\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - operations:cra_eligible_expenses:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /operations/cra-eligible-expenses/{operation_id}/chaser/outreach-approval/confirm\n  method: post\n  operationId: cra_eligible_expenses_outreach_approval_confirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - drafts:write\n    - operations:cra_eligible_expenses:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (62 KB total) ---\n# Full source: https://artifacts.apis.io/bind-co/agentic-access/bind-co-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/bind-co/agentic-access/bind-co-agentic-access.yml
summary_line: 177 operations · 112 acting · 11 human-in-the-loop
tags:
- Company
- Email
- Inbox
- Gmail
- Outlook
- Contacts
- Consent
- OAuth
- Webhook
- AI Agents
---
