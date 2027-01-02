---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 3
api_specs:
- filename: micronotes-openapi.json
  format: json
  label: Micronotes API
  slug: micronotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micronotes/openapi/micronotes-openapi.json
consequence_counts:
  physical: 1
  read: 3
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Micronotes Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /wp-json/beeclear-webmcp/v1/tools/submit_cf7_form
operation_count: 15
overview: 'Micronotes exposes 15 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 11 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Micronotes
provider_slug: micronotes
slug: micronotes-agentic-access
source_filename: micronotes-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/micronotes-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 3\n    acting: 12\n  by_consequence:\n    read: 3\n    write: 11\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /wp-json/beeclear-webmcp/v1/manifest\n  method: get\n  operationId: getManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/beeclear-webmcp/v1/tools/get_site_info\n  method: post\n  operationId: tool_get_site_info\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/beeclear-webmcp/v1/tools/search_posts\n  method: post\n  operationId: tool_search_posts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/beeclear-webmcp/v1/tools/get_post\n  method: post\n  operationId: tool_get_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/beeclear-webmcp/v1/tools/list_post_types\n  method: post\n\
  \  operationId: tool_list_post_types\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/beeclear-webmcp/v1/tools/list_taxonomies\n  method: post\n  operationId: tool_list_taxonomies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/beeclear-webmcp/v1/tools/get_terms\n  method: post\n  operationId: tool_get_terms\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/beeclear-webmcp/v1/tools/get_menu\n\
  \  method: post\n  operationId: tool_get_menu\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/beeclear-webmcp/v1/tools/search_media\n  method: post\n  operationId: tool_search_media\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/beeclear-webmcp/v1/tools/list_cf7_forms\n  method: post\n  operationId: tool_list_cf7_forms\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/beeclear-webmcp/v1/tools/submit_cf7_form\n  method: post\n  operationId: tool_submit_cf7_form\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/beeclear-webmcp/v1/tools/describe_form\n  method: post\n  operationId: tool_describe_form\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/beeclear-webmcp/v1/tools/list_custom_forms\n  method: post\n  operationId:\
  \ tool_list_custom_forms\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/beeclear-webmcp/v1/tools/submit_comment\n  method: post\n  operationId: tool_submit_comment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/beeclear-webmcp/v1/markdown\n  method: get\n  operationId: getMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/micronotes/agentic-access/micronotes-agentic-access.yml
summary_line: 15 operations · 12 acting
tags:
- Marketing
- Fintech
- Personalization
- Analytics
- Credit Union
---
