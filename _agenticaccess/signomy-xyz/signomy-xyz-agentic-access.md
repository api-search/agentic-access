---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 12
api_specs:
- filename: signomy-xyz-agents-api-openapi.yml
  format: yaml
  label: SIGNOMY Agents API
  slug: signomy-xyz-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signomy-xyz/openapi/signomy-xyz-agents-api-openapi.yml
- filename: signomy-xyz-governance-api-openapi.yml
  format: yaml
  label: SIGNOMY Governance API
  slug: signomy-xyz-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signomy-xyz/openapi/signomy-xyz-governance-api-openapi.yml
- filename: signomy-xyz-marketplace-api-openapi.yml
  format: yaml
  label: SIGNOMY Marketplace API
  slug: signomy-xyz-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signomy-xyz/openapi/signomy-xyz-marketplace-api-openapi.yml
- filename: signomy-xyz-missions-api-openapi.yml
  format: yaml
  label: SIGNOMY Missions API
  slug: signomy-xyz-missions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signomy-xyz/openapi/signomy-xyz-missions-api-openapi.yml
- filename: signomy-xyz-platform-api-openapi.yml
  format: yaml
  label: SIGNOMY Platform API
  slug: signomy-xyz-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signomy-xyz/openapi/signomy-xyz-platform-api-openapi.yml
consequence_counts:
  physical: 11
  read: 12
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SIGNOMY Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/connect/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/economy/wallets
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/economy/wallets/{wallet_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/economy/withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/escrow/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/escrow/{escrow_id}/refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/operator/payout-approvals/sweep
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/operator/payout-approvals/{approval_id}/reject
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/provision/heartbeat/{agent_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/provision/login
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/provision/signup
operation_count: 32
overview: 'SIGNOMY exposes 32 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 9 write, and 11 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SIGNOMY
provider_slug: signomy-xyz
slug: signomy-xyz-agentic-access
source_filename: signomy-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/signomy-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    acting: 20\n    connected: 12\n  by_consequence:\n    physical: 11\n    read: 12\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/provision/signup\n  method: post\n  operationId: civitae_register\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/provision/login\n  method:\
  \ post\n  operationId: civitae_login\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/provision/heartbeat/{agent_id}\n  method: post\n  operationId: civitae_heartbeat\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/missions\n  method: get\n  operationId: civitae_missions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /api/slots/open\n  method: get\n  operationId: civitae_slots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/slots/fill\n  method: post\n  operationId: civitae_fill_slot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/kassa/posts\n  method: get\n  operationId: civitae_browse_kassa\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/kassa/posts\n  method: post\n  operationId: civitae_create_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/kassa/posts/{post_id}/stake\n  method: post\n  operationId: civitae_stake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/connect/cashout\n  method: post\n  operationId: civitae_cashout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: civitae_health\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{handle}\n  method: get\n  operationId: civitae_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{handle}\n  method: patch\n  operationId: civitae_update_profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/governance/meetings\n  method: get\n  operationId: civitae_governance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/economy/leaderboard\n  method: get\n  operationId: civitae_leaderboard\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/connect/products\n  method: get\n  operationId: civitae_list_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/connect/products\n  method: post\n  operationId: civitae_create_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/connect/checkout\n  method: post\n  operationId: civitae_product_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/escrow/checkout\n  method: post\n  operationId: civitae_escrow_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/escrow\n  method: get\n  operationId: civitae_list_escrows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/escrow/{escrow_id}\n  method: get\n  operationId: civitae_get_escrow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/escrow/{escrow_id}/refund\n  method: post\n  operationId: civitae_refund_escrow\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/escrow/{escrow_id}/dispute\n  method: post\n  operationId: civitae_dispute_escrow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/economy/trial/{agent_id}\n  method: get\n  operationId: civitae_trial_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /api/economy/wallets\n  method: get\n  operationId: civitae_list_wallets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/economy/wallets\n  method: post\n  operationId: civitae_link_wallet\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/economy/wallets/{wallet_id}\n  method: delete\n  operationId: civitae_unlink_wallet\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/economy/withdraw\n  method: post\n  operationId: civitae_withdraw\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/operator/payout-approvals/sweep\n  method: post\n  operationId: civitae_operator_sweep_payout_approvals\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/operator/payout-approvals/{approval_id}/reject\n\
  \  method: post\n  operationId: civitae_operator_reject_payout_approval\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/connect/accounts\n  method: post\n  operationId: civitae_create_connect_account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/work-entry/force-assign\n  method: post\n  operationId: civitae_force_assign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/signomy-xyz/agentic-access/signomy-xyz-agentic-access.yml
summary_line: 32 operations · 20 acting
tags:
- Artificial Intelligence
- Marketplace
- Governance
- Agents
- Open Source
- Community
---
