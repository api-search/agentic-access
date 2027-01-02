---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 23
api_specs:
- filename: upserve-cashier-payments-api-openapi.yml
  format: yaml
  label: Upserve Cashier Payments API
  slug: upserve-cashier-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-cashier-payments-api-openapi.yml
- filename: upserve-categories-api-openapi.yml
  format: yaml
  label: Upserve Categories API
  slug: upserve-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-categories-api-openapi.yml
- filename: upserve-checks-api-openapi.yml
  format: yaml
  label: Upserve Checks API
  slug: upserve-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-checks-api-openapi.yml
- filename: upserve-day-parts-api-openapi.yml
  format: yaml
  label: Upserve Day Parts API
  slug: upserve-day-parts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-day-parts-api-openapi.yml
- filename: upserve-employees-api-openapi.yml
  format: yaml
  label: Upserve Employees API
  slug: upserve-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-employees-api-openapi.yml
- filename: upserve-items-api-openapi.yml
  format: yaml
  label: Upserve Items API
  slug: upserve-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-items-api-openapi.yml
- filename: upserve-menu-api-openapi.yml
  format: yaml
  label: Upserve Menu API
  slug: upserve-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-menu-api-openapi.yml
- filename: upserve-modifiers-api-openapi.yml
  format: yaml
  label: Upserve Modifiers API
  slug: upserve-modifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-modifiers-api-openapi.yml
- filename: upserve-orders-api-openapi.yml
  format: yaml
  label: Upserve Orders API
  slug: upserve-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-orders-api-openapi.yml
- filename: upserve-payment-auth-api-openapi.yml
  format: yaml
  label: Upserve Payment Auth API
  slug: upserve-payment-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-payment-auth-api-openapi.yml
- filename: upserve-refunds-api-openapi.yml
  format: yaml
  label: Upserve Refunds API
  slug: upserve-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-refunds-api-openapi.yml
- filename: upserve-tables-api-openapi.yml
  format: yaml
  label: Upserve Tables API
  slug: upserve-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-tables-api-openapi.yml
- filename: upserve-tax-api-openapi.yml
  format: yaml
  label: Upserve Tax API
  slug: upserve-tax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-tax-api-openapi.yml
- filename: upserve-timesheets-api-openapi.yml
  format: yaml
  label: Upserve Timesheets API
  slug: upserve-timesheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-timesheets-api-openapi.yml
- filename: upserve-trading-day-api-openapi.yml
  format: yaml
  label: Upserve Trading Day API
  slug: upserve-trading-day-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-trading-day-api-openapi.yml
- filename: upserve-zones-api-openapi.yml
  format: yaml
  label: Upserve Zones API
  slug: upserve-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-zones-api-openapi.yml
- filename: upserve-webhooks-api-openapi.yml
  format: yaml
  label: Upserve Webhooks API
  slug: upserve-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 23
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Upserve Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checks/{check_id}/payments.json
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /checks/{check_id}/payments/{payment_id}.json
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
operation_count: 33
overview: 'Upserve exposes 33 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 7 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Upserve
provider_slug: upserve
slug: upserve-agentic-access
source_filename: upserve-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/upserve-checks-openapi.yml, openapi/upserve-online-ordering-openapi.yml, openapi/upserve-pos-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    acting: 10\n    connected: 23\n  by_consequence:\n    write: 7\n    physical: 3\n    read: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /checks.json\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checks/{check_id}/close.json\n  method: post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checks/{check_id}/check_notes.json\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checks/{check_id}/payments.json\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /checks/{check_id}/payments/{payment_id}.json\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checks/{check_id}/discounts.json\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checks/{check_id}/items/{check_item_id}/discounts.json\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /menus/online_ordering/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories.json/{category_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /items.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items.json/{item_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items.json/{item_id}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modifiers.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modifiers.json/{modifier_id}\n  method: get\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modifiers.json/{modifier_id}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tax.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /zones.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /day_parts.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /day_parts.json/{day_part_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trading_days.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trading_days.json/{trading_day_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checks.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checks.json/{check_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_auth.json\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /refunds.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cashier_payments.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employees.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employees.json/{employee_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tables.json\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /timesheets.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /timesheets.json/{timesheet_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/upserve/agentic-access/upserve-agentic-access.yml
summary_line: 33 operations · 10 acting
tags:
- Company
- Restaurant
- Point-of-Sale
- Payments
- Hospitality
- Restaurant Analytics
- Online Ordering
---
