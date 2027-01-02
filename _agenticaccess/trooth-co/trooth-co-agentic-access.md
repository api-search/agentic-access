---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 12
api_specs:
- filename: trooth-co-legal-api-openapi.yml
  format: yaml
  label: Trooth Legal API
  slug: trooth-co-legal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trooth-co/openapi/trooth-co-legal-api-openapi.yml
- filename: trooth-co-mobile-api-openapi.yml
  format: yaml
  label: Trooth Mobile API
  slug: trooth-co-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trooth-co/openapi/trooth-co-mobile-api-openapi.yml
- filename: trooth-co-network-api-openapi.yml
  format: yaml
  label: Trooth Network API
  slug: trooth-co-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trooth-co/openapi/trooth-co-network-api-openapi.yml
- filename: trooth-co-problems-api-openapi.yml
  format: yaml
  label: Trooth Problems API
  slug: trooth-co-problems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trooth-co/openapi/trooth-co-problems-api-openapi.yml
- filename: trooth-co-public-mesh-api-openapi.yml
  format: yaml
  label: Trooth Public Mesh API
  slug: trooth-co-public-mesh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trooth-co/openapi/trooth-co-public-mesh-api-openapi.yml
- filename: trooth-co-version-api-openapi.yml
  format: yaml
  label: Trooth Version API
  slug: trooth-co-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trooth-co/openapi/trooth-co-version-api-openapi.yml
consequence_counts:
  read: 12
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Trooth Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Trooth exposes 13 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Trooth
provider_slug: trooth-co
slug: trooth-co-agentic-access
source_filename: trooth-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/trooth-co-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 12\n    acting: 1\n  by_consequence:\n    read: 12\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/mobile/directory/search\n  method: get\n  operationId: get_api_mobile_directory_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mobile/directory/featured\n  method: get\n  operationId: get_api_mobile_directory_featured\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/mobile/directory/vendor/{slug}\n  method: get\n  operationId: get_api_mobile_directory_vendor_slug_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public-mesh/{handle}\n  method: get\n  operationId: get_api_public_mesh_handle_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/network/profile\n  method: get\n  operationId: get_api_network_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/network/search\n  method: get\n  operationId: get_api_network_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/network/batch\n\
  \  method: post\n  operationId: post_api_network_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/network/changes\n  method: get\n  operationId: get_api_network_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/network/changes/stream\n  method: get\n  operationId: get_api_network_changes_stream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/problems\n  method: get\n  operationId: get_api_problems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/network/suggest\n  method: get\n  operationId: get_api_network_suggest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/legal/{slug}\n  method: get\n  operationId: get_api_legal_slug_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/version\n  method: get\n  operationId: get_api_version\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/trooth-co/agentic-access/trooth-co-agentic-access.yml
summary_line: 13 operations · 1 acting
tags:
- Trust
- Infrastructure
- Cybersecurity
- Artificial Intelligence
- Data
---
