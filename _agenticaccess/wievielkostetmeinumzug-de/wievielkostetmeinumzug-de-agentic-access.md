---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 12
api_specs:
- filename: wievielkostetmeinumzug-de-cbm-api-openapi.yml
  format: yaml
  label: WieVielKostetMeinUmzug.de Cbm API
  slug: wievielkostetmeinumzug-de-cbm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wievielkostetmeinumzug-de/openapi/wievielkostetmeinumzug-de-cbm-api-openapi.yml
- filename: wievielkostetmeinumzug-de-countries-api-openapi.yml
  format: yaml
  label: WieVielKostetMeinUmzug.de Countries API
  slug: wievielkostetmeinumzug-de-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wievielkostetmeinumzug-de/openapi/wievielkostetmeinumzug-de-countries-api-openapi.yml
- filename: wievielkostetmeinumzug-de-health-api-openapi.yml
  format: yaml
  label: WieVielKostetMeinUmzug.de Health API
  slug: wievielkostetmeinumzug-de-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wievielkostetmeinumzug-de/openapi/wievielkostetmeinumzug-de-health-api-openapi.yml
- filename: wievielkostetmeinumzug-de-leads-api-openapi.yml
  format: yaml
  label: WieVielKostetMeinUmzug.de Leads API
  slug: wievielkostetmeinumzug-de-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wievielkostetmeinumzug-de/openapi/wievielkostetmeinumzug-de-leads-api-openapi.yml
- filename: wievielkostetmeinumzug-de-partners-api-openapi.yml
  format: yaml
  label: WieVielKostetMeinUmzug.de Partners API
  slug: wievielkostetmeinumzug-de-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wievielkostetmeinumzug-de/openapi/wievielkostetmeinumzug-de-partners-api-openapi.yml
- filename: wievielkostetmeinumzug-de-pricing-api-openapi.yml
  format: yaml
  label: WieVielKostetMeinUmzug.de Pricing API
  slug: wievielkostetmeinumzug-de-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wievielkostetmeinumzug-de/openapi/wievielkostetmeinumzug-de-pricing-api-openapi.yml
- filename: wievielkostetmeinumzug-de-routes-api-openapi.yml
  format: yaml
  label: WieVielKostetMeinUmzug.de Routes API
  slug: wievielkostetmeinumzug-de-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wievielkostetmeinumzug-de/openapi/wievielkostetmeinumzug-de-routes-api-openapi.yml
- filename: wievielkostetmeinumzug-de-widget-api-openapi.yml
  format: yaml
  label: WieVielKostetMeinUmzug.de Widget API
  slug: wievielkostetmeinumzug-de-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wievielkostetmeinumzug-de/openapi/wievielkostetmeinumzug-de-widget-api-openapi.yml
consequence_counts:
  read: 12
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WieVielKostetMeinUmzug.de Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'WieVielKostetMeinUmzug.de exposes 14 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WieVielKostetMeinUmzug.de
provider_slug: wievielkostetmeinumzug-de
slug: wievielkostetmeinumzug-de-agentic-access
source_filename: wievielkostetmeinumzug-de-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/wievielkostetmeinumzug-de-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 12\n    acting: 2\n  by_consequence:\n    read: 12\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/partners\n  method: get\n  operationId: list_partners_v1_partners_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partners/{partner_id}\n  method: get\n  operationId: get_partner_v1_partners__partner_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/pricing/estimate\n  method: post\n  operationId: estimate_v1_pricing_estimate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routes/{slug}\n  method: get\n  operationId: get_route_v1_routes__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cbm/rooms\n  method: get\n  operationId: list_catalog_rooms_v1_cbm_rooms_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cbm/items\n  method: get\n  operationId: list_catalog_items_v1_cbm_items_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cbm/catalog/estimate\n\
  \  method: post\n  operationId: estimate_catalog_cbm_v1_cbm_catalog_estimate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cbm/estimate\n  method: post\n  operationId: estimate_cbm_v1_cbm_estimate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leads\n  method: post\n  operationId: create_lead_v1_leads_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/widget/estimate\n  method: post\n  operationId: widget_estimate_v1_widget_estimate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/countries\n  method: get\n  operationId: list_countries_v1_countries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries/{iso}/content\n  method: get\n  operationId: country_content_v1_countries__iso__content_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries/{iso}/immigration\n  method: get\n  operationId: country_immigration_v1_countries__iso__immigration_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId:\
  \ health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/wievielkostetmeinumzug-de/agentic-access/wievielkostetmeinumzug-de-agentic-access.yml
summary_line: 14 operations · 2 acting
tags:
- Company
- Moving
- Cost Calculator
- Directory
- Guides
---
