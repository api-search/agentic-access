---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 37
api_specs:
- filename: nibiashara-biz-africa-fx-data-api-openapi.yml
  format: yaml
  label: Ni Biashara Africa FX data API
  slug: nibiashara-biz-africa-fx-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibiashara-biz/openapi/nibiashara-biz-africa-fx-data-api-openapi.yml
- filename: nibiashara-biz-agent-identity-api-openapi.yml
  format: yaml
  label: Ni Biashara Agent identity API
  slug: nibiashara-biz-agent-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibiashara-biz/openapi/nibiashara-biz-agent-identity-api-openapi.yml
- filename: nibiashara-biz-discovery-api-openapi.yml
  format: yaml
  label: Ni Biashara Discovery API
  slug: nibiashara-biz-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibiashara-biz/openapi/nibiashara-biz-discovery-api-openapi.yml
- filename: nibiashara-biz-free-tools-api-openapi.yml
  format: yaml
  label: Ni Biashara Free tools API
  slug: nibiashara-biz-free-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibiashara-biz/openapi/nibiashara-biz-free-tools-api-openapi.yml
- filename: nibiashara-biz-services-api-openapi.yml
  format: yaml
  label: Ni Biashara Services API
  slug: nibiashara-biz-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibiashara-biz/openapi/nibiashara-biz-services-api-openapi.yml
consequence_counts:
  physical: 1
  read: 37
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Ni Biashara Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth2/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /free/shipping-handoff-us-ng
operation_count: 42
overview: 'Ni Biashara exposes 42 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 37 read, 3 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ni Biashara
provider_slug: nibiashara-biz
slug: nibiashara-biz-agentic-access
source_filename: nibiashara-biz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/agents.nibiashara.biz-openapi.json, openapi/nibiashara.biz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    connected: 37\n    acting: 5\n  by_consequence:\n    read: 37\n    physical: 1\n    write: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /shelf/fx-official\n  method: get\n  operationId: shelf_fx_official\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/fx-official-all\n  method: get\n  operationId: shelf_fx_official_all\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/fx-parallel\n  method: get\n  operationId: shelf_fx_parallel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/fx-parallel-history-24h\n  method: get\n  operationId: shelf_fx_parallel_history_24h\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/fx-parallel-history-7d\n  method: get\n  operationId: shelf_fx_parallel_history_7d\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/fx-africa-daily-brief\n  method: get\n  operationId: shelf_fx_africa_daily_brief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /shelf/carrier-authority-check\n  method: get\n  operationId: shelf_carrier_authority_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/carrier-safety-basics\n  method: get\n  operationId: shelf_carrier_safety_basics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/broker-authority-check\n  method: get\n  operationId: shelf_broker_authority_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/load-vet-pack\n  method: get\n  operationId: shelf_load_vet_pack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /shelf/sanctions-screen\n  method: get\n  operationId: shelf_sanctions_screen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/sanctions-wallet-screen\n  method: get\n  operationId: shelf_sanctions_wallet_screen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/diaspora-metro-snapshot\n  method: get\n  operationId: shelf_diaspora_metro_snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/shelf-pass-100\n  method: get\n  operationId: shelf_shelf_pass_100\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/tx-insurance-ce-check\n  method: get\n\
  \  operationId: shelf_tx_insurance_ce_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/tx-realestate-ce-check\n  method: get\n  operationId: shelf_tx_realestate_ce_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/swahili-localization-instant\n  method: get\n  operationId: shelf_swahili_localization_instant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/swahili-localization-500w\n  method: get\n  operationId: shelf_swahili_localization_500w\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/nb-flyer-design\n  method: get\n  operationId:\
  \ shelf_nb_flyer_design\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/nb-founder-consult-30\n  method: get\n  operationId: shelf_nb_founder_consult_30\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/nb-landing-page\n  method: get\n  operationId: shelf_nb_landing_page\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shelf/cloud-spend-report\n  method: get\n  operationId: shelf_cloud_spend_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api\n  method: get\n  operationId: api_root\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1\n  method: get\n  operationId: api_v1_root\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/fx/{pair}\n  method: get\n  operationId: fx_official_pair_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/fx\n  method: get\n  operationId: fx_official_all_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/parallel/{pair}\n  method: get\n  operationId: fx_parallel_pair_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/public\n  method: get\n  operationId:\
  \ publicStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog\n  method: get\n  operationId: catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402\n  method: get\n  operationId: well_known_x402\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp.json\n  method: get\n  operationId: mcp_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /free/shipping-estimate-us-ng\n  method: get\n  operationId: estimate_us_nigeria_shipping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /free/shipping-handoff-us-ng\n  method: post\n  operationId: prepare_us_nigeria_shipment_handoff\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /free/diaspora-business-listing\n  method: get\n  operationId: check_diaspora_business_listing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkout/{sku}\n  method: get\n  operationId: checkout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/identity\n  method: post\n  operationId: agent_identity\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth2/token\n  method: post\n  operationId: oauth2_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth2/revoke\n  method: post\n  operationId: oauth2_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n\
  - path: /agent/me\n  method: get\n  operationId: agent_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - shelves.identity\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/pass/link\n  method: post\n  operationId: agent_pass_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - shelves.pass\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api\n  method: get\n  operationId: api_root\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-commerce/catalog.json\n  method: get\n  operationId: catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nibiashara-biz/agentic-access/nibiashara-biz-agentic-access.yml
summary_line: 42 operations · 5 acting · 1 human-in-the-loop
tags:
- Company
- Automation
- Small Business
- Software-as-a-Service
- Africa
---
