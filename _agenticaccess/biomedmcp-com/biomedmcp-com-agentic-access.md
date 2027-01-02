---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 9
api_specs:
- filename: biomedmcp-com-biomed-api-openapi.yml
  format: yaml
  label: Biomed MCP Biomed API
  slug: biomedmcp-com-biomed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biomedmcp-com/openapi/biomedmcp-com-biomed-api-openapi.yml
- filename: biomedmcp-com-feedback-api-openapi.yml
  format: yaml
  label: Biomed MCP Feedback API
  slug: biomedmcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biomedmcp-com/openapi/biomedmcp-com-feedback-api-openapi.yml
- filename: biomedmcp-com-papers-api-openapi.yml
  format: yaml
  label: Biomed MCP Papers API
  slug: biomedmcp-com-papers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biomedmcp-com/openapi/biomedmcp-com-papers-api-openapi.yml
consequence_counts:
  physical: 1
  read: 9
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Biomed MCP Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/feedback_send
operation_count: 18
overview: 'Biomed MCP exposes 18 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 8 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Biomed MCP
provider_slug: biomedmcp-com
slug: biomedmcp-com-agentic-access
source_filename: biomedmcp-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/biomedmcp-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 9\n    acting: 9\n  by_consequence:\n    read: 9\n    write: 8\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/biomed_article\n  method: get\n  operationId: biomed_article\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/biomed_article\n  method: post\n  operationId: biomed_article_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/biomed_articles_search\n  method: get\n  operationId: biomed_articles_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/biomed_articles_search\n  method: post\n  operationId: biomed_articles_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/biomed_trial\n  method: get\n  operationId: biomed_trial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/biomed_trial\n  method: post\n\
  \  operationId: biomed_trial_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/biomed_trials_search\n  method: get\n  operationId: biomed_trials_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/biomed_trials_search\n  method: post\n  operationId: biomed_trials_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/biomed_compound\n  method: get\n  operationId: biomed_compound\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/biomed_compound\n  method: post\n  operationId: biomed_compound_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/biomed_drug\n  method: get\n  operationId: biomed_drug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/biomed_drug\n  method: post\n  operationId: biomed_drug_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /api/papers_get\n  method: get\n  operationId: papers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/papers_get\n  method: post\n  operationId: papers_get_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/papers_search\n  method: get\n  operationId: papers_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/papers_search\n  method: post\n  operationId: papers_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/feedback_send\n  method: get\n  operationId: feedback_send\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/feedback_send\n  method: post\n  operationId: feedback_send_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/biomedmcp-com/agentic-access/biomedmcp-com-agentic-access.yml
summary_line: 18 operations · 9 acting
tags:
- Company
- Medical
- Data
- MCP
---
