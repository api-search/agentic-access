---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 8
api_specs:
- filename: jointhestudentlife-com-cities-api-openapi.yml
  format: yaml
  label: Join the Student Life Cities API
  slug: jointhestudentlife-com-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jointhestudentlife-com/openapi/jointhestudentlife-com-cities-api-openapi.yml
- filename: jointhestudentlife-com-contact-api-openapi.yml
  format: yaml
  label: Join the Student Life Contact API
  slug: jointhestudentlife-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jointhestudentlife-com/openapi/jointhestudentlife-com-contact-api-openapi.yml
- filename: jointhestudentlife-com-deals-api-openapi.yml
  format: yaml
  label: Join the Student Life Deals API
  slug: jointhestudentlife-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jointhestudentlife-com/openapi/jointhestudentlife-com-deals-api-openapi.yml
- filename: jointhestudentlife-com-events-api-openapi.yml
  format: yaml
  label: Join the Student Life Events API
  slug: jointhestudentlife-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jointhestudentlife-com/openapi/jointhestudentlife-com-events-api-openapi.yml
- filename: jointhestudentlife-com-reports-api-openapi.yml
  format: yaml
  label: Join the Student Life Reports API
  slug: jointhestudentlife-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jointhestudentlife-com/openapi/jointhestudentlife-com-reports-api-openapi.yml
consequence_counts:
  physical: 1
  read: 8
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Join the Student Life Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/contact
operation_count: 10
overview: 'Join the Student Life exposes 10 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Join the Student Life
provider_slug: jointhestudentlife-com
slug: jointhestudentlife-com-agentic-access
source_filename: jointhestudentlife-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 8\n    acting: 2\n  by_consequence:\n    read: 8\n    physical: 1\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cities\n  method: get\n  operationId: searchCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cities/{slug}\n  method: get\n\
  \  operationId: getCityGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/{id}\n  method: get\n  operationId: getEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/partners\n  method: get\n  operationId: listPartnerDeals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /api/contact\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reports\n  method: post\n  operationId: createReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reports/{id}\n  method: get\n  operationId: getReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/jointhestudentlife-com/agentic-access/jointhestudentlife-com-agentic-access.yml
summary_line: 10 operations · 2 acting
tags:
- Community
- Education
- International
- Students
- Travel
---
