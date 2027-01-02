---
acting_count: 98
action_class_counts:
  acting: 98
  connected: 69
api_specs:
- filename: botphone-tel-account-api-openapi.yml
  format: yaml
  label: BotPhone Account API
  slug: botphone-tel-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-account-api-openapi.yml
- filename: botphone-tel-admin-api-openapi.yml
  format: yaml
  label: BotPhone Admin API
  slug: botphone-tel-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-admin-api-openapi.yml
- filename: botphone-tel-auth-api-openapi.yml
  format: yaml
  label: BotPhone Auth API
  slug: botphone-tel-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-auth-api-openapi.yml
- filename: botphone-tel-console-api-openapi.yml
  format: yaml
  label: BotPhone Console API
  slug: botphone-tel-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-console-api-openapi.yml
- filename: botphone-tel-discovery-api-openapi.yml
  format: yaml
  label: BotPhone Discovery API
  slug: botphone-tel-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-discovery-api-openapi.yml
- filename: botphone-tel-health-api-openapi.yml
  format: yaml
  label: BotPhone Health API
  slug: botphone-tel-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-health-api-openapi.yml
- filename: botphone-tel-metrics-api-openapi.yml
  format: yaml
  label: BotPhone Metrics API
  slug: botphone-tel-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-metrics-api-openapi.yml
- filename: botphone-tel-numbers-api-openapi.yml
  format: yaml
  label: BotPhone Numbers API
  slug: botphone-tel-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-numbers-api-openapi.yml
- filename: botphone-tel-ready-api-openapi.yml
  format: yaml
  label: BotPhone Ready API
  slug: botphone-tel-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-ready-api-openapi.yml
- filename: botphone-tel-texts-api-openapi.yml
  format: yaml
  label: BotPhone Texts API
  slug: botphone-tel-texts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-texts-api-openapi.yml
- filename: botphone-tel-webhooks-api-openapi.yml
  format: yaml
  label: BotPhone Webhooks API
  slug: botphone-tel-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-webhooks-api-openapi.yml
consequence_counts:
  physical: 11
  read: 69
  safety-critical: 3
  write: 84
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: BotPhone Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/admin/opt-outs/{rule_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/me/api-keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/numbers/{agent_id}/api-keys/{key_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/admin/payment-reconciliation/{case_id}/escalate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/me/transfers/destinations/{name}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/me/transfers/destinations/{name}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/me/transfers/destinations/{name}/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/me/transfers/destinations/{name}/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/me/transfers/screening
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/numbers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/numbers/{agent_id}/transfer-destinations/{name}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/numbers/{agent_id}/transfer-destinations/{name}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/numbers/{agent_id}/transfer-destinations/{name}/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/numbers/{agent_id}/transfer-destinations/{name}/test
operation_count: 167
overview: 'BotPhone exposes 167 API operations that an AI agent could call, of which 98 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 69 read, 84 write, 11 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BotPhone
provider_slug: botphone-tel
slug: botphone-tel-agentic-access
source_filename: botphone-tel-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/botphone-tel-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 167\n  by_action_class:\n    acting: 98\n    connected: 69\n  by_consequence:\n    physical: 11\n    read: 69\n    write: 84\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /v1/numbers\n  method: post\n  operationId: provision_number_v1_numbers_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/numbers\n  method: get\n  operationId: list_numbers_v1_numbers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/{agent_id}\n  method: get\n  operationId: get_number_v1_numbers__agent_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/{agent_id}/topup\n  method: post\n  operationId: topup_number_v1_numbers__agent_id__topup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/persona\n  method: patch\n  operationId: upsert_persona_v1_numbers__agent_id__persona_patch\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/persona\n  method: post\n  operationId: upsert_persona_v1_numbers__agent_id__persona_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/voice\n  method: get\n  operationId: get_voice_v1_numbers__agent_id__voice_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/{agent_id}/voice\n  method: patch\n  operationId: update_voice_v1_numbers__agent_id__voice_patch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/voice\n  method: put\n  operationId: update_voice_v1_numbers__agent_id__voice_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/timezone\n  method: get\n  operationId: get_timezone_v1_numbers__agent_id__timezone_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/{agent_id}/timezone\n  method: patch\n  operationId:\
  \ update_timezone_v1_numbers__agent_id__timezone_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/timezone\n  method: put\n  operationId: update_timezone_v1_numbers__agent_id__timezone_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/transfer-destinations\n  method: get\n  operationId: list_transfer_destinations_v1_numbers__agent_id__transfer_destinations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/{agent_id}/transfer-destinations/{name}\n  method: put\n  operationId: put_transfer_destination_v1_numbers__agent_id__transfer_destinations__name__put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/transfer-destinations/{name}\n  method: delete\n  operationId: delete_transfer_destination_v1_numbers__agent_id__transfer_destinations__name__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/transfer-destinations/{name}/test\n  method: post\n  operationId: test_transfer_destination_v1_numbers__agent_id__transfer_destinations__name__test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/transfer-destinations/{name}/confirm\n  method: post\n  operationId: confirm_transfer_destination_v1_numbers__agent_id__transfer_destinations__name__confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/screening\n  method: patch\n  operationId: put_screening_v1_numbers__agent_id__screening_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/screening\n  method: put\n  operationId: put_screening_v1_numbers__agent_id__screening_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/text-links\n  method: get\n  operationId: list_text_links_v1_numbers__agent_id__text_links_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/{agent_id}/text-links/{name}\n  method: put\n  operationId: put_text_link_v1_numbers__agent_id__text_links__name__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/text-links/{name}\n  method: delete\n  operationId: delete_text_link_v1_numbers__agent_id__text_links__name__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/link-texting\n\
  \  method: patch\n  operationId: put_link_texting_v1_numbers__agent_id__link_texting_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/link-texting\n  method: put\n  operationId: put_link_texting_v1_numbers__agent_id__link_texting_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/calls\n  method: post\n  operationId: create_call_v1_numbers__agent_id__calls_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/calls\n  method: get\n  operationId: list_calls_v1_numbers__agent_id__calls_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/{agent_id}/calls/{job_id}\n  method: get\n  operationId: get_call_v1_numbers__agent_id__calls__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/{agent_id}/calls/{job_id}/webhook-delivery\n  method: get\n  operationId: get_webhook_delivery_v1_numbers__agent_id__calls__job_id__webhook_delivery_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/numbers/{agent_id}/api-keys\n  method: post\n  operationId: create_api_key_v1_numbers__agent_id__api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{agent_id}/api-keys\n  method: get\n  operationId: list_api_keys_v1_numbers__agent_id__api_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/{agent_id}/api-keys/{key_id}\n  method: delete\n  operationId: revoke_api_key_v1_numbers__agent_id__api_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n    \
  \  exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/auth/challenge\n  method: post\n  operationId: create_challenge_v1_auth_challenge_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/verify\n  method: post\n  operationId: verify_challenge_v1_auth_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/stripe\n  method: post\n  operationId: stripe_webhook_v1_webhooks_stripe_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/twilio/sms\n  method: post\n  operationId: twilio_sms_webhook_v1_webhooks_twilio_sms_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/telnyx/sms\n  method: post\n  operationId: telnyx_sms_webhook_v1_webhooks_telnyx_sms_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /v1/texts/media/{token}\n  method: get\n  operationId: text_media_v1_texts_media__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/launch-offer\n  method: get\n  operationId: launch_offer_v1_launch_offer_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402\n  method: get\n  operationId: well_known_x402__well_known_x402_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/agents\n  method: get\n  operationId: list_agents_v1_admin_agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/admin/agents/{agent_id}\n  method: get\n  operationId: get_agent_v1_admin_agents__agent_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/agents/{agent_id}/telephony-preflight\n  method: get\n  operationId: telephony_preflight_v1_admin_agents__agent_id__telephony_preflight_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/agents/{agent_id}/allowlist-mode\n  method: patch\n  operationId: set_allowlist_mode_v1_admin_agents__agent_id__allowlist_mode_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/admin/agents/{agent_id}/suspend\n  method: post\n  operationId: suspend_agent_v1_admin_agents__agent_id__suspend_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/agents/{agent_id}/unsuspend\n  method: post\n  operationId: unsuspend_agent_v1_admin_agents__agent_id__unsuspend_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/agents/{agent_id}/release\n  method: post\n  operationId: release_agent_v1_admin_agents__agent_id__release_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/agents/{agent_id}/adjustment\n  method: post\n  operationId: adjust_balance_v1_admin_agents__agent_id__adjustment_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/agents/{agent_id}/calls\n  method: get\n  operationId: list_agent_calls_v1_admin_agents__agent_id__calls_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/agents/{agent_id}/calls/{job_id}/webhook-delivery\n  method: get\n\
  \  operationId: get_agent_webhook_delivery_v1_admin_agents__agent_id__calls__job_id__webhook_delivery_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/agents/{agent_id}/ledger\n  method: get\n  operationId: list_agent_ledger_v1_admin_agents__agent_id__ledger_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/payment-reconciliation\n  method: get\n  operationId: list_payment_reconciliation_v1_admin_payment_reconciliation_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/payment-reconciliation/transaction\n  method: get\n  operationId: reconcile_payment_transaction_v1_admin_payment_reconciliation_transaction_get\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/payment-reconciliation/{case_id}/escalate\n  method: post\n  operationId: escalate_payment_reconciliation_v1_admin_payment_reconciliation__case_id__escalate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/destination-rules\n  method: get\n  operationId: list_destination_rules_v1_admin_destination_rules_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/destination-rules\n  method: post\n  operationId: create_destination_rule_v1_admin_destination_rules_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/destination-rules/{rule_id}\n  method: delete\n  operationId: delete_destination_rule_v1_admin_destination_rules__rule_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/opt-outs\n  method: post\n  operationId: create_opt_out_v1_admin_opt_outs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/opt-outs/{rule_id}/revoke\n  method: post\n  operationId: revoke_opt_out_v1_admin_opt_outs__rule_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/admin/email-opt-outs\n  method: get\n  operationId: list_email_opt_outs_v1_admin_email_opt_outs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/email-opt-outs\n  method: post\n  operationId: add_email_opt_out_v1_admin_email_opt_outs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/email-opt-outs/remove\n  method: post\n  operationId: remove_email_opt_out_v1_admin_email_opt_outs_remove_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/audit\n  method: get\n  operationId: list_admin_audit_v1_admin_audit_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/alerts\n  method: get\n  operationId: list_alerts_v1_admin_alerts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/alerts/{alert_id}/ack\n  method: post\n  operationId: acknowledge_alert_v1_admin_alerts__alert_id__ack_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/jobs\n  method: get\n  operationId: list_jobs_v1_admin_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/metrics\n  method: get\n  operationId: metrics_v1_admin_metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: me_v1_me_get\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/connector-retry\n  method: get\n  operationId: connector_retry_v1_me_connector_retry_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/setup-events\n  method: post\n  operationId: setup_event_v1_me_setup_events_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/signup-location\n  method: post\n  operationId: post_signup_location_v1_me_signup_location_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/signup-source\n  method: put\n  operationId: put_signup_source_v1_me_signup_source_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/api-keys\n  method: get\n  operationId: list_api_keys_v1_me_api_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/api-keys\n  method: post\n  operationId: create_api_key_v1_me_api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/api-keys/{key_id}\n  method: delete\n  operationId: revoke_api_key_v1_me_api_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/me/assistants/{client_id}\n  method: delete\n  operationId: disconnect_assistant_v1_me_assistants__client_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/line\n  method: post\n  operationId:\
  \ create_line_v1_me_line_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/numbers/search\n  method: get\n  operationId: search_numbers_v1_me_numbers_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/numbers/suggested\n  method: get\n  operationId: suggested_numbers_v1_me_numbers_suggested_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/line/pick\n  method: post\n  operationId: pick_number_v1_me_line_pick_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/line/activate\n  method: post\n  operationId: activate_line_v1_me_line_activate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/profile\n  method: put\n  operationId: update_profile_v1_me_profile_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/agent-config\n  method: get\n  operationId: get_agent_config_v1_me_agent_config_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/agent-config/prompt\n  method: put\n  operationId: put_prompt_v1_me_agent_config_prompt_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/agent-config/name\n  method: put\n  operationId: put_agent_name_v1_me_agent_config_name_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/voice\n  method: get\n  operationId: get_voice_v1_me_voice_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/voice\n  method: put\n  operationId: put_voice_v1_me_voice_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/timezone\n  method: get\n  operationId: get_timezone_v1_me_timezone_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/timezone\n  method: put\n  operationId: put_timezone_v1_me_timezone_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/transfers\n  method: get\n  operationId: get_transfers_v1_me_transfers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/transfers/destinations/{name}\n  method: put\n  operationId: put_transfer_destination_v1_me_transfers_destinations__name__put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/transfers/destinations/{name}\n  method: delete\n  operationId: delete_transfer_destination_v1_me_transfers_destinations__name__delete\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/transfers/destinations/{name}/test\n  method: post\n  operationId: test_transfer_destination_v1_me_transfers_destinations__name__test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/transfers/destinations/{name}/confirm\n  method: post\n  operationId: confirm_transfer_destination_v1_me_transfers_destinations__name__confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/transfers/screening\n  method: put\n  operationId: put_screening_v1_me_transfers_screening_put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (53 KB total) ---\n# Full source: https://artifacts.apis.io/botphone-tel/agentic-access/botphone-tel-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/botphone-tel/agentic-access/botphone-tel-agentic-access.yml
summary_line: 167 operations · 98 acting · 3 human-in-the-loop
tags:
- Artificial Intelligence
- Telephony
- MCP
- Voice Agents
- Phone Calls
---
