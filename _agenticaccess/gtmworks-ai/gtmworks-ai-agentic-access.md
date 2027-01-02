---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: gtmworks-ai-change-api-openapi.yml
  format: yaml
  label: GTM Works Change API
  slug: gtmworks-ai-change-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtmworks-ai/openapi/gtmworks-ai-change-api-openapi.yml
- filename: gtmworks-ai-check-api-openapi.yml
  format: yaml
  label: GTM Works Check API
  slug: gtmworks-ai-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtmworks-ai/openapi/gtmworks-ai-check-api-openapi.yml
- filename: gtmworks-ai-read-api-openapi.yml
  format: yaml
  label: GTM Works Read API
  slug: gtmworks-ai-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtmworks-ai/openapi/gtmworks-ai-read-api-openapi.yml
consequence_counts:
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GTM Works Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'GTM Works exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GTM Works
provider_slug: gtmworks-ai
slug: gtmworks-ai-agentic-access
source_filename: gtmworks-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/gtmworks-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 5\n    acting: 4\n  by_consequence:\n    read: 5\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /context\n  method: get\n  operationId: getContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - context:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /context/{section}\n  method: get\n  operationId: getContextSection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - context:read\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /targeting-names\n  method: get\n  operationId: findTargetingNames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - context:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fit-check\n  method: post\n  operationId: checkFit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - context:check\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /copy-check\n  method: post\n  operationId: checkCopy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - context:check\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /scorecards\n  method: post\n  operationId: scoreCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - context:check\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /context/changes\n  method: post\n  operationId: changeContext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - context:propose\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /context/changes\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - context:read\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - context:read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gtmworks-ai/agentic-access/gtmworks-ai-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Company
- Sales
- Go-To-Market
- Outbound
- Apollo.io
- MCP
- Sales Intelligence
---
