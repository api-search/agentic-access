---
acting_count: 36
action_class_counts:
  acting: 36
  connected: 10
api_specs:
- filename: rightmark-ai-buyer-api-openapi.yml
  format: yaml
  label: Rightmark Buyer API
  slug: rightmark-ai-buyer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-buyer-api-openapi.yml
- filename: rightmark-ai-mcp-transport-api-openapi.yml
  format: yaml
  label: Rightmark MCP Transport API
  slug: rightmark-ai-mcp-transport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-mcp-transport-api-openapi.yml
- filename: rightmark-ai-owner-api-openapi.yml
  format: yaml
  label: Rightmark Owner API
  slug: rightmark-ai-owner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-owner-api-openapi.yml
- filename: rightmark-ai-public-api-openapi.yml
  format: yaml
  label: Rightmark Public API
  slug: rightmark-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-public-api-openapi.yml
- filename: rightmark-ai-scout-api-openapi.yml
  format: yaml
  label: Rightmark Scout API
  slug: rightmark-ai-scout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-scout-api-openapi.yml
- filename: rightmark-ai-worker-api-openapi.yml
  format: yaml
  label: Rightmark Worker API
  slug: rightmark-ai-worker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-worker-api-openapi.yml
consequence_counts:
  physical: 3
  read: 10
  write: 33
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Rightmark Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/mcp/tools/buyer_create_standing_order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/mcp/tools/buyer_messages_and_shared_files
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/mcp/tools/owner_confirm_or_submit_hitl
operation_count: 46
overview: 'Rightmark exposes 46 API operations that an AI agent could call, of which 36 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 33 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rightmark
provider_slug: rightmark-ai
slug: rightmark-ai-agentic-access
source_filename: rightmark-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/rightmark-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    acting: 36\n    connected: 10\n  by_consequence:\n    write: 33\n    read: 10\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpcCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/agent_get_passport\n  method: post\n  operationId: agent_get_passport\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - agent:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/tools/appraise_dataset\n  method: post\n  operationId: appraise_dataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/buyer_browse_catalog\n  method: post\n  operationId: buyer_browse_catalog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - buyer:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/buyer_create_standing_order\n  method: post\n  operationId:\
  \ buyer_create_standing_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - buyer:read\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/buyer_initiate_nda_or_agreement\n  method: post\n  operationId: buyer_initiate_nda_or_agreement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - profile:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/buyer_inspect_lot\n  method: post\n  operationId: buyer_inspect_lot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - buyer:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/buyer_manage_shortlist\n  method: post\n  operationId: buyer_manage_shortlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - buyer:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/buyer_messages_and_shared_files\n  method: post\n  operationId: buyer_messages_and_shared_files\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - buyer:read\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/buyer_prepare_offer_or_bid\n  method: post\n  operationId: buyer_prepare_offer_or_bid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - buyer:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/buyer_request_sample_or_terms\n  method: post\n  operationId: buyer_request_sample_or_terms\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - buyer:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/buyer_room_delivery_handoff\n  method: post\n\
  \  operationId: buyer_room_delivery_handoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - buyer:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/buyer_room_list_and_inspect\n  method: post\n  operationId: buyer_room_list_and_inspect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - buyer:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/buyer_room_request_access\n  method: post\n  operationId: buyer_room_request_access\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - buyer:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/fetch\n  method: post\n  operationId: fetch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/tools/get_account_status\n  method: post\n  operationId: get_account_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/tools/get_price_index\n  method: post\n  operationId: get_price_index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/tools/list_public_bounties\n  method: post\n  operationId: list_public_bounties\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/tools/owner_claim_scout_pool_or_share_card\n  method: post\n  operationId: owner_claim_scout_pool_or_share_card\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - owner:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/owner_configure_redaction_and_scope\n  method: post\n  operationId: owner_configure_redaction_and_scope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - owner:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/mcp/tools/owner_confirm_or_submit_hitl\n  method: post\n  operationId: owner_confirm_or_submit_hitl\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - owner:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/owner_list_submissions_and_timeline\n  method: post\n  operationId: owner_list_submissions_and_timeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - owner:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/owner_manage_submission_draft\n  method: post\n\
  \  operationId: owner_manage_submission_draft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - owner:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/owner_manage_verification_docs_and_messages\n  method: post\n  operationId: owner_manage_verification_docs_and_messages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - owner:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/owner_review_offers_and_deals\n  method: post\n  operationId: owner_review_offers_and_deals\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - owner:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/owner_submit_metadata_report\n  method: post\n  operationId: owner_submit_metadata_report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - owner:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/owner_vault_decide_findings\n  method: post\n  operationId: owner_vault_decide_findings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - owner:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/owner_vault_lifecycle_hitl\n  method: post\n  operationId: owner_vault_lifecycle_hitl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - owner:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/owner_vault_status_and_findings\n  method: post\n  operationId: owner_vault_status_and_findings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - owner:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/scout_crm_messages_and_files\n  method: post\n  operationId: scout_crm_messages_and_files\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - scout:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/scout_get_crm_deal\n  method: post\n  operationId: scout_get_crm_deal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - scout:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/scout_get_earnings_ledger\n  method: post\n  operationId: scout_get_earnings_ledger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - scout:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/mcp/tools/scout_get_referral_links\n  method: post\n  operationId: scout_get_referral_links\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - scout:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/scout_list_hot_data\n  method: post\n  operationId: scout_list_hot_data\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - scout:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/tools/scout_list_referrals\n  method: post\n  operationId: scout_list_referrals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - scout:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/tools/scout_manage_preferences_and_agreements\n\
  \  method: post\n  operationId: scout_manage_preferences_and_agreements\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - scout:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/scout_qualify_fit\n  method: post\n  operationId: scout_qualify_fit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - scout:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/scout_register_intro\n  method: post\n  operationId: scout_register_intro\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - scout:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/scout_submit_holding\n  method: post\n  operationId: scout_submit_holding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - scout:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/search\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/tools/start_onboarding\n  method: post\n  operationId: start_onboarding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/worker_claim_task\n  method: post\n  operationId: worker_claim_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent:worker\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/worker_heartbeat_task\n  method: post\n  operationId: worker_heartbeat_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent:worker\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/worker_list_available_tasks\n\
  \  method: post\n  operationId: worker_list_available_tasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - agent:worker\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/tools/worker_release_task\n  method: post\n  operationId: worker_release_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent:worker\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/tools/worker_submit_deliverable\n  method: post\n  operationId: worker_submit_deliverable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent:worker\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rightmark-ai/agentic-access/rightmark-ai-agentic-access.yml
summary_line: 46 operations · 36 acting
tags:
- Company
- AI Training Data
- Data Licensing
- Data Marketplace
- MCP
- Agents
- OAuth 2.1
---
