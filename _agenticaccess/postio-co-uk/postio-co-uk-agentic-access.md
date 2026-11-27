---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: postio-co-uk-address-api-openapi.yml
  format: yaml
  label: Postio Address API
  slug: postio-co-uk-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postio-co-uk/openapi/postio-co-uk-address-api-openapi.yml
- filename: postio-co-uk-email-api-openapi.yml
  format: yaml
  label: Postio Email API
  slug: postio-co-uk-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postio-co-uk/openapi/postio-co-uk-email-api-openapi.yml
- filename: postio-co-uk-other-api-openapi.yml
  format: yaml
  label: Postio Other API
  slug: postio-co-uk-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postio-co-uk/openapi/postio-co-uk-other-api-openapi.yml
- filename: postio-co-uk-phone-api-openapi.yml
  format: yaml
  label: Postio Phone API
  slug: postio-co-uk-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postio-co-uk/openapi/postio-co-uk-phone-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Postio Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Postio exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Postio
provider_slug: postio-co-uk
slug: postio-co-uk-agentic-access
source_filename: postio-co-uk-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /connect\n  method: get\n  operationId: getV1Connect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /address/search\n  method: get\n  operationId: getV1AddressSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /address/postcode/{postcode}\n  method: get\n  operationId: getV1AddressPostcodeByPostcode\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /address/udprn/{udprn}\n  method: get\n  operationId: getV1AddressUdprnByUdprn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/{address}\n  method: get\n  operationId: getV1EmailByAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /phone/{number}\n  method: get\n  operationId: getV1PhoneByNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/postio-co-uk/agentic-access/postio-co-uk-agentic-access.yml
summary_line: 6 operations
tags:
- Company
- United Kingdom
- Address
- Email
- Phone
- Validation
---
