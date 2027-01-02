---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 9
api_specs:
- filename: danmedia-co-il-agency-api-openapi.yml
  format: yaml
  label: Dan Media Agency API
  slug: danmedia-co-il-agency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-agency-api-openapi.yml
- filename: danmedia-co-il-content-api-openapi.yml
  format: yaml
  label: Dan Media Content API
  slug: danmedia-co-il-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-content-api-openapi.yml
- filename: danmedia-co-il-inquiries-api-openapi.yml
  format: yaml
  label: Dan Media Inquiries API
  slug: danmedia-co-il-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-inquiries-api-openapi.yml
- filename: danmedia-co-il-jobs-api-openapi.yml
  format: yaml
  label: Dan Media Jobs API
  slug: danmedia-co-il-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-jobs-api-openapi.yml
- filename: danmedia-co-il-meta-api-openapi.yml
  format: yaml
  label: Dan Media Meta API
  slug: danmedia-co-il-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-meta-api-openapi.yml
- filename: danmedia-co-il-nlweb-api-openapi.yml
  format: yaml
  label: Dan Media NL Web API
  slug: danmedia-co-il-nlweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-nlweb-api-openapi.yml
consequence_counts:
  physical: 1
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Dan Media Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /inquiries
operation_count: 10
overview: 'Dan Media exposes 10 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Dan Media
provider_slug: danmedia-co-il
slug: danmedia-co-il-agentic-access
source_filename: danmedia-co-il-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: generated\nsource: openapi/danmedia-co-il-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 9\n    acting: 1\n  by_consequence:\n    read: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /services\n  method: get\n  operationId: listServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api\n- path: /pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api\n-\
  \ path: /case-studies\n  method: get\n  operationId: getCaseStudies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api\n- path: /search\n  method: get\n  operationId: searchSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api\n- path: /docs/search\n  method: get\n  operationId: searchDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api\n- path: /pages\n  method: get\n  operationId: getPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api\n- path: /inquiries\n  method: post\n  operationId: submitInquiry\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api\n- path: /jobs/{job_id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api\n- path: /\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api\n- path: /ask\n  method: get\n  operationId: nlwebAsk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n\
  \    - api\n"
source_yaml_url: https://artifacts.apis.io/danmedia-co-il/agentic-access/danmedia-co-il-agentic-access.yml
summary_line: 10 operations · 1 acting
tags:
- Shopify
- E-commerce
- Israel
- Agency
- Select Partner
---
