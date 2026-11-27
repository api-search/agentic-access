---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 5
api_specs:
- filename: nkodatalabs-com-meta-api-openapi.yml
  format: yaml
  label: NKO Data Labs Meta API
  slug: nkodatalabs-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nkodatalabs-com/openapi/nkodatalabs-com-meta-api-openapi.yml
- filename: nkodatalabs-com-patent-reality-check-api-openapi.yml
  format: yaml
  label: NKO Data Labs Patent Reality Check API
  slug: nkodatalabs-com-patent-reality-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nkodatalabs-com/openapi/nkodatalabs-com-patent-reality-check-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NKO Data Labs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/patent-reality-check/batch/checkout
operation_count: 8
overview: 'NKO Data Labs exposes 8 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NKO Data Labs
provider_slug: nkodatalabs-com
slug: nkodatalabs-com-agentic-access
source_filename: nkodatalabs-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nkodatalabs-com-patent-reality-check-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 5\n    acting: 3\n  by_consequence:\n    read: 5\n    write: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/patent-reality-check/health\n  method: get\n  operationId: health_v1_patent_reality_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/patent-reality-check/openapi.json\n  method: get\n  operationId: openapi_under_public_prefix_v1_patent_reality_check_openapi_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/patent-reality-check\n  method: post\n  operationId: single_check_v1_patent_reality_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/patent-reality-check/batch\n  method: post\n  operationId: free_batch_check_v1_patent_reality_check_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/patent-reality-check/batch/checkout\n  method: post\n  operationId: batch_checkout_v1_patent_reality_check_batch_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/patent-reality-check/batch/order/{order_id}\n  method: get\n  operationId: batch_order_status_v1_patent_reality_check_batch_order__order_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/patent-reality-check/pricing\n  method: get\n  operationId: pricing_v1_patent_reality_check_pricing_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nkodatalabs-com/agentic-access/nkodatalabs-com-agentic-access.yml
summary_line: 8 operations · 3 acting
tags:
- Data
- Industrial
- Geospatial
- Analytics
- Open Data
---
