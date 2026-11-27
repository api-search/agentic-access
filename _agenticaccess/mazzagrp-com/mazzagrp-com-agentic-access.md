---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 1
api_specs:
- filename: mazzagrp-com-agents-api-openapi.yml
  format: yaml
  label: Mazza AI Agents API
  slug: mazzagrp-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-agents-api-openapi.yml
- filename: mazzagrp-com-analysis-api-openapi.yml
  format: yaml
  label: Mazza AI Analysis API
  slug: mazzagrp-com-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-analysis-api-openapi.yml
- filename: mazzagrp-com-automation-api-openapi.yml
  format: yaml
  label: Mazza AI Automation API
  slug: mazzagrp-com-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-automation-api-openapi.yml
- filename: mazzagrp-com-business-api-openapi.yml
  format: yaml
  label: Mazza AI Business API
  slug: mazzagrp-com-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-business-api-openapi.yml
- filename: mazzagrp-com-conversational-api-openapi.yml
  format: yaml
  label: Mazza AI Conversational API
  slug: mazzagrp-com-conversational-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-conversational-api-openapi.yml
- filename: mazzagrp-com-creative-api-openapi.yml
  format: yaml
  label: Mazza AI Creative API
  slug: mazzagrp-com-creative-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-creative-api-openapi.yml
- filename: mazzagrp-com-data-api-openapi.yml
  format: yaml
  label: Mazza AI Data API
  slug: mazzagrp-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-data-api-openapi.yml
- filename: mazzagrp-com-design-api-openapi.yml
  format: yaml
  label: Mazza AI Design API
  slug: mazzagrp-com-design-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-design-api-openapi.yml
- filename: mazzagrp-com-developer-api-openapi.yml
  format: yaml
  label: Mazza AI Developer API
  slug: mazzagrp-com-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-developer-api-openapi.yml
- filename: mazzagrp-com-free-api-openapi.yml
  format: yaml
  label: Mazza AI Free API
  slug: mazzagrp-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-free-api-openapi.yml
- filename: mazzagrp-com-knowledge-api-openapi.yml
  format: yaml
  label: Mazza AI Knowledge API
  slug: mazzagrp-com-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-knowledge-api-openapi.yml
- filename: mazzagrp-com-strategy-api-openapi.yml
  format: yaml
  label: Mazza AI Strategy API
  slug: mazzagrp-com-strategy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-strategy-api-openapi.yml
consequence_counts:
  read: 1
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mazza AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Mazza AI exposes 23 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 22 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mazza AI
provider_slug: mazzagrp-com
slug: mazzagrp-com-agentic-access
source_filename: mazzagrp-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mazzagrp-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    acting: 22\n    connected: 1\n  by_consequence:\n    write: 22\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/demo\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/consultation\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/automation\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/chatbot\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webagent\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/simulation\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/worldbuilder\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/event-ops\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp-eval\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/recall\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autoflow\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /api/rag\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/negotiator\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/desktop\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/longqa\n  method: post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sql\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/arena\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/design\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/temporal\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/puzzles\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/storyforge\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/sheets\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/character\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/mazzagrp-com/agentic-access/mazzagrp-com-agentic-access.yml
summary_line: 23 operations · 22 acting
tags:
- Artificial Intelligence
- Automation
- Custom Solutions
- Enterprise
- Machine Learning
---
