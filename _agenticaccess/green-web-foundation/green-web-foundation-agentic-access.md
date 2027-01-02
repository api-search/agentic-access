---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 16
api_specs:
- filename: green-web-foundation-api-token-auth-api-openapi.yml
  format: yaml
  label: Green Web Foundation API Token Auth API
  slug: green-web-foundation-api-token-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-api-token-auth-api-openapi.yml
- filename: green-web-foundation-as-network-api-openapi.yml
  format: yaml
  label: Green Web Foundation AS Network API
  slug: green-web-foundation-as-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-as-network-api-openapi.yml
- filename: green-web-foundation-batch-api-openapi.yml
  format: yaml
  label: Green Web Foundation Batch API
  slug: green-web-foundation-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-batch-api-openapi.yml
- filename: green-web-foundation-data-api-openapi.yml
  format: yaml
  label: Green Web Foundation Data API
  slug: green-web-foundation-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-data-api-openapi.yml
- filename: green-web-foundation-greencheck-api-openapi.yml
  format: yaml
  label: Green Web Foundation Greencheck API
  slug: green-web-foundation-greencheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-greencheck-api-openapi.yml
- filename: green-web-foundation-greencheckmulti-api-openapi.yml
  format: yaml
  label: Green Web Foundation Greencheckmulti API
  slug: green-web-foundation-greencheckmulti-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-greencheckmulti-api-openapi.yml
- filename: green-web-foundation-ip-carbon-intensity-api-openapi.yml
  format: yaml
  label: Green Web Foundation IP Carbon Intensity API
  slug: green-web-foundation-ip-carbon-intensity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-ip-carbon-intensity-api-openapi.yml
- filename: green-web-foundation-ip-range-api-openapi.yml
  format: yaml
  label: Green Web Foundation IP Range API
  slug: green-web-foundation-ip-range-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-ip-range-api-openapi.yml
- filename: green-web-foundation-json-schema-api-openapi.yml
  format: yaml
  label: Green Web Foundation Json Schema API
  slug: green-web-foundation-json-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-json-schema-api-openapi.yml
- filename: green-web-foundation-validate-api-openapi.yml
  format: yaml
  label: Green Web Foundation Validate API
  slug: green-web-foundation-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-validate-api-openapi.yml
consequence_counts:
  read: 16
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Green Web Foundation Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'Green Web Foundation exposes 20 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Green Web Foundation
provider_slug: green-web-foundation
slug: green-web-foundation-agentic-access
source_filename: green-web-foundation-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/green-web-foundation-carbon-txt-openapi.yml, openapi/green-web-foundation-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 16\n    acting: 4\n  by_consequence:\n    read: 16\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/validate/file/\n  method: post\n  operationId: carbon_txt_web_api_validate_contents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/validate/url/\n  method: post\n  operationId: carbon_txt_web_api_validate_url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/validate/domain/\n  method: post\n  operationId: carbon_txt_web_api_validate_domain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/json_schema/\n  method: get\n  operationId: carbon_txt_web_api_get_json_schema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-token-auth/\n  method: post\n  operationId: api-token-auth_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/asns/\n  method: get\n  operationId: api_v3_asns_list\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/asns/{id}/\n  method: get\n  operationId: api_v3_asns_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/asns/{id}/\n  method: delete\n  operationId: api_v3_asns_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/batch/greencheck\n  method: post\n  operationId: api_v3_batch_greencheck_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/greencheck/\n  method: get\n  operationId: api_v3_greencheck_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/greencheck/{url}\n  method: get\n  operationId: api_v3_greencheck_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/ip-ranges/\n  method: get\n  operationId: api_v3_ip-ranges_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/ip-ranges/{id}/\n  method: get\n  operationId: api_v3_ip-ranges_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v3/ip-ranges/{id}/\n  method: delete\n  operationId: api_v3_ip-ranges_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/ip-to-co2intensity/\n  method: get\n  operationId: api_v3_ip-to-co2intensity_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/ip-to-co2intensity/{ip_to_check}\n  method: get\n  operationId: api_v3_ip-to-co2intensity_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/directory/\n  method: get\n  operationId: data_directory_list\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/hostingprovider/{id}\n  method: get\n  operationId: data_hostingprovider_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /greencheck/{url}\n  method: get\n  operationId: greencheck_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/greencheckmulti/{url_list}\n  method: get\n  operationId: v2_greencheckmulti_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/green-web-foundation/agentic-access/green-web-foundation-agentic-access.yml
summary_line: 20 operations · 4 acting
tags:
- Company
- Sustainability
- Green Hosting
- Carbon Emissions
- Climate
- Open Data
- Non-Profit
---
