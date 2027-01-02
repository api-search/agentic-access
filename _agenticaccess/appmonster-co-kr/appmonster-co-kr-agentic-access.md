---
acting_count: 30
action_class_counts:
  acting: 30
  connected: 3
api_specs:
- filename: appmonster-co-kr-calendar-api-openapi.yml
  format: yaml
  label: Appmonster Calendar API
  slug: appmonster-co-kr-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-calendar-api-openapi.yml
- filename: appmonster-co-kr-delivery-api-openapi.yml
  format: yaml
  label: Appmonster Delivery API
  slug: appmonster-co-kr-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-delivery-api-openapi.yml
- filename: appmonster-co-kr-hwp-api-openapi.yml
  format: yaml
  label: Appmonster Hwp API
  slug: appmonster-co-kr-hwp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-hwp-api-openapi.yml
- filename: appmonster-co-kr-japan-api-openapi.yml
  format: yaml
  label: Appmonster Japan API
  slug: appmonster-co-kr-japan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-japan-api-openapi.yml
- filename: appmonster-co-kr-ofd-api-openapi.yml
  format: yaml
  label: Appmonster Ofd API
  slug: appmonster-co-kr-ofd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-ofd-api-openapi.yml
- filename: appmonster-co-kr-public-data-api-openapi.yml
  format: yaml
  label: Appmonster Public Data API
  slug: appmonster-co-kr-public-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-public-data-api-openapi.yml
- filename: appmonster-co-kr-requests-api-openapi.yml
  format: yaml
  label: Appmonster Requests API
  slug: appmonster-co-kr-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-requests-api-openapi.yml
- filename: appmonster-co-kr-trade-api-openapi.yml
  format: yaml
  label: Appmonster Trade API
  slug: appmonster-co-kr-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-trade-api-openapi.yml
- filename: appmonster-co-kr-usage-api-openapi.yml
  format: yaml
  label: Appmonster Usage API
  slug: appmonster-co-kr-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-usage-api-openapi.yml
- filename: appmonster-co-kr-world-api-openapi.yml
  format: yaml
  label: Appmonster World API
  slug: appmonster-co-kr-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-world-api-openapi.yml
consequence_counts:
  physical: 4
  read: 3
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Appmonster Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/tools/kr_apt_trades
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/tools/landed_cost
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/tools/landed_cost_rules
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/tools/ofd_invoice_fields
operation_count: 33
overview: 'Appmonster exposes 33 API operations that an AI agent could call, of which 30 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 26 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Appmonster
provider_slug: appmonster-co-kr
slug: appmonster-co-kr-agentic-access
source_filename: appmonster-co-kr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/appmonster-co-kr-kmcp-tools-openapi.yml, openapi/appmonster-co-kr-ok-agent-approval-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    acting: 30\n    connected: 3\n  by_consequence:\n    write: 26\n    physical: 4\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/tools/kr_list_holidays\n  method: post\n  operationId: kr_list_holidays\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/kr_is_business_day\n\
  \  method: post\n  operationId: kr_is_business_day\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/kr_add_business_days\n  method: post\n  operationId: kr_add_business_days\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/kr_tax_calendar\n  method: post\n  operationId: kr_tax_calendar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/kr_tax_rule\n  method: post\n  operationId: kr_tax_rule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/hwp_to_markdown\n  method: post\n  operationId: hwp_to_markdown\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/hwp_extract_tables\n  method: post\n  operationId: hwp_extract_tables\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/hwp_info\n  method: post\n  operationId: hwp_info\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/world_list_holidays\n  method: post\n  operationId: world_list_holidays\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/world_is_business_day\n  method: post\n  operationId: world_is_business_day\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/world_add_business_days\n  method: post\n  operationId: world_add_business_days\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/world_common_business_days\n  method: post\n  operationId: world_common_business_days\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/world_list_countries\n\
  \  method: post\n  operationId: world_list_countries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/ofd_to_text\n  method: post\n  operationId: ofd_to_text\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/ofd_invoice_fields\n  method: post\n  operationId: ofd_invoice_fields\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/ofd_info\n  method: post\n  operationId: ofd_info\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/landed_cost\n  method: post\n  operationId: landed_cost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/landed_cost_rules\n  method: post\n  operationId: landed_cost_rules\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/kr_check_business\n  method: post\n  operationId: kr_check_business\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/kr_holidays\n  method: post\n  operationId: kr_holidays\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/kr_search_address\n\
  \  method: post\n  operationId: kr_search_address\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/kr_address_english\n  method: post\n  operationId: kr_address_english\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/kr_apt_trades\n  method: post\n  operationId: kr_apt_trades\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/delivery_track_parcel\n  method: post\n  operationId: delivery_track_parcel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/delivery_track_many\n  method: post\n  operationId: delivery_track_many\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/delivery_list_carriers\n  method: post\n  operationId: delivery_list_carriers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/jp_fx_rate\n  method: post\n  operationId: jp_fx_rate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/jp_landed_cost\n  method: post\n  operationId: jp_landed_cost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/jp_listing_draft\n  method: post\n  operationId: jp_listing_draft\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/requests\n  method: post\n  operationId: createApprovalRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/requests\n  method: get\n  operationId: listPendingRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/requests/{id}\n  method: get\n  operationId: getApprovalRequest\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/appmonster-co-kr/agentic-access/appmonster-co-kr-agentic-access.yml
summary_line: 33 operations · 30 acting
tags:
- Company
- MCP
- AI Agents
- Human-in-the-loop
- Approvals
- South Korea
- E-Commerce
- App Development
- Holidays
- Business Days
---
