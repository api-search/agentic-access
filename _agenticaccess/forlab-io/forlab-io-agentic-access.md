---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 18
api_specs:
- filename: forlab-io-analyze-api-openapi.yml
  format: yaml
  label: ForLab Geo API Analyze API
  slug: forlab-io-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-analyze-api-openapi.yml
- filename: forlab-io-capabilities-api-openapi.yml
  format: yaml
  label: ForLab Geo API Capabilities API
  slug: forlab-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-capabilities-api-openapi.yml
- filename: forlab-io-contains-api-openapi.yml
  format: yaml
  label: ForLab Geo API Contains API
  slug: forlab-io-contains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-contains-api-openapi.yml
- filename: forlab-io-countries-api-openapi.yml
  format: yaml
  label: ForLab Geo API Countries API
  slug: forlab-io-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-countries-api-openapi.yml
- filename: forlab-io-format-api-openapi.yml
  format: yaml
  label: ForLab Geo API Format API
  slug: forlab-io-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-format-api-openapi.yml
- filename: forlab-io-ip-api-openapi.yml
  format: yaml
  label: ForLab Geo API Ip API
  slug: forlab-io-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-ip-api-openapi.yml
- filename: forlab-io-meta-api-openapi.yml
  format: yaml
  label: ForLab Geo API Meta API
  slug: forlab-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-meta-api-openapi.yml
- filename: forlab-io-nearby-api-openapi.yml
  format: yaml
  label: ForLab Geo API Nearby API
  slug: forlab-io-nearby-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-nearby-api-openapi.yml
- filename: forlab-io-phone-api-openapi.yml
  format: yaml
  label: ForLab Geo API Phone API
  slug: forlab-io-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-phone-api-openapi.yml
- filename: forlab-io-places-api-openapi.yml
  format: yaml
  label: ForLab Geo API Places API
  slug: forlab-io-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-places-api-openapi.yml
- filename: forlab-io-postal-api-openapi.yml
  format: yaml
  label: ForLab Geo API Postal API
  slug: forlab-io-postal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-postal-api-openapi.yml
- filename: forlab-io-timezone-api-openapi.yml
  format: yaml
  label: ForLab Geo API Timezone API
  slug: forlab-io-timezone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-timezone-api-openapi.yml
- filename: forlab-io-health-api-openapi.yml
  format: yaml
  label: ForLab Geo API Health API
  slug: forlab-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-health-api-openapi.yml
- filename: forlab-io-openapi-json-api-openapi.yml
  format: yaml
  label: ForLab Geo API Openapi.json API
  slug: forlab-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-openapi-json-api-openapi.yml
consequence_counts:
  read: 18
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ForLab Geo API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'ForLab Geo API exposes 20 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ForLab Geo API
provider_slug: forlab-io
slug: forlab-io-agentic-access
source_filename: forlab-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/forlab-io-formatter-openapi.yml, openapi/forlab-io-geo-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 18\n    acting: 2\n  by_consequence:\n    read: 18\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/capabilities\n\
  \  method: get\n  operationId: capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/format\n  method: post\n  operationId: format\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analyze\n  method: post\n  operationId: analyze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meta\n  method: get\n  operationId: get_meta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries\n  method: get\n  operationId: list_countries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries/{cc}\n  method: get\n  operationId: get_country\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/places\n  method: get\n  operationId: list_places\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/places/{id}\n  method: get\n  operationId: get_place\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/places/{id}/boundary\n  method: get\n  operationId: get_place_boundary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contains\n  method: get\n  operationId: find_places_at_point\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/timezone\n  method: get\n  operationId: get_timezone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nearby\n  method: get\n  operationId: find_nearby_places\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/postal\n  method: get\n  operationId: lookup_postal_code\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/postal/nearby\n  method: get\n  operationId: find_nearby_postal_codes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/phone\n  method: get\n  operationId: validate_phone_number\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ip\n  method: get\n  operationId: get_caller_location\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/forlab-io/agentic-access/forlab-io-agentic-access.yml
summary_line: 20 operations · 2 acting
tags:
- Company
- Geocoding
- Geospatial
- Boundaries
- Time Zones
- Postal Codes
- Reference Data
- MCP
---
