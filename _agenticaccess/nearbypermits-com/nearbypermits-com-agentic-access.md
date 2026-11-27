---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: nearbypermits-com-address-api-openapi.yml
  format: yaml
  label: Nearby Permits Address API
  slug: nearbypermits-com-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nearbypermits-com/openapi/nearbypermits-com-address-api-openapi.yml
- filename: nearbypermits-com-cities-api-openapi.yml
  format: yaml
  label: Nearby Permits Cities API
  slug: nearbypermits-com-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nearbypermits-com/openapi/nearbypermits-com-cities-api-openapi.yml
- filename: nearbypermits-com-near-api-openapi.yml
  format: yaml
  label: Nearby Permits Near API
  slug: nearbypermits-com-near-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nearbypermits-com/openapi/nearbypermits-com-near-api-openapi.yml
- filename: nearbypermits-com-permit-api-openapi.yml
  format: yaml
  label: Nearby Permits Permit API
  slug: nearbypermits-com-permit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nearbypermits-com/openapi/nearbypermits-com-permit-api-openapi.yml
- filename: nearbypermits-com-recent-api-openapi.yml
  format: yaml
  label: Nearby Permits Recent API
  slug: nearbypermits-com-recent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nearbypermits-com/openapi/nearbypermits-com-recent-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nearby Permits Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Nearby Permits exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nearby Permits
provider_slug: nearbypermits-com
slug: nearbypermits-com-agentic-access
source_filename: nearbypermits-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nearbypermits-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/cities\n  method: get\n  operationId: listCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/address\n  method: get\n  operationId: permitsAtAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/near\n  method: get\n  operationId: permitsNear\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/permit\n  method: get\n  operationId: getPermit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recent\n  method: get\n  operationId: recentPermits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nearbypermits-com/agentic-access/nearbypermits-com-agentic-access.yml
summary_line: 5 operations
tags:
- Permits
- Construction
---
