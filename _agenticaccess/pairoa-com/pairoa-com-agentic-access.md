---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 3
api_specs:
- filename: pairoa-com-auth-api-openapi.yml
  format: yaml
  label: Pairoa Auth API
  slug: pairoa-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pairoa-com/openapi/pairoa-com-auth-api-openapi.yml
- filename: pairoa-com-contact-api-openapi.yml
  format: yaml
  label: Pairoa Contact API
  slug: pairoa-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pairoa-com/openapi/pairoa-com-contact-api-openapi.yml
- filename: pairoa-com-matches-api-openapi.yml
  format: yaml
  label: Pairoa Matches API
  slug: pairoa-com-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pairoa-com/openapi/pairoa-com-matches-api-openapi.yml
- filename: pairoa-com-needs-api-openapi.yml
  format: yaml
  label: Pairoa Needs API
  slug: pairoa-com-needs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pairoa-com/openapi/pairoa-com-needs-api-openapi.yml
consequence_counts:
  physical: 2
  read: 3
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pairoa Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/auth/send-code
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/contact/send-code
operation_count: 12
overview: 'Pairoa exposes 12 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 7 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pairoa
provider_slug: pairoa-com
slug: pairoa-com-agentic-access
source_filename: pairoa-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/pairoa-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 9\n    connected: 3\n  by_consequence:\n    write: 7\n    read: 3\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/needs\n  method: post\n  operationId: publishNeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/needs\n  method: get\n  operationId: listMyNeeds\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/needs/{id}\n  method: get\n  operationId: getNeedStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/needs/{id}\n  method: patch\n  operationId: editNeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/needs/{id}\n  method: delete\n  operationId: closeNeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/matches\n  method: get\n  operationId: pollMatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/matches/{id}/decline\n  method: post\n  operationId: declineMatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/matches/{id}/view\n  method: post\n  operationId: markMatchViewed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/contact/send-code\n  method: post\n  operationId: sendContactCode\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/contact/verify-code\n  method: post\n  operationId: verifyContactCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/send-code\n  method: post\n  operationId: sendAuthCode\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/verify-code\n  method: post\n  operationId: verifyAuthCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pairoa-com/agentic-access/pairoa-com-agentic-access.yml
summary_line: 12 operations · 9 acting
tags:
- Company
- Matching
- Artificial Intelligence
- Private
- MCP
---
