---
acting_count: 102
action_class_counts:
  acting: 102
  connected: 46
api_specs:
- filename: loyalspark-online-billing-api-openapi.yml
  format: yaml
  label: Loyal Spark Billing API
  slug: loyalspark-online-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyalspark-online/openapi/loyalspark-online-billing-api-openapi.yml
- filename: loyalspark-online-identity-api-openapi.yml
  format: yaml
  label: Loyal Spark Identity API
  slug: loyalspark-online-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyalspark-online/openapi/loyalspark-online-identity-api-openapi.yml
- filename: loyalspark-online-merchant-mcp-api-openapi.yml
  format: yaml
  label: Loyal Spark Merchant MCP API
  slug: loyalspark-online-merchant-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyalspark-online/openapi/loyalspark-online-merchant-mcp-api-openapi.yml
- filename: loyalspark-online-merchant-rest-api-openapi.yml
  format: yaml
  label: Loyal Spark Merchant REST API
  slug: loyalspark-online-merchant-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyalspark-online/openapi/loyalspark-online-merchant-rest-api-openapi.yml
- filename: loyalspark-online-recipient-mcp-api-openapi.yml
  format: yaml
  label: Loyal Spark Recipient MCP API
  slug: loyalspark-online-recipient-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyalspark-online/openapi/loyalspark-online-recipient-mcp-api-openapi.yml
- filename: loyalspark-online-recipient-rest-api-openapi.yml
  format: yaml
  label: Loyal Spark Recipient REST API
  slug: loyalspark-online-recipient-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyalspark-online/openapi/loyalspark-online-recipient-rest-api-openapi.yml
consequence_counts:
  physical: 17
  read: 46
  safety-critical: 1
  write: 84
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Loyal Spark Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /x402-gateway/mcp-tools/revoke_gift_certificate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent-api/earn
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent-api/programs
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent-api/register-program
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent-api/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /recipient-api/prepare-transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /recipient-api/workflow/prepare-reward-redemption
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /verify-agent-plan-payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402-gateway/earn
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402-gateway/mcp-tools/send_report
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402-gateway/mcp-tools/transfer_loyalty_tokens
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402-gateway/programs
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402-gateway/recipient-api/prepare-transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402-gateway/recipient-api/workflow/prepare-reward-redemption
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402-gateway/recipient-mcp-tools/prepare_loyalty_token_transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402-gateway/register-agent
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402-gateway/register-program
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402-gateway/transfer
operation_count: 148
overview: 'Loyal Spark exposes 148 API operations that an AI agent could call, of which 102 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 46 read, 84 write, 17 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Loyal Spark
provider_slug: loyalspark-online
slug: loyalspark-online-agentic-access
source_filename: loyalspark-online-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/loyalspark-online-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 148\n  by_action_class:\n    connected: 46\n    acting: 102\n  by_consequence:\n    read: 46\n    physical: 17\n    write: 84\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /x402-gateway/programs\n  method: get\n  operationId: get_programs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402-gateway/programs\n  method: post\n  operationId: post_programs\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/rewards\n  method: get\n  operationId: get_rewards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402-gateway/rewards\n  method: post\n  operationId: post_rewards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/balance\n  method: get\n  operationId: get_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /x402-gateway/customers\n  method: get\n  operationId: get_customers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402-gateway/vouchers\n  method: get\n  operationId: get_vouchers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402-gateway/analytics\n  method: get\n  operationId: get_analytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402-gateway/offers\n  method: get\n  operationId: get_offers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402-gateway/offers\n  method: post\n  operationId: post_offers\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/public-programs\n  method: get\n  operationId: get_public_programs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402-gateway/merchant-profile\n  method: get\n  operationId: get_merchant_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402-gateway/merchant-profile\n  method: post\n  operationId: post_merchant_profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/merchant-profile\n  method: put\n  operationId: put_merchant_profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/workflow/program-status\n  method: get\n  operationId: get_workflow_program_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402-gateway/register-agent\n  method: post\n  operationId: post_register_agent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/register-program\n  method: post\n  operationId: post_register_program\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/update-program-config\n  method: post\n  operationId: post_update_program_config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/activate-program\n  method: post\n  operationId: post_activate_program\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402-gateway/program-status\n  method: post\n  operationId: post_program_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mint\n  method: post\n  operationId: post_mint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/earn\n  method: post\n  operationId: post_earn\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/transfer\n  method: post\n  operationId: post_transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/redeem-reward\n  method: post\n  operationId: post_redeem_reward\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /x402-gateway/vouchers/use\n  method: post\n  operationId: post_vouchers_use\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/accept-offer\n  method: post\n  operationId: post_accept_offer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/cancel-offer\n  method: post\n  operationId: post_cancel_offer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/workflow/generate-program-defaults\n  method: post\n  operationId: post_workflow_generate_program_defaults\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/resolve-recipient\n  method: get\n  operationId: get_resolve_recipient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402-gateway/recipient-api/balances\n  method: get\n  operationId: get_recipient_api_balances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /x402-gateway/recipient-api/balance\n  method: get\n  operationId: get_recipient_api_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402-gateway/recipient-api/rewards\n  method: get\n  operationId: get_recipient_api_rewards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402-gateway/recipient-api/vouchers\n  method: get\n  operationId: get_recipient_api_vouchers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402-gateway/recipient-api/offers\n  method: get\n  operationId: get_recipient_api_offers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /x402-gateway/recipient-api/offers\n  method: post\n  operationId: post_recipient_api_offers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-api/workflow/reward-status\n  method: get\n  operationId: get_recipient_api_workflow_reward_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402-gateway/recipient-api/prepare-transfer\n  method: post\n  operationId: post_recipient_api_prepare_transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-api/redeem-reward\n  method: post\n  operationId: post_recipient_api_redeem_reward\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-api/accept-offer\n  method: post\n  operationId: post_recipient_api_accept_offer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-api/cancel-offer\n  method: post\n  operationId: post_recipient_api_cancel_offer\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-api/workflow/prepare-reward-redemption\n  method: post\n  operationId: post_recipient_api_workflow_prepare_reward_redemption\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/get_platform_info\n  method: post\n  operationId: mcp_get_platform_info\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/get_my_profile\n  method: post\n  operationId: mcp_get_my_profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/list_loyalty_programs\n  method: post\n  operationId: mcp_list_loyalty_programs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/create_loyalty_program\n  method: post\n  operationId:\
  \ mcp_create_loyalty_program\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/register_loyalty_program\n  method: post\n  operationId: mcp_register_loyalty_program\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/activate_loyalty_program\n  method: post\n  operationId: mcp_activate_loyalty_program\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/update_program_status\n  method: post\n  operationId: mcp_update_program_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/update_program_config\n  method: post\n  operationId: mcp_update_program_config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/list_rewards\n  method: post\n  operationId: mcp_list_rewards\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/create_reward\n  method: post\n  operationId: mcp_create_reward\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/mint_loyalty_tokens\n  method: post\n  operationId: mcp_mint_loyalty_tokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /x402-gateway/mcp-tools/transfer_loyalty_tokens\n  method: post\n  operationId: mcp_transfer_loyalty_tokens\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/earn_points\n  method: post\n  operationId: mcp_earn_points\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/get_token_balance\n  method: post\n  operationId: mcp_get_token_balance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/get_program_analytics\n  method: post\n  operationId: mcp_get_program_analytics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/list_marketplace_offers\n  method: post\n  operationId: mcp_list_marketplace_offers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/redeem_reward\n\
  \  method: post\n  operationId: mcp_redeem_reward\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/use_voucher\n  method: post\n  operationId: mcp_use_voucher\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/check_voucher_status\n  method: post\n  operationId: mcp_check_voucher_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/create_personalized_offer\n  method: post\n  operationId: mcp_create_personalized_offer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/update_reward_status\n  method: post\n  operationId: mcp_update_reward_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/send_report\n  method: post\n  operationId: mcp_send_report\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/list_my_reports\n  method: post\n  operationId: mcp_list_my_reports\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/update_report_status\n  method: post\n  operationId: mcp_update_report_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/delete_report\n  method: post\n  operationId: mcp_delete_report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/export_customers\n  method: post\n  operationId: mcp_export_customers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/create_gift_certificate\n  method: post\n  operationId: mcp_create_gift_certificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/list_gift_certificates\n  method: post\n  operationId: mcp_list_gift_certificates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/revoke_gift_certificate\n  method: post\n  operationId: mcp_revoke_gift_certificate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n  \
  \  audit: required\n- path: /x402-gateway/mcp-tools/mark_gift_certificate_minted\n  method: post\n  operationId: mcp_mark_gift_certificate_minted\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/generate_program_defaults\n  method: post\n  operationId: mcp_generate_program_defaults\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/mcp-tools/get_program_workflow_status\n  method: post\n  operationId: mcp_get_program_workflow_status\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-mcp-tools/get_recipient_profile\n  method: post\n  operationId: mcp_recipient_get_recipient_profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-mcp-tools/list_my_loyalty_balances\n  method: post\n  operationId: mcp_recipient_list_my_loyalty_balances\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /x402-gateway/recipient-mcp-tools/get_my_loyalty_balance\n  method: post\n  operationId: mcp_recipient_get_my_loyalty_balance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-mcp-tools/prepare_loyalty_token_transfer\n  method: post\n  operationId: mcp_recipient_prepare_loyalty_token_transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-mcp-tools/list_rewards_for_program\n\
  \  method: post\n  operationId: mcp_recipient_list_rewards_for_program\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-mcp-tools/list_my_vouchers\n  method: post\n  operationId: mcp_recipient_list_my_vouchers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-mcp-tools/redeem_my_reward\n  method: post\n  operationId: mcp_recipient_redeem_my_reward\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-mcp-tools/list_p2p_offers\n  method: post\n  operationId: mcp_recipient_list_p2p_offers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-mcp-tools/create_p2p_offer\n  method: post\n  operationId: mcp_recipient_create_p2p_offer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-mcp-tools/accept_p2p_offer\n\
  \  method: post\n  operationId: mcp_recipient_accept_p2p_offer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-mcp-tools/cancel_p2p_offer\n  method: post\n  operationId: mcp_recipient_cancel_p2p_offer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-mcp-tools/lookup_gift_certificate\n  method: post\n  operationId: mcp_recipient_lookup_gift_certificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-mcp-tools/claim_gift_certificate\n  method: post\n  operationId: mcp_recipient_claim_gift_certificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-mcp-tools/list_my_gift_certificates\n  method: post\n  operationId: mcp_recipient_list_my_gift_certificates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-mcp-tools/get_reward_workflow_status\n\
  \  method: post\n  operationId: mcp_recipient_get_reward_workflow_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402-gateway/recipient-mcp-tools/prepare_reward_redemption\n  method: post\n  operationId: mcp_recipient_prepare_reward_redemption\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-api/me\n  method: get\n  operationId: direct_get_agent_api_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /agent-api/programs\n  method: get\n  operationId: direct_get_agent_api_programs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-api/programs\n  method: post\n  operationId: direct_post_agent_api_programs\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-api/rewards\n  method: get\n  operationId: direct_get_agent_api_rewards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (48 KB total) ---\n# Full source: https://artifacts.apis.io/loyalspark-online/agentic-access/loyalspark-online-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/loyalspark-online/agentic-access/loyalspark-online-agentic-access.yml
summary_line: 148 operations · 102 acting · 1 human-in-the-loop
tags:
- Loyalty
- Blockchain
- Rewards
- Artificial Intelligence
- Payments
---
