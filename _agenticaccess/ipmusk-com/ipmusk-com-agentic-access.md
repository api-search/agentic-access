---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 13
api_specs:
- filename: ipmusk-com-locations-api-openapi.yml
  format: yaml
  label: IPMusk Locations API
  slug: ipmusk-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-locations-api-openapi.yml
- filename: ipmusk-com-me-api-openapi.yml
  format: yaml
  label: IPMusk Me API
  slug: ipmusk-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-me-api-openapi.yml
- filename: ipmusk-com-openapi-json-api-openapi.yml
  format: yaml
  label: IPMusk Openapi.json API
  slug: ipmusk-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-openapi-json-api-openapi.yml
- filename: ipmusk-com-orders-api-openapi.yml
  format: yaml
  label: IPMusk Orders API
  slug: ipmusk-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-orders-api-openapi.yml
- filename: ipmusk-com-plans-api-openapi.yml
  format: yaml
  label: IPMusk Plans API
  slug: ipmusk-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-plans-api-openapi.yml
- filename: ipmusk-com-products-api-openapi.yml
  format: yaml
  label: IPMusk Products API
  slug: ipmusk-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-products-api-openapi.yml
- filename: ipmusk-com-quotes-api-openapi.yml
  format: yaml
  label: IPMusk Quotes API
  slug: ipmusk-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-quotes-api-openapi.yml
- filename: ipmusk-com-residential-api-openapi.yml
  format: yaml
  label: IPMusk Residential API
  slug: ipmusk-com-residential-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-residential-api-openapi.yml
- filename: ipmusk-com-static-proxies-api-openapi.yml
  format: yaml
  label: IPMusk Static Proxies API
  slug: ipmusk-com-static-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-static-proxies-api-openapi.yml
- filename: ipmusk-com-tickets-api-openapi.yml
  format: yaml
  label: IPMusk Tickets API
  slug: ipmusk-com-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-tickets-api-openapi.yml
consequence_counts:
  physical: 4
  read: 13
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: IPMusk Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders/{orderId}/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/quotes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/static-proxies/renew
operation_count: 22
overview: 'IPMusk exposes 22 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 5 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: IPMusk
provider_slug: ipmusk-com
slug: ipmusk-com-agentic-access
source_filename: ipmusk-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/ipmusk-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 13\n    acting: 9\n  by_consequence:\n    read: 13\n    physical: 4\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/openapi.json\n  method: get\n  operationId: openapi_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products\n  method: get\n  operationId: products_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/plans\n\
  \  method: get\n  operationId: plans_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/locations\n  method: get\n  operationId: locations_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quotes\n  method: post\n  operationId: quotes_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me\n  method: get\n  operationId: me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /api/v1/residential/credentials\n  method: get\n  operationId: residential_credentials_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/residential/proxy-url\n  method: post\n  operationId: residential_proxy_url_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/residential/usage\n  method: get\n  operationId: residential_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/static-proxies\n  method: get\n  operationId: static_proxies_list\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/static-proxies/export\n  method: post\n  operationId: static_proxies_export\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/static-proxies/{proxyId}\n  method: get\n  operationId: static_proxies_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders\n  method: get\n  operationId: orders_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders\n  method: post\n  operationId: order_create\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{orderId}\n  method: get\n  operationId: orders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tickets\n  method: get\n  operationId: tickets_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tickets\n  method: post\n  operationId: tickets_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tickets/{ticketId}\n  method: get\n  operationId: tickets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tickets/{ticketId}/replies\n  method: post\n  operationId: tickets_reply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{orderId}/checkout\n  method: post\n  operationId: order_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/static-proxies/renew-quote\n  method: post\n  operationId: static_renew_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/static-proxies/renew\n  method: post\n  operationId: static_renew\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ipmusk-com/agentic-access/ipmusk-com-agentic-access.yml
summary_line: 22 operations · 9 acting
tags:
- Proxy
- Web Scraping
- Data Collection
- Developer Tools
---
