---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 13
api_specs:
- filename: velliumandco-com-categories-api-openapi.yml
  format: yaml
  label: Vellium & Co Ltd Categories API
  slug: velliumandco-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velliumandco-com/openapi/velliumandco-com-categories-api-openapi.yml
- filename: velliumandco-com-changes-api-openapi.yml
  format: yaml
  label: Vellium & Co Ltd Changes API
  slug: velliumandco-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velliumandco-com/openapi/velliumandco-com-changes-api-openapi.yml
- filename: velliumandco-com-corrections-api-openapi.yml
  format: yaml
  label: Vellium & Co Ltd Corrections API
  slug: velliumandco-com-corrections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velliumandco-com/openapi/velliumandco-com-corrections-api-openapi.yml
- filename: velliumandco-com-retest-api-openapi.yml
  format: yaml
  label: Vellium & Co Ltd Retest API
  slug: velliumandco-com-retest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velliumandco-com/openapi/velliumandco-com-retest-api-openapi.yml
- filename: velliumandco-com-route-api-openapi.yml
  format: yaml
  label: Vellium & Co Ltd Route API
  slug: velliumandco-com-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velliumandco-com/openapi/velliumandco-com-route-api-openapi.yml
- filename: velliumandco-com-routes-api-openapi.yml
  format: yaml
  label: Vellium & Co Ltd Routes API
  slug: velliumandco-com-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velliumandco-com/openapi/velliumandco-com-routes-api-openapi.yml
- filename: velliumandco-com-search-api-openapi.yml
  format: yaml
  label: Vellium & Co Ltd Search API
  slug: velliumandco-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velliumandco-com/openapi/velliumandco-com-search-api-openapi.yml
- filename: velliumandco-com-seller-api-openapi.yml
  format: yaml
  label: Vellium & Co Ltd Seller API
  slug: velliumandco-com-seller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velliumandco-com/openapi/velliumandco-com-seller-api-openapi.yml
- filename: velliumandco-com-sellers-api-openapi.yml
  format: yaml
  label: Vellium & Co Ltd Sellers API
  slug: velliumandco-com-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velliumandco-com/openapi/velliumandco-com-sellers-api-openapi.yml
- filename: velliumandco-com-source-api-openapi.yml
  format: yaml
  label: Vellium & Co Ltd Source API
  slug: velliumandco-com-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velliumandco-com/openapi/velliumandco-com-source-api-openapi.yml
- filename: velliumandco-com-website-api-openapi.yml
  format: yaml
  label: Vellium & Co Ltd Website API
  slug: velliumandco-com-website-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velliumandco-com/openapi/velliumandco-com-website-api-openapi.yml
- filename: velliumandco-com-websites-api-openapi.yml
  format: yaml
  label: Vellium & Co Ltd Websites API
  slug: velliumandco-com-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velliumandco-com/openapi/velliumandco-com-websites-api-openapi.yml
consequence_counts:
  read: 13
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vellium & Co Ltd Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Vellium & Co Ltd exposes 14 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vellium & Co Ltd
provider_slug: velliumandco-com
slug: velliumandco-com-agentic-access
source_filename: velliumandco-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/velliumandco-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 13\n    acting: 1\n  by_consequence:\n    read: 13\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/seller\n  method: get\n  operationId: check_seller\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sellers\n  method: get\n  operationId: sellers_on_domain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method:\
  \ get\n  operationId: search_sellers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/categories\n  method: get\n  operationId: list_categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/website\n  method: get\n  operationId: check_website\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/websites\n  method: get\n  operationId: list_websites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/route\n  method: get\n  operationId: find_route\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/routes\n  method: get\n  operationId: list_routes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/source\n  method: get\n  operationId: catalogue_source\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/corrections\n  method: get\n  operationId: corrections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changes\n  method: get\n  operationId: changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/retest\n  method: get\n  operationId: retest_status\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/retest\n  method: post\n  operationId: ask_retest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/seller\n  method: get\n  operationId: paid_seller_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/velliumandco-com/agentic-access/velliumandco-com-agentic-access.yml
summary_line: 14 operations · 1 acting
tags:
- Company
- Data
- Testing
- Artificial Intelligence
- Transparency
---
