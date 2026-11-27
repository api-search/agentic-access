---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 12
api_specs:
- filename: noseforleads-com-billing-api-openapi.yml
  format: yaml
  label: Nose for Leads Billing API
  slug: noseforleads-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noseforleads-com/openapi/noseforleads-com-billing-api-openapi.yml
- filename: noseforleads-com-campaigns-api-openapi.yml
  format: yaml
  label: Nose for Leads Campaigns API
  slug: noseforleads-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noseforleads-com/openapi/noseforleads-com-campaigns-api-openapi.yml
- filename: noseforleads-com-credits-api-openapi.yml
  format: yaml
  label: Nose for Leads Credits API
  slug: noseforleads-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noseforleads-com/openapi/noseforleads-com-credits-api-openapi.yml
- filename: noseforleads-com-email-api-openapi.yml
  format: yaml
  label: Nose for Leads Email API
  slug: noseforleads-com-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noseforleads-com/openapi/noseforleads-com-email-api-openapi.yml
- filename: noseforleads-com-keys-api-openapi.yml
  format: yaml
  label: Nose for Leads Keys API
  slug: noseforleads-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noseforleads-com/openapi/noseforleads-com-keys-api-openapi.yml
- filename: noseforleads-com-oauth-api-openapi.yml
  format: yaml
  label: Nose for Leads OAuth API
  slug: noseforleads-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noseforleads-com/openapi/noseforleads-com-oauth-api-openapi.yml
- filename: noseforleads-com-packs-api-openapi.yml
  format: yaml
  label: Nose for Leads Packs API
  slug: noseforleads-com-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noseforleads-com/openapi/noseforleads-com-packs-api-openapi.yml
- filename: noseforleads-com-privacy-api-openapi.yml
  format: yaml
  label: Nose for Leads Privacy API
  slug: noseforleads-com-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noseforleads-com/openapi/noseforleads-com-privacy-api-openapi.yml
- filename: noseforleads-com-stripe-api-openapi.yml
  format: yaml
  label: Nose for Leads Stripe API
  slug: noseforleads-com-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noseforleads-com/openapi/noseforleads-com-stripe-api-openapi.yml
- filename: noseforleads-com-suppressions-api-openapi.yml
  format: yaml
  label: Nose for Leads Suppressions API
  slug: noseforleads-com-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noseforleads-com/openapi/noseforleads-com-suppressions-api-openapi.yml
- filename: noseforleads-com-translate-api-openapi.yml
  format: yaml
  label: Nose for Leads Translate API
  slug: noseforleads-com-translate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noseforleads-com/openapi/noseforleads-com-translate-api-openapi.yml
- filename: noseforleads-com-usage-api-openapi.yml
  format: yaml
  label: Nose for Leads Usage API
  slug: noseforleads-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noseforleads-com/openapi/noseforleads-com-usage-api-openapi.yml
- filename: noseforleads-com-well-known-api-openapi.yml
  format: yaml
  label: Nose for Leads .well Known API
  slug: noseforleads-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noseforleads-com/openapi/noseforleads-com-well-known-api-openapi.yml
consequence_counts:
  physical: 1
  read: 12
  safety-critical: 1
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Nose for Leads Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/keys/{key_prefix}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/credits/checkout
operation_count: 29
overview: 'Nose for Leads exposes 29 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 15 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nose for Leads
provider_slug: noseforleads-com
slug: noseforleads-com-agentic-access
source_filename: noseforleads-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/noseforleads-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    acting: 17\n    connected: 12\n  by_consequence:\n    write: 15\n    read: 12\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/campaigns\n  method: post\n  operationId: submit_campaign_v1_campaigns_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns\n  method: get\n  operationId:\
  \ list_campaigns_v1_campaigns_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{job_id}\n  method: get\n  operationId: campaign_status_v1_campaigns__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{job_id}/results\n  method: get\n  operationId: campaign_results_v1_campaigns__job_id__results_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{job_id}/results/{result_id}\n  method: patch\n  operationId: patch_review_status_v1_campaigns__job_id__results__result_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/suppressions\n  method: post\n  operationId: add_suppression_v1_suppressions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/packs\n  method: get\n  operationId: get_packs_v1_packs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: usage_today_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/translate\n  method: post\n  operationId: translate_icp_v1_translate_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credits\n  method: get\n  operationId: get_credits_v1_credits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credits/checkout\n  method: post\n  operationId: create_checkout_v1_credits_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/setup-intent\n  method: post\n  operationId:\
  \ billing_setup_intent_v1_billing_setup_intent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/card\n  method: get\n  operationId: billing_card_status_v1_billing_card_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/card\n  method: post\n  operationId: billing_attach_card_v1_billing_card_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys\n  method: get\n  operationId: list_keys_v1_keys_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: mint_key_route_v1_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{key_prefix}\n  method: delete\n  operationId: revoke_key_route_v1_keys__key_prefix__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/oauth/authorize\n  method: post\n  operationId: oauth_authorize_route_v1_oauth_authorize_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oauth/client/{client_id}\n  method: get\n  operationId: oauth_client_route_v1_oauth_client__client_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stripe/webhook\n  method: post\n  operationId: stripe_webhook_v1_stripe_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email/prefs\n  method: get\n  operationId: get_email_prefs_v1_email_prefs_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email/prefs\n  method: put\n  operationId: put_email_prefs_v1_email_prefs_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email/unsubscribe\n  method: post\n  operationId: email_unsubscribe_v1_email_unsubscribe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/privacy/removal\n  method: post\n  operationId: privacy_removal_v1_privacy_removal_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email/resend-webhook\n  method: post\n  operationId: resend_webhook_v1_email_resend_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: protected_resource_metadata__well_known_oauth_protected_resource_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n\
  \  method: get\n  operationId: authorization_server_metadata__well_known_oauth_authorization_server_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/register\n  method: post\n  operationId: register_client_oauth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/token\n  method: post\n  operationId: token_oauth_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/noseforleads-com/agentic-access/noseforleads-com-agentic-access.yml
summary_line: 29 operations · 17 acting · 1 human-in-the-loop
tags:
- Verified Email
- Local Business Data
- B2B Data
- Credit Packs
---
