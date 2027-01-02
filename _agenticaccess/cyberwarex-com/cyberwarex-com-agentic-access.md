---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 65
api_specs:
- filename: cyberwarex-com-crypto-wallet-and-chain-data-api-openapi.yml
  format: yaml
  label: CyberWareX Crypto wallet and chain data API
  slug: cyberwarex-com-crypto-wallet-and-chain-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberwarex-com/openapi/cyberwarex-com-crypto-wallet-and-chain-data-api-openapi.yml
- filename: cyberwarex-com-dex-pool-price-volume-and-ohlc-api-openapi.yml
  format: yaml
  label: CyberWareX DEX pool price, volume and OHLC API
  slug: cyberwarex-com-dex-pool-price-volume-and-ohlc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberwarex-com/openapi/cyberwarex-com-dex-pool-price-volume-and-ohlc-api-openapi.yml
- filename: cyberwarex-com-domain-intel-api-openapi.yml
  format: yaml
  label: CyberWareX Domain Intel API
  slug: cyberwarex-com-domain-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberwarex-com/openapi/cyberwarex-com-domain-intel-api-openapi.yml
- filename: cyberwarex-com-email-check-for-agents-api-openapi.yml
  format: yaml
  label: CyberWareX Email check for agents API
  slug: cyberwarex-com-email-check-for-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberwarex-com/openapi/cyberwarex-com-email-check-for-agents-api-openapi.yml
- filename: cyberwarex-com-live-web-search-for-agents-api-openapi.yml
  format: yaml
  label: CyberWareX Live web search for agents API
  slug: cyberwarex-com-live-web-search-for-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberwarex-com/openapi/cyberwarex-com-live-web-search-for-agents-api-openapi.yml
- filename: cyberwarex-com-prompt-leak-canary-api-openapi.yml
  format: yaml
  label: CyberWareX Prompt Leak Canary API
  slug: cyberwarex-com-prompt-leak-canary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberwarex-com/openapi/cyberwarex-com-prompt-leak-canary-api-openapi.yml
- filename: cyberwarex-com-token-rug-and-honeypot-check-api-openapi.yml
  format: yaml
  label: CyberWareX Token rug and honeypot check API
  slug: cyberwarex-com-token-rug-and-honeypot-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberwarex-com/openapi/cyberwarex-com-token-rug-and-honeypot-check-api-openapi.yml
- filename: cyberwarex-com-transaction-preview-see-what-a-transaction-will-do-before-you-sign-api-openapi.yml
  format: yaml
  label: 'CyberWareX Transaction preview: see what a transaction will do before you sign API'
  slug: cyberwarex-com-transaction-preview-see-what-a-transaction-will-do-before-you-sign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberwarex-com/openapi/cyberwarex-com-transaction-preview-see-what-a-transaction-will-do-before-you-sign-api-openapi.yml
- filename: cyberwarex-com-wallet-portfolio-api-openapi.yml
  format: yaml
  label: CyberWareX Wallet portfolio API
  slug: cyberwarex-com-wallet-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberwarex-com/openapi/cyberwarex-com-wallet-portfolio-api-openapi.yml
- filename: cyberwarex-com-wallet-sanctions-and-scam-address-check-api-openapi.yml
  format: yaml
  label: CyberWareX Wallet sanctions and scam address check API
  slug: cyberwarex-com-wallet-sanctions-and-scam-address-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberwarex-com/openapi/cyberwarex-com-wallet-sanctions-and-scam-address-check-api-openapi.yml
- filename: cyberwarex-com-weather-for-agents-api-openapi.yml
  format: yaml
  label: CyberWareX Weather for agents API
  slug: cyberwarex-com-weather-for-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberwarex-com/openapi/cyberwarex-com-weather-for-agents-api-openapi.yml
- filename: cyberwarex-com-web-page-reader-and-telegram-search-for-agents-api-openapi.yml
  format: yaml
  label: CyberWareX Web page reader and Telegram search for agents API
  slug: cyberwarex-com-web-page-reader-and-telegram-search-for-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberwarex-com/openapi/cyberwarex-com-web-page-reader-and-telegram-search-for-agents-api-openapi.yml
- filename: cyberwarex-com-youtube-transcript-reader-for-agents-api-openapi.yml
  format: yaml
  label: CyberWareX YouTube transcript reader for agents API
  slug: cyberwarex-com-youtube-transcript-reader-for-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberwarex-com/openapi/cyberwarex-com-youtube-transcript-reader-for-agents-api-openapi.yml
consequence_counts:
  physical: 1
  read: 65
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: CyberWareX Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /safe-to-sign
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /validate
operation_count: 73
overview: 'CyberWareX exposes 73 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 65 read, 6 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CyberWareX
provider_slug: cyberwarex-com
slug: cyberwarex-com-agentic-access
source_filename: cyberwarex-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: generated\nsource: openapi/cyberwarex-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 73\n  by_action_class:\n    connected: 65\n    acting: 8\n  by_consequence:\n    read: 65\n    write: 6\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /air\n  method: get\n  operationId: weather_air_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /air\n  method: post\n  operationId: weather_air_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /answer\n  method: get\n  operationId: search_answer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance\n  method: get\n  operationId: chain-data_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch/meta\n  method: get\n  operationId: video-intel_batch_meta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch/transcript\n  method: get\n  operationId: video-intel_batch_transcript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /block\n\
  \  method: get\n  operationId: chain-data_block\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bundle\n  method: post\n  operationId: search_bundle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chain-data/token\n  method: get\n  operationId: chain-data_chain-data_token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company\n  method: get\n  operationId: web-access_company\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contents\n  method: get\n  operationId: search_contents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contract\n  method: get\n  operationId: defi-oracle_contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /current\n  method: get\n  operationId: weather_current_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /current\n  method: post\n  operationId: weather_current_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /decode\n  method: get\n  operationId: tx-sim_decode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /deployer\n  method: get\n  operationId: defi-oracle_deployer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /derivatives\n  method: get\n  operationId: chain-data_derivatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns\n  method: get\n  operationId: domain-intel_dns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ens\n  method: get\n  operationId: chain-data_ens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erc20-balance\n  method: get\n  operationId: chain-data_erc20-balance\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extract\n  method: get\n  operationId: web-access_extract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fetch\n  method: get\n  operationId: web-access_fetch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forecast\n  method: get\n  operationId: weather_forecast_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forecast\n  method: post\n  operationId: weather_forecast_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gas\n  method: get\n  operationId: chain-data_gas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /honeypot\n  method: get\n  operationId: defi-oracle_honeypot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meta\n  method: get\n  operationId: video-intel_meta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news\n  method: get\n  operationId: search_news\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ocr\n  method: get\n  operationId: web-access_ocr\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ohlc\n  method: get\n  operationId: market-data_ohlc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pdf\n  method: get\n  operationId: web-access_pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pool-price\n  method: get\n  operationId: market-data_pool-price\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pool-volume\n  method: get\n  operationId: market-data_pool-volume\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /portfolio\n  method: get\n  operationId: wallet-portfolio_portfolio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price\n  method: get\n  operationId: chain-data_price\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rdap\n  method: get\n  operationId: domain-intel_rdap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /risk\n  method: get\n  operationId: sanctions_risk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /risk/explain\n  method: get\n  operationId: defi-oracle_risk_explain\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /safe-to-sign\n  method: get\n  operationId: tx-sim_safe-to-sign_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /safe-to-sign\n  method: post\n  operationId: tx-sim_safe-to-sign_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /sample\n  method: get\n  operationId: leak-canary_sample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sanctions/screen\n  method: get\n  operationId: sanctions_sanctions_screen\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /score\n  method: get\n  operationId: domain-intel_score\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /score-batch\n  method: get\n  operationId: domain-intel_score-batch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screen\n  method: post\n  operationId: defi-oracle_screen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /screenshot\n  method: get\n  operationId: web-access_screenshot\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: search_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search-contents\n  method: get\n  operationId: search_search-contents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search-extract\n  method: get\n  operationId: search_search-extract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /simulate\n  method: get\n  operationId: tx-sim_simulate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /social\n  method: get\n  operationId: web-access_social\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ssl\n  method: get\n  operationId: domain-intel_ssl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /telegram\n  method: get\n  operationId: web-access_telegram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /telegram/check\n  method: get\n  operationId: web-access_telegram_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /telegram/search\n  method: get\n  operationId: web-access_telegram_search\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /template\n  method: get\n  operationId: defi-oracle_template\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token\n  method: get\n  operationId: defi-oracle_token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transcript\n  method: get\n  operationId: video-intel_transcript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tx\n  method: get\n  operationId: chain-data_tx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/age\n  method: get\n  operationId: defi-oracle_v1_age\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/canary/new\n  method: get\n  operationId: leak-canary_v1_canary_new\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/canary/report\n  method: get\n  operationId: leak-canary_v1_canary_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/identity/quick\n  method: get\n  operationId: defi-oracle_v1_identity_quick\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/identity/token\n  method: get\n  operationId: defi-oracle_v1_identity_token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/identity/wallet\n  method: get\n  operationId: defi-oracle_v1_identity_wallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/identity/x\n  method: get\n  operationId: defi-oracle_v1_identity_x\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/paper/backtest\n  method: get\n  operationId: defi-oracle_v1_paper_backtest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/risk/check\n  method: post\n  operationId: defi-oracle_v1_risk_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /validate\n  method: get\n  operationId: email_validate_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /validate\n  method: post\n  operationId: email_validate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /validate-batch\n  method: post\n  operationId: email_validate-batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verdict\n  method: get\n  operationId: defi-oracle_verdict\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallet\n  method: get\n  operationId: chain-data_wallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/cyberwarex-com/agentic-access/cyberwarex-com-agentic-access.yml
summary_line: 73 operations · 8 acting · 1 human-in-the-loop
tags:
- AI
- Automation
- WebSearch
- DataExtraction
- Payments
---
