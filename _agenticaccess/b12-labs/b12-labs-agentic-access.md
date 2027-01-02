---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 8
api_specs:
- filename: b12-labs-capabilities-api-openapi.yml
  format: yaml
  label: b12 Labs Capabilities API
  slug: b12-labs-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-capabilities-api-openapi.yml
- filename: b12-labs-credits-api-openapi.yml
  format: yaml
  label: b12 Labs Credits API
  slug: b12-labs-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-credits-api-openapi.yml
- filename: b12-labs-health-api-openapi.yml
  format: yaml
  label: b12 Labs Health API
  slug: b12-labs-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-health-api-openapi.yml
- filename: b12-labs-ready-api-openapi.yml
  format: yaml
  label: b12 Labs Ready API
  slug: b12-labs-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-ready-api-openapi.yml
- filename: b12-labs-route-searches-api-openapi.yml
  format: yaml
  label: b12 Labs Route Searches API
  slug: b12-labs-route-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-route-searches-api-openapi.yml
- filename: b12-labs-synthesis-campaigns-api-openapi.yml
  format: yaml
  label: b12 Labs Synthesis Campaigns API
  slug: b12-labs-synthesis-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-synthesis-campaigns-api-openapi.yml
- filename: b12-labs-usage-api-openapi.yml
  format: yaml
  label: b12 Labs Usage API
  slug: b12-labs-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-usage-api-openapi.yml
consequence_counts:
  read: 8
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: b12 Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'b12 Labs exposes 12 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: b12 Labs
provider_slug: b12-labs
slug: b12-labs-agentic-access
source_filename: b12-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/b12-labs-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 8\n    acting: 4\n  by_consequence:\n    read: 8\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ready\n  method: get\n  operationId: ready_ready_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/capabilities\n  method: get\n  operationId:\
  \ capabilities_v1_capabilities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/route-searches\n  method: post\n  operationId: submit_route_search_v1_route_searches_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/route-searches\n  method: get\n  operationId: list_searches_v1_route_searches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/synthesis-campaigns\n  method: post\n  operationId: submit_campaign_v1_synthesis_campaigns_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/route-searches/quote\n  method: post\n  operationId: quote_search_v1_route_searches_quote_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/route-searches/{job_id}\n  method: get\n  operationId: get_search_v1_route_searches__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/route-searches/{job_id}/routes\n  method: get\n  operationId: get_search_routes_v1_route_searches__job_id__routes_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/route-searches/{job_id}/cancel\n  method: post\n  operationId: cancel_search_v1_route_searches__job_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credits\n  method: get\n  operationId: get_credits_v1_credits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: get_usage_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/b12-labs/agentic-access/b12-labs-agentic-access.yml
summary_line: 12 operations · 4 acting
tags:
- Company
- Artificial Intelligence
- Chemistry
- Lab Automation
- Drug Discovery
---
