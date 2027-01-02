---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 3
api_specs:
- filename: iip-co-il-company-api-openapi.yml
  format: yaml
  label: Aqua Flow Company API
  slug: iip-co-il-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iip-co-il/openapi/iip-co-il-company-api-openapi.yml
- filename: iip-co-il-contact-requests-api-openapi.yml
  format: yaml
  label: Aqua Flow Contact Requests API
  slug: iip-co-il-contact-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iip-co-il/openapi/iip-co-il-contact-requests-api-openapi.yml
- filename: iip-co-il-search-api-openapi.yml
  format: yaml
  label: Aqua Flow Search API
  slug: iip-co-il-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iip-co-il/openapi/iip-co-il-search-api-openapi.yml
- filename: iip-co-il-services-api-openapi.yml
  format: yaml
  label: Aqua Flow Services API
  slug: iip-co-il-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iip-co-il/openapi/iip-co-il-services-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Aqua Flow Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /contact-requests
operation_count: 4
overview: 'Aqua Flow exposes 4 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Aqua Flow
provider_slug: iip-co-il
slug: iip-co-il-agentic-access
source_filename: iip-co-il-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/iip-co-il-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 3\n    acting: 1\n  by_consequence:\n    read: 3\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /company\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /services\n  method: get\n  operationId: listServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchSite\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact-requests\n  method: post\n  operationId: createContactRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - leads.write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/iip-co-il/agentic-access/iip-co-il-agentic-access.yml
summary_line: 4 operations · 1 acting
tags:
- Company
- Water
- Filtration
- UV
- Israeli
---
