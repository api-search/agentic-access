---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 14
api_specs:
- filename: peopleanalyst-com-marketing-feeds-api-openapi.yml
  format: yaml
  label: PeopleAnalyst Marketing Feeds API
  slug: peopleanalyst-com-marketing-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopleanalyst-com/openapi/peopleanalyst-com-marketing-feeds-api-openapi.yml
consequence_counts:
  read: 14
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PeopleAnalyst Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'PeopleAnalyst exposes 16 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PeopleAnalyst
provider_slug: peopleanalyst-com
slug: peopleanalyst-com-agentic-access
source_filename: peopleanalyst-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/peopleanalyst-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 14\n    acting: 2\n  by_consequence:\n    read: 14\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/codex/joins\n  method: get\n  operationId: codexJoins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/marketing/product-description\n  method: get\n  operationId: productDescription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/marketing/registry\n  method: get\n  operationId: marketingRegistry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/brandscripts\n  method: get\n  operationId: brandscripts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stories\n  method: get\n  operationId: stories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/scenes\n  method: get\n  operationId: scenes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/forms\n  method: get\n  operationId: forms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/warrant\n  method: get\n  operationId: warrant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/library/ids\n  method: get\n  operationId: libraryIds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/segmentation\n  method: post\n  operationId: segmentation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/diagnose\n  method: post\n  operationId: diagnose\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/insight-cards\n  method: get\n  operationId: insightCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/situations\n  method: get\n  operationId: situations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/answers/[slug]\n  method: get\n  operationId: answers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/answers\n  method: get\n  operationId: listAnswers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/tools\n  method: get\n  operationId: tools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/peopleanalyst-com/agentic-access/peopleanalyst-com-agentic-access.yml
summary_line: 16 operations · 2 acting
tags:
- People Analytics
- Learning
- Reference
- Guides
- Tools
- HR metrics
- Community
---
