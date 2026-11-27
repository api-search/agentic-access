---
acting_count: 5
action_class_counts:
  acting: 5
api_specs:
- filename: chinaready-co-assistant-api-openapi.yml
  format: yaml
  label: Chinaready Assistant API
  slug: chinaready-co-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinaready-co/openapi/chinaready-co-assistant-api-openapi.yml
- filename: chinaready-co-contact-api-openapi.yml
  format: yaml
  label: Chinaready Contact API
  slug: chinaready-co-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinaready-co/openapi/chinaready-co-contact-api-openapi.yml
- filename: chinaready-co-intake-api-openapi.yml
  format: yaml
  label: Chinaready Intake API
  slug: chinaready-co-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinaready-co/openapi/chinaready-co-intake-api-openapi.yml
- filename: chinaready-co-search-api-openapi.yml
  format: yaml
  label: Chinaready Search API
  slug: chinaready-co-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinaready-co/openapi/chinaready-co-search-api-openapi.yml
consequence_counts:
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Chinaready Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Chinaready exposes 5 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Chinaready
provider_slug: chinaready-co
slug: chinaready-co-agentic-access
source_filename: chinaready-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-03'\nmethod: generated\nsource: openapi/chinaready-co-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 5\n  by_consequence:\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/contact\n  method: post\n  operationId: postContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/intake\n  method: post\n  operationId: postIntake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/assistant/chat\n  method: post\n  operationId: postAssistantChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search\n  method: post\n  operationId: aiSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/search\n  method: post\n  operationId: postSiteSearch\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/chinaready-co/agentic-access/chinaready-co-agentic-access.yml
summary_line: 5 operations · 5 acting
tags:
- Company
- China
- Market Entry
- Content Delivery
- Hosting
- Compliance
- Mobile App Distribution
- Network Diagnostics
- MCP
---
