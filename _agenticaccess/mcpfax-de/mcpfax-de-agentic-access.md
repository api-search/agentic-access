---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: mcpfax-de-balance-api-openapi.yml
  format: yaml
  label: mcpfax Balance API
  slug: mcpfax-de-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpfax-de/openapi/mcpfax-de-balance-api-openapi.yml
- filename: mcpfax-de-contacts-api-openapi.yml
  format: yaml
  label: mcpfax Contacts API
  slug: mcpfax-de-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpfax-de/openapi/mcpfax-de-contacts-api-openapi.yml
- filename: mcpfax-de-fax-api-openapi.yml
  format: yaml
  label: mcpfax Fax API
  slug: mcpfax-de-fax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpfax-de/openapi/mcpfax-de-fax-api-openapi.yml
- filename: mcpfax-de-faxes-api-openapi.yml
  format: yaml
  label: mcpfax Faxes API
  slug: mcpfax-de-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpfax-de/openapi/mcpfax-de-faxes-api-openapi.yml
consequence_counts:
  physical: 3
  read: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: mcpfax Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /fax/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /fax/{fax_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /fax/{fax_id}/resend
operation_count: 9
overview: 'mcpfax exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 1 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: mcpfax
provider_slug: mcpfax-de
slug: mcpfax-de-agentic-access
source_filename: mcpfax-de-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/mcpfax-de-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 5\n    acting: 4\n  by_consequence:\n    read: 5\n    physical: 3\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /fax/price\n  method: post\n  operationId: getFaxPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fax\n- path: /fax/send\n  method: post\n  operationId: sendFax\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - fax\n- path: /fax/{fax_id}\n  method: get\n  operationId: getFaxStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fax\n- path: /fax/{fax_id}/resend\n  method: post\n  operationId: resendFax\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - fax\n- path: /fax/{fax_id}/cancel\n  method: post\n  operationId: cancelScheduledFax\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - fax\n- path: /faxes\n  method: get\n  operationId: getFaxHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fax\n- path: /contacts\n  method: get\n  operationId: findContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fax\n- path: /contacts\n  method: post\n  operationId: saveContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - fax\n- path: /balance\n  method: get\n  operationId: getAccountBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fax\n"
source_yaml_url: https://artifacts.apis.io/mcpfax-de/agentic-access/mcpfax-de-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Company
- Fax
- Online Fax
- MCP
- Messaging
- Communications
- Austria
---
