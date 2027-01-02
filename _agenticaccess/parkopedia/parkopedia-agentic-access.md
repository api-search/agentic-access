---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 12
api_specs:
- filename: parkopedia-health-api-openapi.yml
  format: yaml
  label: Parkopedia Health API
  slug: parkopedia-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkopedia/openapi/parkopedia-health-api-openapi.yml
- filename: parkopedia-ingestor-api-api-openapi.yml
  format: yaml
  label: Parkopedia Ingestor API
  slug: parkopedia-ingestor-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkopedia/openapi/parkopedia-ingestor-api-api-openapi.yml
- filename: parkopedia-photos-api-openapi.yml
  format: yaml
  label: Parkopedia Photos API
  slug: parkopedia-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkopedia/openapi/parkopedia-photos-api-openapi.yml
consequence_counts:
  read: 12
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Parkopedia Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Parkopedia exposes 16 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Parkopedia
provider_slug: parkopedia
slug: parkopedia-agentic-access
source_filename: parkopedia-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/ppds-ingestor-dev.json, openapi/ppds-ingestor.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 4\n    connected: 12\n  by_consequence:\n    write: 4\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /{provider_name}\n  method: post\n  operationId: provider_endpoint__provider_name__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /photos/v1/{provider_name}\n  method: post\n  operationId:\
  \ photo_endpoint_photos_v1__provider_name__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/live\n  method: get\n  operationId: health_check_health_live_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /functional-health\n  method: get\n  operationId: functional_health_check_functional_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /health/functional-health\n  method: get\n  operationId: functional_health_check_health_functional_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/core-dependencies\n  method: get\n  operationId: _core_dependencies_check_health_core_dependencies_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/validate-deployment\n  method: get\n  operationId: _validate_deployment_check_health_validate_deployment_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{provider_name}\n  method: post\n  operationId: provider_endpoint__provider_name__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /photos/v1/{provider_name}\n  method: post\n  operationId: photo_endpoint_photos_v1__provider_name__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/live\n  method: get\n  operationId: health_check_health_live_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /functional-health\n  method: get\n  operationId: functional_health_check_functional_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/functional-health\n  method: get\n  operationId: functional_health_check_health_functional_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/core-dependencies\n  method: get\n  operationId: _core_dependencies_check_health_core_dependencies_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/validate-deployment\n  method: get\n  operationId: _validate_deployment_check_health_validate_deployment_get\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/parkopedia/agentic-access/parkopedia-agentic-access.yml
summary_line: 16 operations · 4 acting
tags:
- Parking
- Connected Vehicles
- Mobility
- Mapping
- Location Data
---
