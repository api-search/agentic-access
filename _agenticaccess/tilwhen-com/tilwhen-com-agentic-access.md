---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: tilwhen-com-add-api-openapi.yml
  format: yaml
  label: tilwhen Add API
  slug: tilwhen-com-add-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilwhen-com/openapi/tilwhen-com-add-api-openapi.yml
- filename: tilwhen-com-badge-api-openapi.yml
  format: yaml
  label: tilwhen Badge API
  slug: tilwhen-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilwhen-com/openapi/tilwhen-com-badge-api-openapi.yml
- filename: tilwhen-com-business-days-api-openapi.yml
  format: yaml
  label: tilwhen Business Days API
  slug: tilwhen-com-business-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilwhen-com/openapi/tilwhen-com-business-days-api-openapi.yml
- filename: tilwhen-com-diff-api-openapi.yml
  format: yaml
  label: tilwhen Diff API
  slug: tilwhen-com-diff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilwhen-com/openapi/tilwhen-com-diff-api-openapi.yml
- filename: tilwhen-com-explain-api-openapi.yml
  format: yaml
  label: tilwhen Explain API
  slug: tilwhen-com-explain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilwhen-com/openapi/tilwhen-com-explain-api-openapi.yml
- filename: tilwhen-com-holidays-api-openapi.yml
  format: yaml
  label: tilwhen Holidays API
  slug: tilwhen-com-holidays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilwhen-com/openapi/tilwhen-com-holidays-api-openapi.yml
- filename: tilwhen-com-invoice-due-api-openapi.yml
  format: yaml
  label: tilwhen Invoice Due API
  slug: tilwhen-com-invoice-due-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilwhen-com/openapi/tilwhen-com-invoice-due-api-openapi.yml
- filename: tilwhen-com-next-occurrence-api-openapi.yml
  format: yaml
  label: tilwhen Next Occurrence API
  slug: tilwhen-com-next-occurrence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilwhen-com/openapi/tilwhen-com-next-occurrence-api-openapi.yml
- filename: tilwhen-com-oembed-api-openapi.yml
  format: yaml
  label: tilwhen Oembed API
  slug: tilwhen-com-oembed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilwhen-com/openapi/tilwhen-com-oembed-api-openapi.yml
- filename: tilwhen-com-parse-api-openapi.yml
  format: yaml
  label: tilwhen Parse API
  slug: tilwhen-com-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilwhen-com/openapi/tilwhen-com-parse-api-openapi.yml
- filename: tilwhen-com-subtract-api-openapi.yml
  format: yaml
  label: tilwhen Subtract API
  slug: tilwhen-com-subtract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilwhen-com/openapi/tilwhen-com-subtract-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: tilwhen Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'tilwhen exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: tilwhen
provider_slug: tilwhen-com
slug: tilwhen-com-agentic-access
source_filename: tilwhen-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/tilwhen-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/parse\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/add\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/subtract\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/diff\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/business-days\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invoice-due\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/next-occurrence\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/holidays\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/explain\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oembed\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/days-until/{target}.svg\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tilwhen-com/agentic-access/tilwhen-com-agentic-access.yml
summary_line: 11 operations
tags:
- Company
- Date
- Countdown
- Utilities
- Free
---
