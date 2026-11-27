---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 10
api_specs:
- filename: get-instamaps-com-around-a-place-api-openapi.yml
  format: yaml
  label: InstaMaps Around a place API
  slug: get-instamaps-com-around-a-place-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/get-instamaps-com/openapi/get-instamaps-com-around-a-place-api-openapi.yml
- filename: get-instamaps-com-ask-a-table-api-openapi.yml
  format: yaml
  label: InstaMaps Ask a table API
  slug: get-instamaps-com-ask-a-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/get-instamaps-com/openapi/get-instamaps-com-ask-a-table-api-openapi.yml
- filename: get-instamaps-com-facts-and-risk-api-openapi.yml
  format: yaml
  label: InstaMaps Facts and risk API
  slug: get-instamaps-com-facts-and-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/get-instamaps-com/openapi/get-instamaps-com-facts-and-risk-api-openapi.yml
- filename: get-instamaps-com-maps-api-openapi.yml
  format: yaml
  label: InstaMaps Maps API
  slug: get-instamaps-com-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/get-instamaps-com/openapi/get-instamaps-com-maps-api-openapi.yml
- filename: get-instamaps-com-measure-api-openapi.yml
  format: yaml
  label: InstaMaps Measure API
  slug: get-instamaps-com-measure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/get-instamaps-com/openapi/get-instamaps-com-measure-api-openapi.yml
- filename: get-instamaps-com-place-api-openapi.yml
  format: yaml
  label: InstaMaps Place API
  slug: get-instamaps-com-place-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/get-instamaps-com/openapi/get-instamaps-com-place-api-openapi.yml
- filename: get-instamaps-com-route-api-openapi.yml
  format: yaml
  label: InstaMaps Route API
  slug: get-instamaps-com-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/get-instamaps-com/openapi/get-instamaps-com-route-api-openapi.yml
- filename: get-instamaps-com-runs-and-jobs-api-openapi.yml
  format: yaml
  label: InstaMaps Runs and jobs API
  slug: get-instamaps-com-runs-and-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/get-instamaps-com/openapi/get-instamaps-com-runs-and-jobs-api-openapi.yml
consequence_counts:
  read: 10
  safety-critical: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: InstaMaps Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/plan_routes
operation_count: 20
overview: 'InstaMaps exposes 20 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 9 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: InstaMaps
provider_slug: get-instamaps-com
slug: get-instamaps-com-agentic-access
source_filename: get-instamaps-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/get-instamaps-com-around-a-place-api-openapi.yml, openapi/get-instamaps-com-ask-a-table-api-openapi.yml,\n  openapi/get-instamaps-com-facts-and-risk-api-openapi.yml, openapi/get-instamaps-com-maps-api-openapi.yml,\n  openapi/get-instamaps-com-measure-api-openapi.yml, openapi/get-instamaps-com-place-api-openapi.yml,\n  openapi/get-instamaps-com-route-api-openapi.yml, openapi/get-instamaps-com-runs-and-jobs-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 10\n    acting: 10\n  by_consequence:\n    read: 10\n    write: 9\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/find_nearby\n  method: post\n\
  \  operationId: find_nearby\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/find_official_places\n  method: post\n  operationId: find_official_places\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ask_table\n  method: post\n  operationId: ask_table\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/get_location_facts\n  method: post\n  operationId: get_location_facts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/get_area_risk\n\
  \  method: post\n  operationId: get_area_risk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/get_live_hazards\n  method: post\n  operationId: get_live_hazards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check_live_hazards\n  method: post\n  operationId: check_live_hazards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/render_map\n  method: post\n  operationId: render_map\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/update_map\n  method: post\n  operationId: update_map\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/get_map\n  method: post\n  operationId: get_map\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/delete_map\n  method: post\n  operationId: delete_map\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/filter_by_location\n  method: post\n  operationId: filter_by_location\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/get_road_distances\n  method: post\n  operationId: get_road_distances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/get_travel_time_area\n  method: post\n  operationId: get_travel_time_area\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/find_postcodes_in_radius\n  method: post\n  operationId: find_postcodes_in_radius\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geocode_batch\n  method: post\n  operationId: geocode_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/plan_routes\n  method: post\n  operationId: plan_routes\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/combine_runs\n  method: post\n  operationId: combine_runs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/get_job\n  method: post\n  operationId: get_job\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/write_to_sheet\n  method: post\n  operationId: write_to_sheet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/get-instamaps-com/agentic-access/get-instamaps-com-agentic-access.yml
summary_line: 20 operations · 10 acting · 1 human-in-the-loop
tags:
- Geocoding
- Mapping
- Route Planning
- Google Sheets Add-on
- Location Data
- Field Service Management
- Sales Territory
---
