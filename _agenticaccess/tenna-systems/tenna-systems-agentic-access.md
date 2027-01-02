---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 10
api_specs:
- filename: tenna-systems-aois-api-openapi.yml
  format: yaml
  label: Tenna Systems AOIs API
  slug: tenna-systems-aois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-aois-api-openapi.yml
- filename: tenna-systems-auth-api-openapi.yml
  format: yaml
  label: Tenna Systems Auth API
  slug: tenna-systems-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-auth-api-openapi.yml
- filename: tenna-systems-coverage-api-openapi.yml
  format: yaml
  label: Tenna Systems Coverage API
  slug: tenna-systems-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-coverage-api-openapi.yml
- filename: tenna-systems-geolocations-api-openapi.yml
  format: yaml
  label: Tenna Systems Geolocations API
  slug: tenna-systems-geolocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-geolocations-api-openapi.yml
- filename: tenna-systems-jams-api-openapi.yml
  format: yaml
  label: Tenna Systems Jams API
  slug: tenna-systems-jams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-jams-api-openapi.yml
- filename: tenna-systems-notams-api-openapi.yml
  format: yaml
  label: Tenna Systems NOTAMs API
  slug: tenna-systems-notams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-notams-api-openapi.yml
- filename: tenna-systems-spoofs-api-openapi.yml
  format: yaml
  label: Tenna Systems Spoofs API
  slug: tenna-systems-spoofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-spoofs-api-openapi.yml
- filename: tenna-systems-realtime-api-openapi.yml
  format: yaml
  label: Tenna Systems Realtime API
  slug: tenna-systems-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-realtime-api-openapi.yml
consequence_counts:
  read: 10
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tenna Systems Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Tenna Systems exposes 11 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tenna Systems
provider_slug: tenna-systems
slug: tenna-systems-agentic-access
source_filename: tenna-systems-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/tenna-systems-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 1\n    connected: 10\n  by_consequence:\n    write: 1\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/auth\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/aois\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/jams\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jams/tiles/{z}/{x}/{y}.mvt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jams/details/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jams/counts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spoofs/events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage/counts\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geolocations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/osint/notams\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data-availability\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tenna-systems/agentic-access/tenna-systems-agentic-access.yml
summary_line: 11 operations · 1 acting
tags:
- Company
- GNSS Interference
- GPS Jamming
- Spoofing Detection
- Electromagnetic Spectrum
- Defense
- Geospatial
- Signals Intelligence
---
