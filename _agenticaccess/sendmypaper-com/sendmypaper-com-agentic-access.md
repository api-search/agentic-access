---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 6
api_specs:
- filename: sendmypaper-com-enterprise-inquiries-api-openapi.yml
  format: yaml
  label: Sendpaper Enterprise Inquiries API
  slug: sendmypaper-com-enterprise-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmypaper-com/openapi/sendmypaper-com-enterprise-inquiries-api-openapi.yml
- filename: sendmypaper-com-letters-api-openapi.yml
  format: yaml
  label: Sendpaper Letters API
  slug: sendmypaper-com-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmypaper-com/openapi/sendmypaper-com-letters-api-openapi.yml
- filename: sendmypaper-com-orders-api-openapi.yml
  format: yaml
  label: Sendpaper Orders API
  slug: sendmypaper-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmypaper-com/openapi/sendmypaper-com-orders-api-openapi.yml
- filename: sendmypaper-com-postcards-api-openapi.yml
  format: yaml
  label: Sendpaper Postcards API
  slug: sendmypaper-com-postcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmypaper-com/openapi/sendmypaper-com-postcards-api-openapi.yml
- filename: sendmypaper-com-pricing-api-openapi.yml
  format: yaml
  label: Sendpaper Pricing API
  slug: sendmypaper-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmypaper-com/openapi/sendmypaper-com-pricing-api-openapi.yml
- filename: sendmypaper-com-products-api-openapi.yml
  format: yaml
  label: Sendpaper Products API
  slug: sendmypaper-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmypaper-com/openapi/sendmypaper-com-products-api-openapi.yml
consequence_counts:
  physical: 4
  read: 6
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Sendpaper Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{id}/pay
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{id}/pay
operation_count: 16
overview: 'Sendpaper exposes 16 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 6 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sendpaper
provider_slug: sendmypaper-com
slug: sendmypaper-com-agentic-access
source_filename: sendmypaper-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/sendmypaper-com-docs-openapi.json, openapi/sendmypaper-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 6\n    acting: 10\n  by_consequence:\n    read: 6\n    write: 6\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /postcards\n  method: post\n  operationId: createPostcard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /letters\n  method: post\n  operationId: createLetter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{id}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{id}/cancel\n  method: post\n  operationId: cancelOrder\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{id}/pay\n  method: post\n  operationId: payOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enterprise-inquiries\n  method: post\n  operationId: createEnterpriseInquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /postcards\n  method: post\n  operationId: createPostcard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /letters\n  method: post\n  operationId: createLetter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{id}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{id}/cancel\n  method: post\n  operationId: cancelOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{id}/pay\n  method: post\n  operationId: payOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enterprise-inquiries\n  method: post\n  operationId: createEnterpriseInquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sendmypaper-com/agentic-access/sendmypaper-com-agentic-access.yml
summary_line: 16 operations · 10 acting
tags:
- Company
- Artificial Intelligence
- Mail
- Automation
---
