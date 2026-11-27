---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 1
api_specs:
- filename: maxcv-ai-account-api-openapi.yml
  format: yaml
  label: MaxCV Account API
  slug: maxcv-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxcv-ai/openapi/maxcv-ai-account-api-openapi.yml
- filename: maxcv-ai-cv-api-openapi.yml
  format: yaml
  label: MaxCV Cv API
  slug: maxcv-ai-cv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxcv-ai/openapi/maxcv-ai-cv-api-openapi.yml
- filename: maxcv-ai-matches-api-openapi.yml
  format: yaml
  label: MaxCV Matches API
  slug: maxcv-ai-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxcv-ai/openapi/maxcv-ai-matches-api-openapi.yml
- filename: maxcv-ai-render-api-openapi.yml
  format: yaml
  label: MaxCV Render API
  slug: maxcv-ai-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxcv-ai/openapi/maxcv-ai-render-api-openapi.yml
- filename: maxcv-ai-score-api-openapi.yml
  format: yaml
  label: MaxCV Score API
  slug: maxcv-ai-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxcv-ai/openapi/maxcv-ai-score-api-openapi.yml
- filename: maxcv-ai-tailor-api-openapi.yml
  format: yaml
  label: MaxCV Tailor API
  slug: maxcv-ai-tailor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxcv-ai/openapi/maxcv-ai-tailor-api-openapi.yml
consequence_counts:
  read: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MaxCV Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'MaxCV exposes 10 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MaxCV
provider_slug: maxcv-ai
slug: maxcv-ai-agentic-access
source_filename: maxcv-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/maxcv-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 9\n    connected: 1\n  by_consequence:\n    write: 9\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/score\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tailor\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/render/docx\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/render/pdf\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/matches/{id}/cover-letter\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/matches/{id}/cover-letter\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/cv-template\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/cv-template\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/cv-style\n\
  \  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cv/analyze\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/maxcv-ai/agentic-access/maxcv-ai-agentic-access.yml
summary_line: 10 operations · 9 acting
tags:
- Artificial Intelligence
- Resume
- Job Search
- Careers
- Automation
- Company
---
