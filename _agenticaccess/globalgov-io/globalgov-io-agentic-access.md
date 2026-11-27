---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: globalgov-io-agencies-api-openapi.yml
  format: yaml
  label: GlobalGov Agencies API
  slug: globalgov-io-agencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globalgov-io/openapi/globalgov-io-agencies-api-openapi.yml
- filename: globalgov-io-awards-api-openapi.yml
  format: yaml
  label: GlobalGov Awards API
  slug: globalgov-io-awards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globalgov-io/openapi/globalgov-io-awards-api-openapi.yml
- filename: globalgov-io-meta-api-openapi.yml
  format: yaml
  label: GlobalGov Meta API
  slug: globalgov-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globalgov-io/openapi/globalgov-io-meta-api-openapi.yml
- filename: globalgov-io-solicitations-api-openapi.yml
  format: yaml
  label: GlobalGov Solicitations API
  slug: globalgov-io-solicitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globalgov-io/openapi/globalgov-io-solicitations-api-openapi.yml
- filename: globalgov-io-vendors-api-openapi.yml
  format: yaml
  label: GlobalGov Vendors API
  slug: globalgov-io-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globalgov-io/openapi/globalgov-io-vendors-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GlobalGov Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'GlobalGov exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GlobalGov
provider_slug: globalgov-io
slug: globalgov-io-agentic-access
source_filename: globalgov-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/globalgov-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/solicitations\n  method: get\n  operationId: list_solicitations_v1_solicitations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/solicitations/{solicitation_id}\n  method: get\n  operationId: get_solicitation_v1_solicitations__solicitation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/awards\n  method: get\n  operationId: list_awards_v1_awards_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/awards/{award_id}\n  method: get\n  operationId: get_award_v1_awards__award_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vendors\n  method: get\n  operationId: list_vendors_v1_vendors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vendors/{vendor_id}\n  method: get\n  operationId: get_vendor_v1_vendors__vendor_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agencies\n  method: get\n\
  \  operationId: list_agencies_v1_agencies_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agencies/{agency_id}\n  method: get\n  operationId: get_agency_v1_agencies__agency_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ping\n  method: get\n  operationId: ping_v1_ping_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/globalgov-io/agentic-access/globalgov-io-agentic-access.yml
summary_line: 9 operations
tags:
- Government
- Procurement
- B2B
- Intelligence
- Platform
---
