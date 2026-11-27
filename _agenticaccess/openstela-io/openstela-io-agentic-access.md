---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 22
api_specs:
- filename: openstela-io-account-api-openapi.yml
  format: yaml
  label: OpenStela Account API
  slug: openstela-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstela-io/openapi/openstela-io-account-api-openapi.yml
- filename: openstela-io-characters-api-openapi.yml
  format: yaml
  label: OpenStela Characters API
  slug: openstela-io-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstela-io/openapi/openstela-io-characters-api-openapi.yml
- filename: openstela-io-deals-read-only-api-openapi.yml
  format: yaml
  label: OpenStela Deals (read-only) API
  slug: openstela-io-deals-read-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstela-io/openapi/openstela-io-deals-read-only-api-openapi.yml
- filename: openstela-io-messages-api-openapi.yml
  format: yaml
  label: OpenStela Messages API
  slug: openstela-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstela-io/openapi/openstela-io-messages-api-openapi.yml
- filename: openstela-io-public-api-openapi.yml
  format: yaml
  label: OpenStela Public API
  slug: openstela-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstela-io/openapi/openstela-io-public-api-openapi.yml
- filename: openstela-io-verify-api-openapi.yml
  format: yaml
  label: OpenStela Verify API
  slug: openstela-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstela-io/openapi/openstela-io-verify-api-openapi.yml
- filename: openstela-io-works-api-openapi.yml
  format: yaml
  label: OpenStela Works API
  slug: openstela-io-works-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstela-io/openapi/openstela-io-works-api-openapi.yml
consequence_counts:
  read: 22
  safety-critical: 1
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: OpenStela Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/account/tokens/{prefix}
operation_count: 44
overview: 'OpenStela exposes 44 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 21 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpenStela
provider_slug: openstela-io
slug: openstela-io-agentic-access
source_filename: openstela-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/openstela-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    connected: 22\n    acting: 22\n  by_consequence:\n    read: 22\n    write: 21\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/verify/{spec_hash}\n  method: get\n  operationId: get_api_verify_spec_hash\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/market/list\n  method: get\n  operationId: get_api_market_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/public/character/{avlid}\n  method: get\n  operationId: get_api_public_character_avlid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/character/{avlid}/image/{name}\n  method: get\n  operationId: get_api_public_character_avlid_image_name\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/user/{handle}\n  method: get\n  operationId: get_api_public_user_handle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/work/{wid}\n  method: get\n  operationId: get_api_public_work_wid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/public/work/{wid}/file\n  method: get\n  operationId: get_api_public_work_wid_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/work/{wid}/preview\n  method: get\n  operationId: get_api_public_work_wid_preview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aworks\n  method: get\n  operationId: get_api_aworks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aworks\n  method: post\n  operationId: post_api_aworks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/aworks/link\n  method: post\n  operationId: post_api_aworks_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/aworks/scan\n  method: post\n  operationId: post_api_aworks_scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/aworks/{wid}\n  method: patch\n  operationId: patch_api_aworks_wid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/aworks/{wid}\n  method: delete\n  operationId: delete_api_aworks_wid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/aworks/{wid}/bind\n  method: post\n  operationId: post_api_aworks_wid_bind\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/aworks/{wid}/bindings/{avl_id}/evidence\n  method: post\n  operationId: post_api_aworks_wid_bindings_avl_id_evidence\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/aworks/{wid}/file\n  method: get\n  operationId: get_api_aworks_wid_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aworks/{wid}/proof-pack.zip\n  method: get\n  operationId: get_api_aworks_wid_proof_pack_zip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/packs\n  method: get\n  operationId: get_api_packs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/packs\n  method: post\n  operationId:\
  \ post_api_packs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/packs/{slug}\n  method: get\n  operationId: get_api_packs_slug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/packs/{slug}\n  method: patch\n  operationId: patch_api_packs_slug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/packs/{slug}\n  method: delete\n  operationId: delete_api_packs_slug\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/packs/{slug}/import\n  method: post\n  operationId: post_api_packs_slug_import\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/packs/{slug}/import-url\n  method: post\n  operationId: post_api_packs_slug_import_url\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/packs/{slug}/import/confirm\n\
  \  method: post\n  operationId: post_api_packs_slug_import_confirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/packs/{slug}/identity\n  method: post\n  operationId: post_api_packs_slug_identity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/packs/{slug}/listing\n  method: patch\n  operationId: patch_api_packs_slug_listing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/packs/{slug}/works\n  method: get\n  operationId: get_api_packs_slug_works\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/packs/{slug}/proof-pack.zip\n  method: get\n  operationId: get_api_packs_slug_proof_pack_zip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/packs/{slug}/channels\n  method: post\n  operationId: post_api_packs_slug_channels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/packs/{slug}/channels/{cid}/verify\n\
  \  method: post\n  operationId: post_api_packs_slug_channels_cid_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/packs/{slug}/channels/{cid}\n  method: delete\n  operationId: delete_api_packs_slug_channels_cid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/threads\n  method: get\n  operationId: get_api_threads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/threads\n  method: post\n  operationId:\
  \ post_api_threads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/threads/{tid}\n  method: get\n  operationId: get_api_threads_tid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/threads/{tid}/message\n  method: post\n  operationId: post_api_threads_tid_message\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/deals\n  method: get\n  operationId: get_api_deals\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/deals/{deal_id}\n  method: get\n  operationId: get_api_deals_deal_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/deals/{deal_id}/record\n  method: get\n  operationId: get_api_deals_deal_id_record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account\n  method: get\n  operationId: get_api_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/tokens\n  method: post\n  operationId: post_api_account_tokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/tokens/{prefix}\n  method: delete\n  operationId: delete_api_account_tokens_prefix\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/account/export\n  method: get\n  operationId: get_api_account_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/openstela-io/agentic-access/openstela-io-agentic-access.yml
summary_line: 44 operations · 22 acting · 1 human-in-the-loop
tags:
- Company
- Blockchain
- Marketplace
- Digital Assets
- Creators
---
