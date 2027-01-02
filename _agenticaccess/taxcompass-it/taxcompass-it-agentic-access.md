---
acting_count: 46
action_class_counts:
  acting: 46
  connected: 38
api_specs:
- filename: taxcompass-it-account-api-openapi.yml
  format: yaml
  label: TaxCompass Account API
  slug: taxcompass-it-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-account-api-openapi.yml
- filename: taxcompass-it-autopilot-api-openapi.yml
  format: yaml
  label: TaxCompass Autopilot API
  slug: taxcompass-it-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-autopilot-api-openapi.yml
- filename: taxcompass-it-calculate-api-openapi.yml
  format: yaml
  label: TaxCompass Calculate API
  slug: taxcompass-it-calculate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-calculate-api-openapi.yml
- filename: taxcompass-it-chat-api-openapi.yml
  format: yaml
  label: TaxCompass Chat API
  slug: taxcompass-it-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-chat-api-openapi.yml
- filename: taxcompass-it-conversations-api-openapi.yml
  format: yaml
  label: TaxCompass Conversations API
  slug: taxcompass-it-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-conversations-api-openapi.yml
- filename: taxcompass-it-directory-api-openapi.yml
  format: yaml
  label: TaxCompass Directory API
  slug: taxcompass-it-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-directory-api-openapi.yml
- filename: taxcompass-it-meta-api-openapi.yml
  format: yaml
  label: TaxCompass Meta API
  slug: taxcompass-it-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-meta-api-openapi.yml
- filename: taxcompass-it-plan-api-openapi.yml
  format: yaml
  label: TaxCompass Plan API
  slug: taxcompass-it-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-plan-api-openapi.yml
- filename: taxcompass-it-posthog-proxy-api-openapi.yml
  format: yaml
  label: TaxCompass Posthog Proxy API
  slug: taxcompass-it-posthog-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-posthog-proxy-api-openapi.yml
- filename: taxcompass-it-setup-with-us-api-openapi.yml
  format: yaml
  label: TaxCompass Setup With Us API
  slug: taxcompass-it-setup-with-us-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-setup-with-us-api-openapi.yml
- filename: taxcompass-it-source-api-openapi.yml
  format: yaml
  label: TaxCompass Source API
  slug: taxcompass-it-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-source-api-openapi.yml
- filename: taxcompass-it-sources-api-openapi.yml
  format: yaml
  label: TaxCompass Sources API
  slug: taxcompass-it-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-sources-api-openapi.yml
- filename: taxcompass-it-waitlist-api-openapi.yml
  format: yaml
  label: TaxCompass Waitlist API
  slug: taxcompass-it-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-waitlist-api-openapi.yml
consequence_counts:
  physical: 7
  read: 38
  write: 39
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TaxCompass Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/autopilot/import
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/autopilot/invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/autopilot/invoices/{invoice_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/autopilot/invoices/{invoice_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/autopilot/invoices/{invoice_id}/credit-note
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/autopilot/invoices/{invoice_id}/issue
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/autopilot/invoices/{invoice_id}/reissue
operation_count: 84
overview: 'TaxCompass exposes 84 API operations that an AI agent could call, of which 46 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read, 39 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TaxCompass
provider_slug: taxcompass-it
slug: taxcompass-it-agentic-access
source_filename: taxcompass-it-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/taxcompass-it-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 84\n  by_action_class:\n    connected: 38\n    acting: 46\n  by_consequence:\n    read: 38\n    write: 39\n    physical: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/calculate\n  method: post\n  operationId: calculate_api_calculate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/compare\n  method: post\n  operationId: compare_api_compare_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/curve\n  method: post\n  operationId: curve_api_curve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/regimes\n  method: get\n  operationId: regimes_api_regimes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reviews\n  method: get\n  operationId: reviews_api_reviews_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/healthz\n  method: get\n  operationId: healthz_api_healthz_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accountants\n  method: get\n  operationId: accountants_api_accountants_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chat\n  method: post\n  operationId: chat_api_chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/chat/stream\n  method: post\n  operationId: chat_stream_api_chat_stream_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/plan\n  method: post\n  operationId: plan_api_plan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/plan/ateco\n  method: post\n  operationId: plan_ateco_api_plan_ateco_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ateco/suggest\n  method: post\n  operationId: ateco_suggest_api_ateco_suggest_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/plan/clarify\n  method: post\n  operationId: plan_clarify_api_plan_clarify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/plan/pdf\n  method: post\n  operationId: plan_pdf_api_plan_pdf_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/setup-with-us/validate-document\n  method: post\n  operationId: validate_document_endpoint_api_setup_with_us_validate_document_post\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/setup-with-us/submit\n  method: post\n  operationId: submit_endpoint_api_setup_with_us_submit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/source/pdf\n  method: post\n  operationId: source_pdf_api_source_pdf_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sources\n  method: get\n  operationId: sources_api_sources_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/waitlist\n  method: post\n  operationId: join_waitlist_api_waitlist_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rly/{path}\n  method: options\n  operationId: posthog_proxy_rly__path__options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rly/{path}\n  method: get\n  operationId: posthog_proxy_rly__path__options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rly/{path}\n  method: post\n  operationId:\
  \ posthog_proxy_rly__path__options\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/conversations\n  method: get\n  operationId: list_conversations_api_conversations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/conversations\n  method: post\n  operationId: create_conversation_api_conversations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/conversations/{conv_id}\n  method: get\n  operationId:\
  \ get_conversation_api_conversations__conv_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/conversations/{conv_id}\n  method: patch\n  operationId: rename_conversation_api_conversations__conv_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/conversations/{conv_id}\n  method: delete\n  operationId: delete_conversation_api_conversations__conv_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/conversations/{conv_id}/actions/{action_id}\n  method: put\n  operationId: record_action_outcome_api_conversations__conv_id__actions__action_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/conversations/import\n  method: post\n  operationId: import_conversations_api_conversations_import_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/me\n  method: get\n  operationId: me_api_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/me\n  method: delete\n  operationId: delete_my_account_api_me_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/me/access\n  method: get\n  operationId: get_app_access_api_me_access_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me/profile\n  method: get\n  operationId: get_profile_api_me_profile_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me/profile\n  method: put\n  operationId: update_profile_api_me_profile_put\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/me/notifications\n  method: get\n  operationId: get_notification_prefs_api_me_notifications_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me/notifications\n  method: put\n  operationId: update_notification_prefs_api_me_notifications_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/me/consent\n  method: post\n  operationId: record_consent_api_me_consent_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/me/export\n  method: get\n  operationId: export_my_data_api_me_export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me/export.zip\n  method: get\n  operationId: export_my_data_archive_api_me_export_zip_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me/autopilot\n  method: delete\n  operationId: delete_my_autopilot_data_api_me_autopilot_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/profile\n  method: get\n  operationId: read_profile_api_autopilot_profile_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/profile\n  method: put\n  operationId: write_profile_api_autopilot_profile_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/setup-plan\n  method: get\n  operationId: read_setup_plan_api_autopilot_setup_plan_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /api/autopilot/setup-plan\n  method: put\n  operationId: write_setup_plan_api_autopilot_setup_plan_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/clients\n  method: get\n  operationId: list_clients_api_autopilot_clients_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/clients\n  method: post\n  operationId: create_client_api_autopilot_clients_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /api/autopilot/clients/activity\n  method: get\n  operationId: list_client_activity_api_autopilot_clients_activity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/clients/{client_id}\n  method: get\n  operationId: read_client_api_autopilot_clients__client_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/clients/{client_id}\n  method: put\n  operationId: write_client_api_autopilot_clients__client_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/clients/{client_id}\n\
  \  method: delete\n  operationId: delete_client_api_autopilot_clients__client_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/invoices\n  method: get\n  operationId: list_invoices_api_autopilot_invoices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/invoices\n  method: post\n  operationId: create_invoice_api_autopilot_invoices_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/invoices/{invoice_id}\n  method: get\n  operationId: read_invoice_api_autopilot_invoices__invoice_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/invoices/{invoice_id}\n  method: put\n  operationId: write_invoice_api_autopilot_invoices__invoice_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/invoices/{invoice_id}\n  method: delete\n  operationId: delete_invoice_api_autopilot_invoices__invoice_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/invoices/{invoice_id}/pdf\n  method: get\n  operationId: read_invoice_pdf_api_autopilot_invoices__invoice_id__pdf_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/invoices/{invoice_id}/xml\n  method: get\n  operationId: read_invoice_xml_api_autopilot_invoices__invoice_id__xml_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/invoices/{invoice_id}/issue\n  method: post\n  operationId: issue_invoice_api_autopilot_invoices__invoice_id__issue_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/invoices/{invoice_id}/reissue\n  method: post\n  operationId: reissue_invoice_api_autopilot_invoices__invoice_id__reissue_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/invoices/{invoice_id}/credit-note\n  method: post\n  operationId: create_credit_note_api_autopilot_invoices__invoice_id__credit_note_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/incassi\n  method: get\n  operationId: list_incassi_api_autopilot_incassi_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/incassi\n  method: post\n  operationId: create_incasso_api_autopilot_incassi_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/incassi/{incasso_id}\n  method: delete\n  operationId: delete_incasso_api_autopilot_incassi__incasso_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/bank/import\n  method: post\n  operationId: import_bank_statement_api_autopilot_bank_import_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/bank/transactions\n  method: get\n  operationId: list_bank_transactions_api_autopilot_bank_transactions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/bank/transactions/{transaction_id}/ignore\n\
  \  method: post\n  operationId: ignore_bank_transaction_api_autopilot_bank_transactions__transaction_id__ignore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/bank/transactions/{transaction_id}/confirm\n  method: post\n  operationId: confirm_bank_transaction_api_autopilot_bank_transactions__transaction_id__confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/bank/transactions/{transaction_id}/reopen\n  method: post\n  operationId: reopen_bank_transaction_api_autopilot_bank_transactions__transaction_id__reopen_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/import\n  method: post\n  operationId: import_pre_signup_invoices_api_autopilot_import_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/estimate\n  method: get\n  operationId: read_estimate_api_autopilot_estimate_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/deadlines\n\
  \  method: get\n  operationId: read_deadlines_api_autopilot_deadlines_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/f24\n  method: get\n  operationId: read_f24_api_autopilot_f24_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/f24/{record_id}/mark-paid\n  method: post\n  operationId: mark_f24_paid_api_autopilot_f24__record_id__mark_paid_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/f24/{record_id}/pdf\n  method: get\n  operationId: read_f24_pdf_api_autopilot_f24__record_id__pdf_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/notifications\n  method: get\n  operationId: read_notifications_api_autopilot_notifications_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/notifications/{notification_id}/read\n  method: post\n  operationId: mark_notification_read_api_autopilot_notifications__notification_id__read_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/notifications/{notification_id}/dismiss\n  method: post\n  operationId: dismiss_notification_api_autopilot_notifications__notification_id__dismiss_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/redditi\n  method: get\n  operationId: read_redditi_guide_api_autopilot_redditi_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/redditi/pdf\n  method: get\n  operationId: read_redditi_pdf_api_autopilot_redditi_pdf_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/redditi/session\n  method: get\n  operationId: read_redditi_session_api_autopilot_redditi_session_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/redditi/session\n  method: put\n  operationId: write_redditi_session_api_autopilot_redditi_session_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/today\n  method: get\n  operationId: read_today_api_autopilot_today_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot/status\n  method: get\n  operationId: read_status_api_autopilot_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sdi/webhook/{provider}/{token}\n \
  \ method: post\n  operationId: sdi_webhook_api_sdi_webhook__provider___token__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/taxcompass-it/agentic-access/taxcompass-it-agentic-access.yml
summary_line: 84 operations · 46 acting
tags:
- Company
- Tax
- Italy
- Artificial Intelligence
- Business
- Entrepreneurship
---
