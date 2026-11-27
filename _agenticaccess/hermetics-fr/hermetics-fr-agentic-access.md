---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 2
api_specs:
- filename: hermetics-fr-law-api-openapi.yml
  format: yaml
  label: Hermetics Law API
  slug: hermetics-fr-law-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermetics-fr/openapi/hermetics-fr-law-api-openapi.yml
- filename: hermetics-fr-mcp-api-openapi.yml
  format: yaml
  label: Hermetics MCP API
  slug: hermetics-fr-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermetics-fr/openapi/hermetics-fr-mcp-api-openapi.yml
- filename: hermetics-fr-records-api-openapi.yml
  format: yaml
  label: Hermetics Records API
  slug: hermetics-fr-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermetics-fr/openapi/hermetics-fr-records-api-openapi.yml
consequence_counts:
  read: 2
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hermetics Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Hermetics exposes 12 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hermetics
provider_slug: hermetics-fr
slug: hermetics-fr-agentic-access
source_filename: hermetics-fr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hermetics-fr-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 2\n    acting: 10\n  by_consequence:\n    read: 2\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/tools/search_law\n  method: post\n  operationId: search_law\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/gdpr_obligations\n  method: post\n  operationId: gdpr_obligations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/save_processing_record\n  method: post\n  operationId: save_processing_record\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/list_processing_records\n  method: post\n  operationId: list_processing_records\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/pending_reviews\n  method: post\n  operationId: pending_reviews\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/prepare_analysis\n  method: post\n  operationId: prepare_analysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/answer_analysis_questions\n  method: post\n  operationId: answer_analysis_questions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/record_request\n  method: post\n  operationId: record_request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/report_breach\n  method: post\n  operationId: report_breach\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/hermetics_status\n  method: post\n  operationId: hermetics_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/hermetics_message\n  method: post\n  operationId:\
  \ hermetics_message\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: post\n  operationId: mcp_jsonrpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hermetics-fr/agentic-access/hermetics-fr-agentic-access.yml
summary_line: 12 operations · 10 acting
tags:
- Company
---
