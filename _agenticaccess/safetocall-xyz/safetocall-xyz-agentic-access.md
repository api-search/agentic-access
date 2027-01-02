---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 20
api_specs:
- filename: safetocall-xyz-admin-sign-check-api-openapi.yml
  format: yaml
  label: SafeToCall Admin Sign Check API
  slug: safetocall-xyz-admin-sign-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-admin-sign-check-api-openapi.yml
- filename: safetocall-xyz-callsince-api-openapi.yml
  format: yaml
  label: SafeToCall Callsince API
  slug: safetocall-xyz-callsince-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-callsince-api-openapi.yml
- filename: safetocall-xyz-changed-since-api-openapi.yml
  format: yaml
  label: SafeToCall Changed Since API
  slug: safetocall-xyz-changed-since-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-changed-since-api-openapi.yml
- filename: safetocall-xyz-contract-check-api-openapi.yml
  format: yaml
  label: SafeToCall contract check API
  slug: safetocall-xyz-contract-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-contract-check-api-openapi.yml
- filename: safetocall-xyz-contract-risk-api-openapi.yml
  format: yaml
  label: SafeToCall contract risk API
  slug: safetocall-xyz-contract-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-contract-risk-api-openapi.yml
- filename: safetocall-xyz-free-tier-api-openapi.yml
  format: yaml
  label: SafeToCall Free Tier API
  slug: safetocall-xyz-free-tier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-free-tier-api-openapi.yml
- filename: safetocall-xyz-health-api-openapi.yml
  format: yaml
  label: SafeToCall Health API
  slug: safetocall-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-health-api-openapi.yml
- filename: safetocall-xyz-honeypot-api-openapi.yml
  format: yaml
  label: SafeToCall Honeypot API
  slug: safetocall-xyz-honeypot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-honeypot-api-openapi.yml
- filename: safetocall-xyz-keys-api-openapi.yml
  format: yaml
  label: SafeToCall Keys API
  slug: safetocall-xyz-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-keys-api-openapi.yml
- filename: safetocall-xyz-llms-txt-api-openapi.yml
  format: yaml
  label: SafeToCall Llms.txt API
  slug: safetocall-xyz-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-llms-txt-api-openapi.yml
- filename: safetocall-xyz-packs-api-openapi.yml
  format: yaml
  label: SafeToCall Packs API
  slug: safetocall-xyz-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-packs-api-openapi.yml
- filename: safetocall-xyz-rug-check-api-openapi.yml
  format: yaml
  label: SafeToCall rug check API
  slug: safetocall-xyz-rug-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-rug-check-api-openapi.yml
- filename: safetocall-xyz-sample-api-openapi.yml
  format: yaml
  label: SafeToCall Sample API
  slug: safetocall-xyz-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-sample-api-openapi.yml
- filename: safetocall-xyz-signer-api-openapi.yml
  format: yaml
  label: SafeToCall Signer API
  slug: safetocall-xyz-signer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-signer-api-openapi.yml
- filename: safetocall-xyz-solana-api-openapi.yml
  format: yaml
  label: SafeToCall Solana API
  slug: safetocall-xyz-solana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-solana-api-openapi.yml
- filename: safetocall-xyz-token-risk-api-openapi.yml
  format: yaml
  label: SafeToCall token risk API
  slug: safetocall-xyz-token-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-token-risk-api-openapi.yml
- filename: safetocall-xyz-token-security-api-openapi.yml
  format: yaml
  label: SafeToCall token security API
  slug: safetocall-xyz-token-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-token-security-api-openapi.yml
- filename: safetocall-xyz-verify-api-openapi.yml
  format: yaml
  label: SafeToCall Verify API
  slug: safetocall-xyz-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-verify-api-openapi.yml
consequence_counts:
  physical: 1
  read: 20
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SafeToCall Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/admin-sign-check
operation_count: 31
overview: 'SafeToCall exposes 31 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 10 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SafeToCall
provider_slug: safetocall-xyz
slug: safetocall-xyz-agentic-access
source_filename: safetocall-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/safetocall-xyz-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 20\n    acting: 11\n  by_consequence:\n    read: 20\n    write: 10\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/health\n  method: get\n  operationId: health_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/free-tier\n  method: get\n  operationId: free_tier_info_v1_free_tier_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/sample\n  method: get\n  operationId: sample_list_v1_sample_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sample/{chain_id}/{address}\n  method: get\n  operationId: sample_v1_sample__chain_id___address__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify\n  method: get\n  operationId: verify_get_v1_verify_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify\n  method: post\n  operationId: verify_post_v1_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signer\n  method: get\n  operationId: signer_info_v1_signer_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contract/{chain_id}/{address}\n  method: get\n  operationId: contract_v1_contract__chain_id___address__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changed-since/{chain_id}/{address}\n  method: get\n  operationId: changed_since_v1_changed_since__chain_id___address__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/solana/token/{mint}\n  method: get\n  operationId: solana_token_v1_solana_token__mint__get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check\n  method: get\n  operationId: check_v1_check_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/token-risk\n  method: get\n  operationId: check_token_risk_v1_token_risk_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contract-risk\n  method: get\n  operationId: check_contract_risk_v1_contract_risk_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/honeypot\n  method: get\n  operationId: check_honeypot_v1_honeypot_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/rug-check\n  method: get\n  operationId: check_rug_check_v1_rug_check_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/callsince/receipts\n  method: post\n  operationId: callsince_receipt_v1_callsince_receipts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/callsince/subscriptions\n  method: post\n  operationId: callsince_subscribe_v1_callsince_subscriptions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/callsince/subscriptions/{sub_id}\n  method: get\n  operationId: callsince_get_v1_callsince_subscriptions__sub_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/callsince/subscriptions/{sub_id}\n  method: delete\n  operationId: callsince_delete_v1_callsince_subscriptions__sub_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/callsince/subscriptions/{sub_id}/renew\n  method: post\n  operationId: callsince_renew_v1_callsince_subscriptions__sub_id__renew_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/callsince/watchlist\n  method: get\n  operationId: callsince_watchlist_v1_callsince_watchlist_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/callsince/coverage\n  method: get\n  operationId: callsince_coverage_v1_callsince_coverage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/callsince/feed\n  method: get\n  operationId: callsince_feed_v1_callsince_feed_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/callsince/changes\n  method: post\n  operationId: callsince_changes_v1_callsince_changes_post\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin-sign-check\n  method: post\n  operationId: admin_sign_check_v1_admin_sign_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/packs/1\n  method: post\n  operationId: buy_pack_1_v1_packs_1_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/packs/5\n  method: post\n  operationId: buy_pack_5_v1_packs_5_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/packs/20\n  method: post\n  operationId: buy_pack_20_v1_packs_20_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/packs/100\n  method: post\n  operationId: buy_pack_100_v1_packs_100_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/free\n  method: post\n  operationId: free_key_v1_keys_free_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: llms_llms_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/safetocall-xyz/agentic-access/safetocall-xyz-agentic-access.yml
summary_line: 31 operations · 11 acting
tags:
- Company
- Blockchain
- Smart Contracts
- Security
- Risk Management
- AI Agents
- MCP
- x402
- Web3
- Cryptocurrency
---
