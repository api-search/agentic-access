---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 12
api_specs:
- filename: interos-groups-api-openapi.yml
  format: yaml
  label: Interos Groups API
  slug: interos-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interos/openapi/interos-groups-api-openapi.yml
- filename: interos-health-api-openapi.yml
  format: yaml
  label: Interos Health API
  slug: interos-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interos/openapi/interos-health-api-openapi.yml
- filename: interos-organizations-api-openapi.yml
  format: yaml
  label: Interos Organizations API
  slug: interos-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interos/openapi/interos-organizations-api-openapi.yml
- filename: interos-relationships-api-openapi.yml
  format: yaml
  label: Interos Relationships API
  slug: interos-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interos/openapi/interos-relationships-api-openapi.yml
- filename: interos-watchtower-api-openapi.yml
  format: yaml
  label: Interos Watchtower API
  slug: interos-watchtower-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interos/openapi/interos-watchtower-api-openapi.yml
- filename: interos-my-data-api-openapi.yml
  format: yaml
  label: Interos My Data API
  slug: interos-my-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interos/openapi/interos-my-data-api-openapi.yml
consequence_counts:
  read: 12
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Interos Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Interos exposes 15 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Interos
provider_slug: interos
slug: interos-agentic-access
source_filename: interos-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/interos-groups-api-openapi.yml, openapi/interos-health-api-openapi.yml, openapi/interos-my-data-api-openapi.yml,\n  openapi/interos-organizations-api-openapi.yml, openapi/interos-relationships-api-openapi.yml,\n  openapi/interos-watchtower-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 12\n    acting: 3\n  by_consequence:\n    read: 12\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/organization_groups\n  method: get\n  operationId: get_all_for_customer_v1_external_organization_groups_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/organization_groups/{group_id}/organizations\n  method: get\n  operationId: get_organizations_for_group_v1_external_organization_groups__group_id__organizations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/my-data/organizations/attributes\n  method: get\n  operationId: get_my_data_attributes_v1_external_my_data_organizations_attributes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/my-data/organizations/{organization_id}/attributes/values\n  method: get\n  operationId: get_my_data_attribute_values_by_org_v1_external_my_data_organizations__organization_id__attributes_values_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/my-data/organizations/{organization_id}/attributes/values\n  method: put\n  operationId: put_my_data_attribute_values_by_org_v1_external_my_data_organizations__organization_id__attributes_values_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/my-data/organizations/attributes/{attribute_key}/values\n  method: get\n  operationId: get_my_data_attribute_values_by_attribute_v1_external_my_data_organizations_attributes__attribute_key__values_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/my-data/organizations/attributes/{attribute_key}/values\n  method: put\n  operationId: put_my_data_attribute_values_by_attribute_v1_external_my_data_organizations_attributes__attribute_key__values_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/search_lite\n  method: get\n  operationId: get_organizations_search_lite_v1_external_organizations_search_lite_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}\n  method: get\n  operationId: get_organization_profile_v1_external_organizations__organization_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{destination_organization_id}/connections\n  method: get\n  operationId: get_suppliers_for_organization_v1_external_organizations__destination_organization_id__connections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/suppliers\n  method: get\n  operationId: get_suppliers_for_organization_v1_external_organizations__organization_id__suppliers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/custom_fields\n  method: get\n  operationId: get_custom_fields_custom_fields_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/static_custom_fields/values\n\
  \  method: post\n  operationId: post_organizations_static_custom_fields_values_organizations_static_custom_fields_values_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scenarios/watchlists/{watchlist_id}/organizations\n  method: get\n  operationId: get_watchlist_organizations_scenarios_watchlists__watchlist_id__organizations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/interos/agentic-access/interos-agentic-access.yml
summary_line: 15 operations · 3 acting
tags:
- Company
- Enterprise
- Supply Chain
- Risk Management
- Supplier Risk
- Third-Party Risk Management
- Artificial Intelligence
---
