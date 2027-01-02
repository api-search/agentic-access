---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 7
api_specs:
- filename: everstage-datasheet-api-openapi.yml
  format: yaml
  label: Everstage Datasheet API
  slug: everstage-datasheet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everstage/openapi/everstage-datasheet-api-openapi.yml
- filename: everstage-everstage-cpq-api-openapi.yml
  format: yaml
  label: Everstage Everstage CPQ API
  slug: everstage-everstage-cpq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everstage/openapi/everstage-everstage-cpq-api-openapi.yml
- filename: everstage-user-api-openapi.yml
  format: yaml
  label: Everstage User API
  slug: everstage-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everstage/openapi/everstage-user-api-openapi.yml
consequence_counts:
  read: 7
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Everstage Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Everstage exposes 9 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Everstage
provider_slug: everstage
slug: everstage-agentic-access
source_filename: everstage-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: generated\nsource: openapi/everstage-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 7\n    acting: 2\n  by_consequence:\n    read: 7\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/datasheets\n  method: get\n  operationId: get_datasheets_datasheets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasheets/{datasheet_id}/schema\n  method: get\n  operationId: get_datasheet_schema_datasheets__datasheet_id__schema_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/datasheets/{datasheet_id}\n  method: post\n  operationId: get_datasheet_data_datasheets__datasheet_id__post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasheets/{datasheet_id}/data-changes\n  method: post\n  operationId: get_datasheet_data_changes_datasheets__datasheet_id__data_changes_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users\n  method: get\n  operationId: get_users_users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cpq/quotes\n  method: get\n  operationId: list_quotes_cpq_quotes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cpq/quotes/{quote_id}\n  method: get\n  operationId: get_quote_details_cpq_quotes__quote_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cpq/quotes/{quote_id}\n  method: patch\n  operationId: update_quote_cpq_quotes__quote_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cpq/quotes/{quote_id}/update-status\n  method: post\n  operationId: update_quote_status_cpq_quotes__quote_id__update_status_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/everstage/agentic-access/everstage-agentic-access.yml
summary_line: 9 operations · 2 acting
tags:
- Sales Compensation
- Commission Tracking
- CPQ
- Revenue Operations
- Finance
- Planning
- Enterprise Software
---
