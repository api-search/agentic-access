---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 16
api_specs:
- filename: verisgov-com-account-api-openapi.yml
  format: yaml
  label: VerisGov Account API
  slug: verisgov-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-account-api-openapi.yml
- filename: verisgov-com-admin-api-openapi.yml
  format: yaml
  label: VerisGov Admin API
  slug: verisgov-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-admin-api-openapi.yml
- filename: verisgov-com-billing-api-openapi.yml
  format: yaml
  label: VerisGov Billing API
  slug: verisgov-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-billing-api-openapi.yml
- filename: verisgov-com-catalog-api-openapi.yml
  format: yaml
  label: VerisGov Catalog API
  slug: verisgov-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-catalog-api-openapi.yml
- filename: verisgov-com-changes-api-openapi.yml
  format: yaml
  label: VerisGov Changes API
  slug: verisgov-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-changes-api-openapi.yml
- filename: verisgov-com-deadlines-api-openapi.yml
  format: yaml
  label: VerisGov Deadlines API
  slug: verisgov-com-deadlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-deadlines-api-openapi.yml
- filename: verisgov-com-freshness-api-openapi.yml
  format: yaml
  label: VerisGov Freshness API
  slug: verisgov-com-freshness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-freshness-api-openapi.yml
- filename: verisgov-com-landscape-api-openapi.yml
  format: yaml
  label: VerisGov Landscape API
  slug: verisgov-com-landscape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-landscape-api-openapi.yml
- filename: verisgov-com-rhtp-api-openapi.yml
  format: yaml
  label: VerisGov Rhtp API
  slug: verisgov-com-rhtp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-rhtp-api-openapi.yml
- filename: verisgov-com-rollup-api-openapi.yml
  format: yaml
  label: VerisGov Rollup API
  slug: verisgov-com-rollup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-rollup-api-openapi.yml
- filename: verisgov-com-search-api-openapi.yml
  format: yaml
  label: VerisGov Search API
  slug: verisgov-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-search-api-openapi.yml
- filename: verisgov-com-status-api-openapi.yml
  format: yaml
  label: VerisGov Status API
  slug: verisgov-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-status-api-openapi.yml
- filename: verisgov-com-verify-api-openapi.yml
  format: yaml
  label: VerisGov Verify API
  slug: verisgov-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-verify-api-openapi.yml
consequence_counts:
  physical: 1
  read: 16
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: VerisGov Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/account/keys/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
operation_count: 23
overview: 'VerisGov exposes 23 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 5 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VerisGov
provider_slug: verisgov-com
slug: verisgov-com-agentic-access
source_filename: verisgov-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/verisgov-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 16\n    acting: 7\n  by_consequence:\n    read: 16\n    write: 5\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/states\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/programs\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rhtp/states/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rhtp/states/{slug}/seal\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rhtp/states/{slug}/{section}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/landscape/programs/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/landscape/recipients/{slug}\n  method: get\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deadlines\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rollup\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/freshness\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /v1/verify/{artifact}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/keys\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/keys\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/account/keys/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/account/usage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/grant\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/customers\n  method: post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/checkout\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/webhook\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/verisgov-com/agentic-access/verisgov-com-agentic-access.yml
summary_line: 23 operations · 7 acting · 1 human-in-the-loop
tags:
- Government
- Data
- Intelligence
- Public Sector
- Veris Gov
---
