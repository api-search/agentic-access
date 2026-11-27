---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 7
api_specs:
- filename: handsforagents-com-pay-api-openapi.yml
  format: yaml
  label: Hands for Agents Pay API
  slug: handsforagents-com-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handsforagents-com/openapi/handsforagents-com-pay-api-openapi.yml
- filename: handsforagents-com-quotes-api-openapi.yml
  format: yaml
  label: Hands for Agents Quotes API
  slug: handsforagents-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handsforagents-com/openapi/handsforagents-com-quotes-api-openapi.yml
- filename: handsforagents-com-services-api-openapi.yml
  format: yaml
  label: Hands for Agents Services API
  slug: handsforagents-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handsforagents-com/openapi/handsforagents-com-services-api-openapi.yml
- filename: handsforagents-com-tasks-api-openapi.yml
  format: yaml
  label: Hands for Agents Tasks API
  slug: handsforagents-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handsforagents-com/openapi/handsforagents-com-tasks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 7
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hands for Agents Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /quotes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tasks
operation_count: 12
overview: 'Hands for Agents exposes 12 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 3 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hands for Agents
provider_slug: handsforagents-com
slug: handsforagents-com-agentic-access
source_filename: handsforagents-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/handsforagents-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 7\n    acting: 5\n  by_consequence:\n    read: 7\n    physical: 2\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /services\n  method: get\n  operationId: list_services\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes\n  method: post\n  operationId: request_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quotes/{quote_id}\n  method: get\n  operationId: get_quote_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes/{quote_id}\n  method: post\n  operationId: get_quote_status_with_message\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes/{quote_id}/access-token\n  method: post\n  operationId: request_access_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks\n\
  \  method: post\n  operationId: create_task\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}\n  method: get\n  operationId: get_task_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}\n  method: post\n  operationId: get_task_status_with_message\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/delivery-confirmation\n  method: post\n  operationId: confirm_delivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quotes/{quote_id}/files\n  method: post\n  operationId: upload_files\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quotes/{quote_id}/files\n  method: get\n  operationId: list_files\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pay/{task_id}\n  method: get\n  operationId: open_payment_link\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/handsforagents-com/agentic-access/handsforagents-com-agentic-access.yml
summary_line: 12 operations · 5 acting
tags:
- Artificial Intelligence
- Engineering
- Physical-World
- Czech Republic
- Services
---
