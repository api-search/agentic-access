---
acting_count: 37
action_class_counts:
  acting: 37
  connected: 36
api_specs:
- filename: delynith-com-address-api-openapi.yml
  format: yaml
  label: Delynith Address API
  slug: delynith-com-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-address-api-openapi.yml
- filename: delynith-com-compliance-api-openapi.yml
  format: yaml
  label: Delynith Compliance API
  slug: delynith-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-compliance-api-openapi.yml
- filename: delynith-com-defi-api-openapi.yml
  format: yaml
  label: Delynith Defi API
  slug: delynith-com-defi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-defi-api-openapi.yml
- filename: delynith-com-evm-api-openapi.yml
  format: yaml
  label: Delynith Evm API
  slug: delynith-com-evm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-evm-api-openapi.yml
- filename: delynith-com-finance-api-openapi.yml
  format: yaml
  label: Delynith Finance API
  slug: delynith-com-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-finance-api-openapi.yml
- filename: delynith-com-fx-api-openapi.yml
  format: yaml
  label: Delynith Fx API
  slug: delynith-com-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-fx-api-openapi.yml
- filename: delynith-com-healthcare-api-openapi.yml
  format: yaml
  label: Delynith Healthcare API
  slug: delynith-com-healthcare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-healthcare-api-openapi.yml
- filename: delynith-com-market-api-openapi.yml
  format: yaml
  label: Delynith Market API
  slug: delynith-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-market-api-openapi.yml
- filename: delynith-com-news-api-openapi.yml
  format: yaml
  label: Delynith News API
  slug: delynith-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-news-api-openapi.yml
- filename: delynith-com-research-api-openapi.yml
  format: yaml
  label: Delynith Research API
  slug: delynith-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-research-api-openapi.yml
- filename: delynith-com-security-api-openapi.yml
  format: yaml
  label: Delynith Security API
  slug: delynith-com-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-security-api-openapi.yml
- filename: delynith-com-utility-api-openapi.yml
  format: yaml
  label: Delynith Utility API
  slug: delynith-com-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-utility-api-openapi.yml
- filename: delynith-com-x402-api-openapi.yml
  format: yaml
  label: Delynith X402 API
  slug: delynith-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-x402-api-openapi.yml
consequence_counts:
  read: 36
  write: 37
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Delynith Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 73
overview: 'Delynith exposes 73 API operations that an AI agent could call, of which 37 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 36 read and 37 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Delynith
provider_slug: delynith-com
slug: delynith-com-agentic-access
source_filename: delynith-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: generated\nsource: openapi/delynith-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 73\n  by_action_class:\n    connected: 36\n    acting: 37\n  by_consequence:\n    read: 36\n    write: 37\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/contract-risk\n  method: get\n  operationId: contract_risk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contract-risk\n  method: post\n  operationId: contract_risk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/token-risk\n  method: get\n  operationId: token_risk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/token-risk\n  method: post\n  operationId: token_risk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/preflight\n  method: get\n  operationId: preflight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/preflight\n  method: post\n  operationId: preflight_post\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calldata-risk\n  method: get\n  operationId: calldata_risk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calldata-risk\n  method: post\n  operationId: calldata_risk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/eip7702-risk\n  method: get\n  operationId: eip7702_risk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/eip7702-risk\n  method: post\n  operationId: eip7702_risk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/typed-data-risk\n  method: get\n  operationId: typed_data_risk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/typed-data-risk\n  method: post\n  operationId: typed_data_risk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/safe-risk\n  method: get\n  operationId:\
  \ safe_risk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/safe-risk\n  method: post\n  operationId: safe_risk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gas-fees\n  method: get\n  operationId: gas_fees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gas-fees\n  method: post\n  operationId: gas_fees_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pay-check\n  method: get\n  operationId: pay_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pay-check\n  method: post\n  operationId: pay_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/x402-check\n  method: get\n  operationId: x402_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/x402-check\n  method: post\n  operationId: x402_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/honeypot-check\n  method: get\n  operationId: check_honeypot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/honeypot-check\n  method: post\n  operationId: check_honeypot_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/approval-risk\n  method: get\n  operationId: approval_risk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/approval-risk\n  method:\
  \ post\n  operationId: approval_risk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/address-risk\n  method: get\n  operationId: address_risk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/address-risk\n  method: post\n  operationId: address_risk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domain-intel\n  method: get\n  operationId: domain_intel\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domain-intel\n  method: post\n  operationId: domain_intel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skill-scan\n  method: post\n  operationId: skill_scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mcp-audit\n  method: get\n  operationId: mcp_audit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/mcp-audit\n  method: post\n  operationId: mcp_audit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sanctions-check\n  method: get\n  operationId: sanctions_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sanctions-check\n  method: post\n  operationId: sanctions_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/weather\n  method: get\n  operationId: weather\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather\n  method: post\n  operationId: weather_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scrape-markdown\n  method: get\n  operationId: scrape_markdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scrape-markdown\n  method: post\n  operationId: scrape_markdown_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/company-enrich\n  method: get\n  operationId: company_enrich\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company-enrich\n  method: post\n  operationId: company_enrich_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usdc-blacklist\n  method: get\n  operationId: usdc_blacklist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usdc-blacklist\n  method: post\n  operationId: usdc_blacklist_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domain-ssl\n  method: get\n  operationId: domain_ssl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domain-ssl\n  method: post\n  operationId: domain_ssl_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domain-headers\n  method: get\n  operationId: domain_headers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domain-headers\n\
  \  method: post\n  operationId: domain_headers_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scrape-html\n  method: get\n  operationId: scrape_html\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scrape-html\n  method: post\n  operationId: scrape_html_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/token-price\n  method: get\n  operationId: token_price\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/token-price\n  method: post\n  operationId: token_price_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/defi-yields\n  method: get\n  operationId: defi_yields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/defi-yields\n  method: post\n  operationId: defi_yields_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/crypto-news\n  method: get\n  operationId: crypto_news\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crypto-news\n  method: post\n  operationId: crypto_news_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain-rpc\n  method: get\n  operationId: chain_rpc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain-rpc\n  method: post\n  operationId: chain_rpc_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cve-risk\n  method: get\n  operationId: cve_risk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cve-risk\n  method: post\n  operationId: cve_risk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/abi-decode\n  method: get\n  operationId: abi_decode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/abi-decode\n  method: post\n  operationId: abi_decode_post\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tx-decode\n  method: get\n  operationId: tx_decode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tx-decode\n  method: post\n  operationId: tx_decode_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fx-treasury\n  method: get\n  operationId: fx_treasury\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/fx-treasury\n  method: post\n  operationId: fx_treasury_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/address-standardize\n  method: get\n  operationId: address_standardize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/address-standardize\n  method: post\n  operationId: address_standardize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/author-search\n\
  \  method: get\n  operationId: author_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/author-search\n  method: post\n  operationId: author_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sec-edgar\n  method: get\n  operationId: sec_edgar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sec-edgar\n  method: post\n  operationId: sec_edgar_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fda-check\n  method: get\n  operationId: fda_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fda-check\n  method: post\n  operationId: fda_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/perp-funding\n  method: get\n  operationId: perp_funding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/perp-funding\n  method: post\n  operationId: perp_funding_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/delynith-com/agentic-access/delynith-com-agentic-access.yml
summary_line: 73 operations · 37 acting
tags:
- Company
- Blockchain
- Security
- Artificial Intelligence
- Payments
---
