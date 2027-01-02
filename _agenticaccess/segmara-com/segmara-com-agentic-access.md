---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 27
api_specs:
- filename: segmara-com-public-api-openapi.yml
  format: yaml
  label: Segmara Public API
  slug: segmara-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segmara-com/openapi/segmara-com-public-api-openapi.yml
- filename: segmara-com-x402-api-openapi.yml
  format: yaml
  label: Segmara X402 API
  slug: segmara-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segmara-com/openapi/segmara-com-x402-api-openapi.yml
consequence_counts:
  read: 27
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Segmara Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'Segmara exposes 29 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Segmara
provider_slug: segmara-com
slug: segmara-com-agentic-access
source_filename: segmara-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/segmara-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 27\n    acting: 2\n  by_consequence:\n    read: 27\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/x402/sec-verdict\n  method: get\n  operationId: get_sec_verdict\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/insider-trades\n  method: get\n  operationId: get_insider_trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/company-financials\n\
  \  method: get\n  operationId: get_company_financials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/ipo-lockups\n  method: get\n  operationId: get_ipo_lockups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/form-d-filings\n  method: get\n  operationId: get_form_d_filings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/sec-filings\n  method: get\n  operationId: get_sec_filings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/sec-search\n  method: get\n  operationId: search_sec_edgar\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/ipos-this-week\n  method: get\n  operationId: get_ipos_this_week\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/s1-filings\n  method: get\n  operationId: get_s1_filings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/recent-ipos\n  method: get\n  operationId: get_recent_ipos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/top-holdings\n  method: get\n  operationId: get_top_holdings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/x402/company-profile\n  method: get\n  operationId: get_company_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/fund-nav\n  method: get\n  operationId: get_fund_nav\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/ipo-calendar\n  method: get\n  operationId: get_ipo_calendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/company-spreads\n  method: get\n  operationId: get_company_spreads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/company-overlap\n  method: get\n  operationId: get_company_overlap\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/index-snapshot\n  method: get\n  operationId: get_index_snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/research-brief\n  method: get\n  operationId: get_weekly_research_brief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/health\n  method: get\n  operationId: getSegmaraX402Health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/8k.json\n  method: get\n  operationId: get_live_8k_public_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/insiders.json\n  method: get\n  operationId: get_live_form4_public_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/form-d.json\n  method: get\n  operationId: get_live_formd_public_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/13f.json\n  method: get\n  operationId: get_live_13f_public_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/catalog\n  method: get\n  operationId: listSegmaraX402Catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/ipo-preview\n\
  \  method: get\n  operationId: previewSegmaraIpoFeeds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/alerts\n  method: get\n  operationId: listSegmaraTickerAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/alerts\n  method: post\n  operationId: createSegmaraTickerAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/alerts/{id}\n  method: delete\n  operationId: deleteSegmaraTickerAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/ticker-lookup\n  method: get\n  operationId: lookupSegmaraSecTicker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/segmara-com/agentic-access/segmara-com-agentic-access.yml
summary_line: 29 operations · 2 acting
tags:
- Company
- SEC EDGAR
- Financial Data
- Insider Trading
- IPOs
- MCP
- x402
- Investment Research
---
