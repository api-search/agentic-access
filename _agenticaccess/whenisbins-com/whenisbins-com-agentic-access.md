---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 10
api_specs:
- filename: whenisbins-com-addresses-api-openapi.yml
  format: yaml
  label: WhenIsBins Addresses API
  slug: whenisbins-com-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-addresses-api-openapi.yml
- filename: whenisbins-com-calendar-url-api-openapi.yml
  format: yaml
  label: WhenIsBins Calendar Url API
  slug: whenisbins-com-calendar-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-calendar-url-api-openapi.yml
- filename: whenisbins-com-councils-api-openapi.yml
  format: yaml
  label: WhenIsBins Councils API
  slug: whenisbins-com-councils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-councils-api-openapi.yml
- filename: whenisbins-com-lookups-api-openapi.yml
  format: yaml
  label: WhenIsBins Lookups API
  slug: whenisbins-com-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-lookups-api-openapi.yml
- filename: whenisbins-com-schedules-api-openapi.yml
  format: yaml
  label: WhenIsBins Schedules API
  slug: whenisbins-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-schedules-api-openapi.yml
- filename: whenisbins-com-waste-types-api-openapi.yml
  format: yaml
  label: WhenIsBins Waste Types API
  slug: whenisbins-com-waste-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-waste-types-api-openapi.yml
consequence_counts:
  read: 10
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WhenIsBins Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'WhenIsBins exposes 11 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WhenIsBins
provider_slug: whenisbins-com
slug: whenisbins-com-agentic-access
source_filename: whenisbins-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/whenisbins-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 10\n    acting: 1\n  by_consequence:\n    read: 10\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /addresses\n  method: get\n  operationId: listAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookups\n  method: post\n  operationId: createLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lookups\n  method: options\n  operationId: preflightLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookups/{lookup_id}\n  method: get\n  operationId: getLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookups/{lookup_id}/wait\n  method: get\n  operationId: waitForLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calendar-url\n  method: get\n  operationId: getCalendarUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedules/{property_token}\n  method: get\n\
  \  operationId: getSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedules/uprn/{uprn}\n  method: get\n  operationId: getScheduleByUprn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedules/council/{gss}/{id}\n  method: get\n  operationId: getScheduleByCouncilId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /councils\n  method: get\n  operationId: listCouncils\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /waste-types\n  method: get\n  operationId: listWasteTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/whenisbins-com/agentic-access/whenisbins-com-agentic-access.yml
summary_line: 11 operations · 1 acting
tags:
- Company
- Bin Collection
- United Kingdom
- Waste
---
