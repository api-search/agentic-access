---
acting_count: 215
action_class_counts:
  acting: 215
  connected: 85
api_specs:
- filename: tanod-dev-agentscan-api-openapi.yml
  format: yaml
  label: tanod-dev Agentscan API
  slug: tanod-dev-agentscan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-agentscan-api-openapi.yml
- filename: tanod-dev-chainpeek-api-openapi.yml
  format: yaml
  label: tanod-dev Chainpeek API
  slug: tanod-dev-chainpeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-chainpeek-api-openapi.yml
- filename: tanod-dev-dnspeek-api-openapi.yml
  format: yaml
  label: tanod-dev Dnspeek API
  slug: tanod-dev-dnspeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-dnspeek-api-openapi.yml
- filename: tanod-dev-findpeek-api-openapi.yml
  format: yaml
  label: tanod-dev Findpeek API
  slug: tanod-dev-findpeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-findpeek-api-openapi.yml
- filename: tanod-dev-imagepeek-api-openapi.yml
  format: yaml
  label: tanod-dev Imagepeek API
  slug: tanod-dev-imagepeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-imagepeek-api-openapi.yml
- filename: tanod-dev-mlpeek-api-openapi.yml
  format: yaml
  label: tanod-dev Mlpeek API
  slug: tanod-dev-mlpeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-mlpeek-api-openapi.yml
- filename: tanod-dev-pactlint-api-openapi.yml
  format: yaml
  label: tanod-dev Pactlint API
  slug: tanod-dev-pactlint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-pactlint-api-openapi.yml
- filename: tanod-dev-pdfpeek-api-openapi.yml
  format: yaml
  label: tanod-dev Pdfpeek API
  slug: tanod-dev-pdfpeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-pdfpeek-api-openapi.yml
- filename: tanod-dev-sitepeek-api-openapi.yml
  format: yaml
  label: tanod-dev Sitepeek API
  slug: tanod-dev-sitepeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-sitepeek-api-openapi.yml
- filename: tanod-dev-skypeek-api-openapi.yml
  format: yaml
  label: tanod-dev Skypeek API
  slug: tanod-dev-skypeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-skypeek-api-openapi.yml
- filename: tanod-dev-toolsniff-api-openapi.yml
  format: yaml
  label: tanod-dev Toolsniff API
  slug: tanod-dev-toolsniff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-toolsniff-api-openapi.yml
- filename: tanod-dev-txpeek-api-openapi.yml
  format: yaml
  label: tanod-dev Txpeek API
  slug: tanod-dev-txpeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-txpeek-api-openapi.yml
- filename: tanod-dev-utilpeek-api-openapi.yml
  format: yaml
  label: tanod-dev Utilpeek API
  slug: tanod-dev-utilpeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-utilpeek-api-openapi.yml
- filename: tanod-dev-weatherpeek-api-openapi.yml
  format: yaml
  label: tanod-dev Weatherpeek API
  slug: tanod-dev-weatherpeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-weatherpeek-api-openapi.yml
consequence_counts:
  physical: 16
  read: 85
  safety-critical: 4
  write: 195
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: tanod-dev Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/chain/approvals
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/chain/solana/token-safety
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/chain/token-safety
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/vehicle/recalls
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/chain/address-poisoning
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/chain/bolt11/decode
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/chain/counterparties
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/chain/drain-check
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/chain/erc20-transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/chain/pre-trade-check
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/chain/token-trades
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/chain/transfer-fees
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/chain/transfer-preflight
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/check/address
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/pdf/extract-pages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/solana/reward-yield
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/solana/token-trades
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/text/llm-extract
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/uuid
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/x402/receipt-check
operation_count: 300
overview: 'tanod-dev exposes 300 API operations that an AI agent could call, of which 215 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 85 read, 195 write, 16 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: tanod-dev
provider_slug: tanod-dev
slug: tanod-dev-agentic-access
source_filename: tanod-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/tanod-dev-agentscan-api-openapi.yml, openapi/tanod-dev-chainpeek-api-openapi.yml,\n  openapi/tanod-dev-dnspeek-api-openapi.yml, openapi/tanod-dev-findpeek-api-openapi.yml, openapi/tanod-dev-imagepeek-api-openapi.yml,\n  openapi/tanod-dev-mlpeek-api-openapi.yml, openapi/tanod-dev-pactlint-api-openapi.yml, openapi/tanod-dev-pdfpeek-api-openapi.yml,\n  openapi/tanod-dev-sitepeek-api-openapi.yml, openapi/tanod-dev-skypeek-api-openapi.yml, openapi/tanod-dev-toolsniff-api-openapi.yml,\n  openapi/tanod-dev-txpeek-api-openapi.yml, openapi/tanod-dev-utilpeek-api-openapi.yml, openapi/tanod-dev-weatherpeek-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 300\n  by_action_class:\n\
  \    connected: 85\n    acting: 215\n  by_consequence:\n    read: 85\n    write: 195\n    physical: 16\n    safety-critical: 4\n  human_in_the_loop_required: 4\noperations:\n- path: /v1/x402/pulse\n  method: get\n  operationId: get_x402_bazaar_pulse_today_no_params\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/x402/pulse\n  method: post\n  operationId: get_x402_bazaar_pulse_new_listings_demand_gaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/uptime\n  method: post\n  operationId: get_x402_mcp_endpoint_uptime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/uptime/bulk\n  method: post\n  operationId: get_x402_mcp_endpoint_uptime_bulk\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/x402/well-known-file\n  method: post\n  operationId: build_x402_well_known_file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/x402/edge-check\n  method: post\n  operationId: check_x402_edge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/x402/price-benchmark\n  method: post\n  operationId: x402_price_benchmark\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/x402/pay-test\n  method: post\n  operationId: x402_ping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/preflight\n  method: post\n  operationId: check_x402_endpoint_before_paying\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/x402/seller-report\n  method: post\n  operationId: x402_seller_report\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/x402/listing-audit\n  method: post\n  operationId: x402_listing_audit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mcp/check\n  method: post\n  operationId: check_mcp_server\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/x402/facilitators\n\
  \  method: post\n  operationId: get_x402_facilitator_support_and_changes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mcp/listing-audit\n  method: post\n  operationId: audit_mcp_listings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mcp/list-preflight\n  method: post\n  operationId: preflight_mcp_listing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/x402/repeat-demand\n  method: post\n  operationId: get_x402_endpoints_with_repeat_paying_demand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/x402/clients\n  method: post\n  operationId: identify_x402_client_by_user_agent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/web/agent-traffic\n  method: post\n  operationId: analyze_ai_agent_traffic_in_web_server_logs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apify/rules-check\n  method: post\n  operationId: check_apify_store_rules_for_actors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/x402/price-consistency\n  method: post\n  operationId: x402_price_consistency\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/query\n  method: post\n  operationId: search_x402_mcp_index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/history\n  method: post\n  operationId: get_x402_mcp_record_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/export\n  method: post\n  operationId: export_x402_mcp_index\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/delta\n  method: post\n  operationId: agent_index_delta\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/agents/bulk\n  method: post\n  operationId: download_x402_mcp_index_snapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/x402/payment-status\n  method: post\n  operationId: get_x402_payment_authorization_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/x402/receipt-check\n  method: post\n  operationId: check_x402_payment_receipt\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /v1/defi/funding\n  method: post\n  operationId: get_perp_funding_rates_hyperliquid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/ens\n  method: post\n  operationId: resolve_ens_name\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/calldata\n  method: post\n  operationId: decode_calldata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/token\n\
  \  method: post\n  operationId: get_token_info\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/balance\n  method: post\n  operationId: get_wallet_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/gas\n  method: post\n  operationId: get_gas_price\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/block\n  method: post\n  operationId: get_latest_block\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/price\n\
  \  method: post\n  operationId: get_token_price\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/tx\n  method: post\n  operationId: get_transaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/nft\n  method: post\n  operationId: lookup_nft_owner_token_uri\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/allowance\n  method: post\n  operationId: check_erc20_allowance\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/portfolio\n  method: post\n  operationId: get_wallet_portfolio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/quote\n  method: post\n  operationId: get_swap_quote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sanctions\n  method: post\n  operationId: screen_crypto_address_ofac_sanctions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/block-at\n  method: post\n  operationId: find_block_by_timestamp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/proxy\n  method: post\n  operationId: detect_proxy_contract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/ens-records\n  method: post\n  operationId: get_ens_records\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/logs\n  method: post\n  operationId: decode_transaction_event_logs\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/candles\n  method: post\n  operationId: get_crypto_ohlcv_price_candles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/nonce\n  method: post\n  operationId: get_account_transaction_count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/receipt\n  method: post\n  operationId: get_transaction_receipt_gas_status_logs_count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/events\n  method: post\n\
  \  operationId: query_contract_event_logs_by_block_range\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/call\n  method: post\n  operationId: call_smart_contract_read_only\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/estimate-gas\n  method: post\n  operationId: estimate_transaction_gas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/storage\n  method: post\n  operationId: read_contract_storage_slot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/erc1155-balance\n  method: post\n  operationId: get_erc1155_token_balance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/info\n  method: post\n  operationId: get_blockchain_chain_id_head_age_gas_price\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/erc20-transfers\n  method: post\n  operationId: list_erc20_token_transfers_for_address\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/block-number\n  method: post\n  operationId: get_latest_block_number_and_age\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/code\n  method: post\n  operationId: get_contract_bytecode_hash_proxy_7702\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/total-supply\n  method: post\n  operationId: get_erc20_total_supply\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/nft-owner\n  method: post\n  operationId: get_erc721_owner_and_token_uri\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/solana/balance\n  method: post\n  operationId: get_solana_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/solana/tokens\n  method: post\n  operationId: get_solana_token_balances\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /v1/solana/transaction\n  method: post\n  operationId: get_solana_transaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/solana/signatures\n  method: post\n  operationId: list_solana_transaction_signatures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/solana/account\n  method: post\n  operationId: get_solana_account_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/solana/token-info\n  method: post\n  operationId: get_solana_token_mint_info\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/defi/perps\n  method: post\n  operationId: list_perp_markets_hyperliquid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gas/base\n  method: get\n  operationId: get_base_gas_price\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/exchange-reserves\n  method: post\n  operationId: get_cex_exchange_reserves_inflow_outflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/defi/yields\n  method: post\n  operationId: get_defi_lending_yields_snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /v1/chain/token-trades\n  method: post\n  operationId: get_large_token_trades\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/defi/tvl\n  method: post\n  operationId: get_protocol_tvl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/defi/stablecoins\n  method: post\n  operationId: get_stablecoin_supply\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/defi/dex-volume\n  method: post\n  operationId: get_dex_volume\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/defi/fees\n  method: post\n  operationId: get_protocol_fees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/solana/token-trades\n  method: post\n  operationId: get_solana_token_trades_recent_buys_sells_buying\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/solana/reward-yield\n  method: post\n  operationId: check_solana_holder_reward_token_yield_payouts\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/transfer-fees\n  method: post\n  operationId: compare_stablecoin_transfer_fees\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/pre-trade-check\n  method: post\n  operationId: pre_trade_check\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/transfer-preflight\n  method: post\n  operationId: transfer_preflight\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/solana/token-price\n  method: post\n  operationId: get_solana_token_price_usd_mint_pool_liquidity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/defi/funding-spread\n  method: post\n  operationId: compare_perp_funding_hyperliquid_dydx\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/defi/funding-carry\n  method: post\n  operationId: funding_rate_arbitrage_opportunities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/near/account\n  method: post\n  operationId: get_near_account_balance_keys_contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/token-safety\n  method: post\n  operationId: check_token_honeypot_rug_pull\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/chain/token-honeypot\n  method: post\n  operationId: check_token_honeypot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/token-verdict\n  method: post\n  operationId: get_token_risk_verdict_summary_card\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /v1/chain/solana/token-safety\n  method: post\n  operationId: check_solana_token_safety_safe_rug_mint_freeze\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/check/url\n  method: post\n  operationId: check_phishing_url\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/check/url/batch\n  method: post\n  operationId: check_urls_phishing_scam_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sanctions/batch\n  method: post\n  operationId: screen_crypto_addresses_ofac_sanctions_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/address-poisoning\n  method: post\n  operationId: check_address_poisoning_before_transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/chain/approvals\n  method: post\n  operationId: audit_wallet_token_approvals\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/chain/drain-check\n  method: post\n  operationId: check_wallet_drain_pulled_transfers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/counterparties\n  method: post\n  operationId: wallet_counterparties\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/bolt11/decode\n  method: post\n  operationId: decode_lightning_bolt11_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nostr/decode\n  method: post\n  operationId: decode_nostr_npub_nip19_nip05\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/now\n  method: get\n  operationId: get_utc_time_and_base_block\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domain/inspect\n  method: post\n  operationId: get_dns_records\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rdap\n  method: post\n  operationId: whois_lookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email/verify\n  method: post\n  operationId: verify_email_address\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email/verification-code\n  method: post\n  operationId: extract_email_verification_code_otp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ip\n  method: post\n  operationId: lookup_ip_address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (92 KB total) ---\n# Full source: https://artifacts.apis.io/tanod-dev/agentic-access/tanod-dev-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/tanod-dev/agentic-access/tanod-dev-agentic-access.yml
summary_line: 300 operations · 215 acting · 4 human-in-the-loop
tags:
- Artificial Intelligence
- MCP
- Tools
- Finance
- Monitoring
---
