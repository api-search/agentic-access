---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 11
api_specs:
- filename: promptless-agent-sign-up-api-openapi.yml
  format: yaml
  label: Promptless Agent sign-up API
  slug: promptless-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptless/openapi/promptless-agent-sign-up-api-openapi.yml
- filename: promptless-read-endpoints-api-openapi.yml
  format: yaml
  label: Promptless Read endpoints API
  slug: promptless-read-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptless/openapi/promptless-read-endpoints-api-openapi.yml
- filename: promptless-term-base-api-openapi.yml
  format: yaml
  label: Promptless Term base API
  slug: promptless-term-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptless/openapi/promptless-term-base-api-openapi.yml
- filename: promptless-triggers-api-openapi.yml
  format: yaml
  label: Promptless Triggers API
  slug: promptless-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptless/openapi/promptless-triggers-api-openapi.yml
consequence_counts:
  physical: 1
  read: 11
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Promptless Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/triggers/{trigger_event_id}/messages
operation_count: 18
overview: 'Promptless exposes 18 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Promptless
provider_slug: promptless
slug: promptless-agentic-access
source_filename: promptless-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/promptless-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    acting: 7\n    connected: 11\n  by_consequence:\n    write: 6\n    read: 11\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /triggers\n  method: post\n  operationId: submitApiTrigger\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/terms\n  method: get\n  operationId: listTerms\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/terms/{term_id}\n  method: get\n  operationId: getTerm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/terms/{term_id}\n  method: patch\n  operationId: reviseTerm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/terms/{term_id}/history\n  method: get\n  operationId: getTermHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/term-deletions\n  method: get\n  operationId: listTermDeletions\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/term-export\n  method: get\n  operationId: exportTerms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/term-proposals\n  method: post\n  operationId: proposeTerms\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/term-writes/{write_id}/undo\n  method: post\n  operationId: undoTermWrite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /v1/triggers\n  method: post\n  operationId: submitApiTriggerV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/triggers\n  method: get\n  operationId: listFinishedTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/triggers/{trigger_event_id}\n  method: get\n  operationId: getTaskStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/triggers/{trigger_event_id}/messages\n  method: post\n  operationId: sendTaskMessage\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/doc-collections\n  method: get\n  operationId: listDocCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/suggestions\n  method: get\n  operationId: listSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/people/find\n  method: get\n  operationId: findPeople\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-signups\n  method: post\n  operationId: createAgentSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/promptless/agentic-access/promptless-agentic-access.yml
summary_line: 18 operations · 7 acting
tags:
- Company
- Documentation
- AI Agents
- Developer Tools
- MCP
- Technical Writing
- Automation
---
