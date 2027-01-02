---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 21
api_specs:
- filename: moonshotlab1-com-dealers-api-openapi.yml
  format: yaml
  label: Moonshot Lab Dealers API
  slug: moonshotlab1-com-dealers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moonshotlab1-com/openapi/moonshotlab1-com-dealers-api-openapi.yml
- filename: moonshotlab1-com-estimates-api-openapi.yml
  format: yaml
  label: Moonshot Lab Estimates API
  slug: moonshotlab1-com-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moonshotlab1-com/openapi/moonshotlab1-com-estimates-api-openapi.yml
- filename: moonshotlab1-com-inventory-api-openapi.yml
  format: yaml
  label: Moonshot Lab Inventory API
  slug: moonshotlab1-com-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moonshotlab1-com/openapi/moonshotlab1-com-inventory-api-openapi.yml
- filename: moonshotlab1-com-meta-api-openapi.yml
  format: yaml
  label: Moonshot Lab Meta API
  slug: moonshotlab1-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moonshotlab1-com/openapi/moonshotlab1-com-meta-api-openapi.yml
- filename: moonshotlab1-com-rules-api-openapi.yml
  format: yaml
  label: Moonshot Lab Rules API
  slug: moonshotlab1-com-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moonshotlab1-com/openapi/moonshotlab1-com-rules-api-openapi.yml
- filename: moonshotlab1-com-saved-searches-api-openapi.yml
  format: yaml
  label: Moonshot Lab saved searches API
  slug: moonshotlab1-com-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moonshotlab1-com/openapi/moonshotlab1-com-saved-searches-api-openapi.yml
consequence_counts:
  physical: 1
  read: 21
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Moonshot Lab Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/listings/{listing_id}/payment-scenarios
operation_count: 29
overview: 'Moonshot Lab exposes 29 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 7 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Moonshot Lab
provider_slug: moonshotlab1-com
slug: moonshotlab1-com-agentic-access
source_filename: moonshotlab1-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/moonshotlab1-com-dealers-api-openapi.yml, openapi/moonshotlab1-com-estimates-api-openapi.yml,\n  openapi/moonshotlab1-com-inventory-api-openapi.yml, openapi/moonshotlab1-com-meta-api-openapi.yml,\n  openapi/moonshotlab1-com-rules-api-openapi.yml, openapi/moonshotlab1-com-saved-searches-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 21\n    acting: 8\n  by_consequence:\n    read: 21\n    physical: 1\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/coverage\n  method: get\n  operationId: coverage_v1_coverage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dealers\n  method: get\n  operationId: list_dealers_v1_dealers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hierarchy\n  method: get\n  operationId: hierarchy_v1_hierarchy_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/groups\n  method: get\n  operationId: list_groups_v1_groups_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dealers/{dealer_key}/inventory\n  method: get\n  operationId: dealer_inventory_v1_dealers__dealer_key__inventory_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/dealers/{dealer_key}\n  method: get\n  operationId: get_dealer_v1_dealers__dealer_key__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{location_id}\n  method: get\n  operationId: get_location_v1_locations__location_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/listings/{listing_id}/payment-scenarios\n  method: post\n  operationId: payment_scenarios_v1_listings__listing_id__payment_scenarios_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dealer-handoff\n\
  \  method: post\n  operationId: dealer_handoff_v1_dealer_handoff_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contact-request\n  method: post\n  operationId: contact_request_v1_contact_request_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/listings/{listing_id}/estimate-otd\n  method: get\n  operationId: estimate_otd_v1_listings__listing_id__estimate_otd_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/listings/{listing_id}/payment-estimate\n  method: get\n  operationId: payment_estimate_v1_listings__listing_id__payment_estimate_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/demo/trade-in-scenarios\n  method: get\n  operationId: trade_in_scenarios_v1_demo_trade_in_scenarios_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vehicles\n  method: get\n  operationId: search_vehicles_v1_vehicles_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vehicles/search\n  method: post\n  operationId: search_vehicles_post_v1_vehicles_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/searchable-fields\n  method: get\n  operationId: searchable_fields_v1_searchable_fields_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/listings/{listing_id}/price-breakdown\n  method: get\n  operationId: price_breakdown_v1_listings__listing_id__price_breakdown_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/listings/{listing_id}/media\n  method: get\n  operationId: listing_media_v1_listings__listing_id__media_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/listings/{listing_id}\n  method: get\n  operationId: get_listing_v1_listings__listing_id__get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: health_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/register\n  method: post\n  operationId: register_agent_v1_agents_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ontology\n  method: get\n  operationId: ontology_v1_ontology_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jurisdictions/{state}\n  method: get\n  operationId: get_jurisdiction_v1_jurisdictions__state__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/saved-searches\n  method: post\n  operationId: create_saved_search_v1_saved_searches_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/saved-searches/unsubscribe\n  method: post\n  operationId: unsubscribe_v1_saved_searches_unsubscribe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/saved-searches/unsubscribe\n  method: get\n  operationId: unsubscribe_v1_saved_searches_unsubscribe_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/saved-searches/{search_id}/matches\n  method: get\n  operationId: saved_search_matches_v1_saved_searches__search_id__matches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/saved-searches/{search_id}/renew\n  method: post\n  operationId: renew_saved_search_v1_saved_searches__search_id__renew_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/saved-searches/{search_id}\n  method: delete\n  operationId: cancel_saved_search_v1_saved_searches__search_id__delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/moonshotlab1-com/agentic-access/moonshotlab1-com-agentic-access.yml
summary_line: 29 operations · 8 acting
tags:
- Vehicles
- Demo
- Artificial Intelligence
- Synthetic
- Inventory
---
