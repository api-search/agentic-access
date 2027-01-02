---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 4
api_specs:
- filename: plusai-com-files-api-openapi.yml
  format: yaml
  label: Plus AI Files API
  slug: plusai-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plusai-com/openapi/plusai-com-files-api-openapi.yml
- filename: plusai-com-presentation-agent-api-openapi.yml
  format: yaml
  label: Plus AI Presentation Agent API
  slug: plusai-com-presentation-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plusai-com/openapi/plusai-com-presentation-agent-api-openapi.yml
- filename: plusai-com-presentations-api-openapi.yml
  format: yaml
  label: Plus AI Presentations API
  slug: plusai-com-presentations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plusai-com/openapi/plusai-com-presentations-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
  safety-critical: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Plus AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /r/v0/agent/sessions/{sessionId}/interrupt
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /r/v0/agent/sessions/{sessionId}/messages
operation_count: 10
overview: 'Plus AI exposes 10 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 4 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Plus AI
provider_slug: plusai-com
slug: plusai-com-agentic-access
source_filename: plusai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/plusai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 6\n    connected: 4\n  by_consequence:\n    write: 4\n    read: 4\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /r/v0/agent/sessions\n  method: post\n  operationId: createAgentSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /r/v0/agent/sessions/{sessionId}\n  method: get\n  operationId:\
  \ getAgentSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /r/v0/agent/sessions/{sessionId}/interrupt\n  method: post\n  operationId: interruptAgentSession\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /r/v0/agent/sessions/{sessionId}/messages\n  method: post\n  operationId: sendAgentSessionMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /r/v0/files\n  method: get\n  operationId: listFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /r/v0/files/upload\n  method: put\n  operationId: uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /r/v0/files/{fileId}\n  method: delete\n  operationId: deleteFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /r/v0/presentation\n  method: post\n  operationId: createPresentation\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /r/v0/presentation/{presentationId}\n  method: get\n  operationId: getPresentation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /r/v0/presentations\n  method: get\n  operationId: listPresentations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/plusai-com/agentic-access/plusai-com-agentic-access.yml
summary_line: 10 operations · 6 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Presentation
- Productivity
- Slides
- Automation
---
