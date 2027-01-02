---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 13
api_specs:
- filename: vaeo-com-au-admin-api-openapi.yml
  format: yaml
  label: Vaeo Admin API
  slug: vaeo-com-au-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-admin-api-openapi.yml
- filename: vaeo-com-au-export-csv-api-openapi.yml
  format: yaml
  label: Vaeo Export.csv API
  slug: vaeo-com-au-export-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-export-csv-api-openapi.yml
- filename: vaeo-com-au-login-api-openapi.yml
  format: yaml
  label: Vaeo Login API
  slug: vaeo-com-au-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-login-api-openapi.yml
- filename: vaeo-com-au-logout-api-openapi.yml
  format: yaml
  label: Vaeo Logout API
  slug: vaeo-com-au-logout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-logout-api-openapi.yml
- filename: vaeo-com-au-me-api-openapi.yml
  format: yaml
  label: Vaeo Me API
  slug: vaeo-com-au-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-me-api-openapi.yml
- filename: vaeo-com-au-region-api-openapi.yml
  format: yaml
  label: Vaeo Region API
  slug: vaeo-com-au-region-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-region-api-openapi.yml
- filename: vaeo-com-au-regions-api-openapi.yml
  format: yaml
  label: Vaeo Regions API
  slug: vaeo-com-au-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-regions-api-openapi.yml
- filename: vaeo-com-au-roaster-api-openapi.yml
  format: yaml
  label: Vaeo Roaster API
  slug: vaeo-com-au-roaster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-roaster-api-openapi.yml
- filename: vaeo-com-au-suburb-api-openapi.yml
  format: yaml
  label: Vaeo Suburb API
  slug: vaeo-com-au-suburb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-suburb-api-openapi.yml
- filename: vaeo-com-au-venue-api-openapi.yml
  format: yaml
  label: Vaeo Venue API
  slug: vaeo-com-au-venue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-venue-api-openapi.yml
consequence_counts:
  physical: 1
  read: 13
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vaeo Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/orders/{order_id}/send
operation_count: 17
overview: 'Vaeo exposes 17 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vaeo
provider_slug: vaeo-com-au
slug: vaeo-com-au-agentic-access
source_filename: vaeo-com-au-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/vaeo-com-au-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    acting: 4\n    connected: 13\n  by_consequence:\n    write: 3\n    read: 13\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/login\n  method: post\n  operationId: login_api_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/logout\n  method: post\n  operationId: logout_api_logout_post\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/me\n  method: get\n  operationId: me_api_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/regions\n  method: get\n  operationId: regions_api_regions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/region/{region}\n  method: get\n  operationId: region_api_region__region__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/suburb/{suburb}\n  method: get\n  operationId: suburb_api_suburb__suburb__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/suburb/{suburb}/sources\n  method: get\n  operationId: suburb_sources_api_suburb__suburb__sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/venue/{venue_id}\n  method: get\n  operationId: venue_api_venue__venue_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/venue/{venue_id}/attributes\n  method: post\n  operationId: set_attribute_api_venue__venue_id__attributes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/roaster/{roaster}\n  method: get\n  operationId: roaster_api_roaster__roaster__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/export.csv\n  method: get\n  operationId: export_api_export_csv_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/orders\n  method: get\n  operationId: orders_api_admin_orders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/costs\n  method: get\n  operationId: costs_api_admin_costs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/orders/{order_id}/read\n\
  \  method: get\n  operationId: read_order_api_admin_orders__order_id__read_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/orders/{order_id}/send\n  method: post\n  operationId: send_order_api_admin_orders__order_id__send_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/publishers\n  method: get\n  operationId: publishers_list_api_admin_publishers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/bank\n  method: get\n  operationId: bank_overview_api_admin_bank_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vaeo-com-au/agentic-access/vaeo-com-au-agentic-access.yml
summary_line: 17 operations · 4 acting
tags:
- Artificial Intelligence
- Business Intelligence
- Marketing
- Australia
- Analytics
---
