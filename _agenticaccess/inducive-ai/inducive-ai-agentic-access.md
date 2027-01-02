---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 2
api_specs:
- filename: inducive-ai-webreader-openapi.yml
  format: yaml
  label: WebReader API
  slug: webreader
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inducive-ai/openapi/inducive-ai-webreader-openapi.yml
- filename: inducive-ai-feedline-openapi.yml
  format: yaml
  label: Feedline API
  slug: feedline
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inducive-ai/openapi/inducive-ai-feedline-openapi.yml
- filename: inducive-ai-social-downloader-openapi.yml
  format: yaml
  label: Social Downloader API
  slug: social-downloader
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inducive-ai/openapi/inducive-ai-social-downloader-openapi.yml
- filename: inducive-ai-pipfeed-openapi.yml
  format: yaml
  label: PipFeed API
  slug: pipfeed
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inducive-ai/openapi/inducive-ai-pipfeed-openapi.yml
consequence_counts:
  read: 2
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Inducive Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Inducive exposes 7 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Inducive
provider_slug: inducive-ai
slug: inducive-ai-agentic-access
source_filename: inducive-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/inducive-ai-feedline-openapi.yml, openapi/inducive-ai-pipfeed-openapi.yml, openapi/inducive-ai-social-downloader-openapi.yml,\n  openapi/inducive-ai-webreader-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 5\n    connected: 2\n  by_consequence:\n    write: 5\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /extract\n  method: post\n  operationId: extract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /feed\n  method: post\n  operationId: feed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parse/extract\n  method: post\n  operationId: extractArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /resolve\n  method: post\n  operationId: resolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /platforms\n  method: get\n  operationId: platforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extract\n  method: post\n  operationId: extract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/inducive-ai/agentic-access/inducive-ai-agentic-access.yml
summary_line: 7 operations · 5 acting
tags:
- Company
- Web Scraping
- Content Extraction
- Markdown
- RSS
- Social Media
- RAG
- AI Agents
---
