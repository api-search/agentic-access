---
acting_count: 5
action_class_counts:
  acting: 5
api_specs:
- filename: peerfoundry-ai-feedback-api-openapi.yml
  format: yaml
  label: PeerFoundry Feedback API
  slug: peerfoundry-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerfoundry-ai/openapi/peerfoundry-ai-feedback-api-openapi.yml
- filename: peerfoundry-ai-keys-api-openapi.yml
  format: yaml
  label: PeerFoundry Keys API
  slug: peerfoundry-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerfoundry-ai/openapi/peerfoundry-ai-keys-api-openapi.yml
- filename: peerfoundry-ai-run-api-openapi.yml
  format: yaml
  label: PeerFoundry Run API
  slug: peerfoundry-ai-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerfoundry-ai/openapi/peerfoundry-ai-run-api-openapi.yml
- filename: peerfoundry-ai-to-markdown-api-openapi.yml
  format: yaml
  label: PeerFoundry To Markdown API
  slug: peerfoundry-ai-to-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerfoundry-ai/openapi/peerfoundry-ai-to-markdown-api-openapi.yml
- filename: peerfoundry-ai-transcribe-api-openapi.yml
  format: yaml
  label: PeerFoundry Transcribe API
  slug: peerfoundry-ai-transcribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerfoundry-ai/openapi/peerfoundry-ai-transcribe-api-openapi.yml
consequence_counts:
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PeerFoundry Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'PeerFoundry exposes 5 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PeerFoundry
provider_slug: peerfoundry-ai
slug: peerfoundry-ai-agentic-access
source_filename: peerfoundry-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/peerfoundry-ai-run-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 5\n  by_consequence:\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/keys\n  method: post\n  operationId: mintKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feedback\n  method: post\n  operationId: submitFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/run\n  method: post\n  operationId: runCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/to-markdown\n  method: post\n  operationId: fileToMarkdown\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transcribe\n  method: post\n  operationId: speechToText\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/peerfoundry-ai/agentic-access/peerfoundry-ai-agentic-access.yml
summary_line: 5 operations · 5 acting
tags:
- Company
- AI Agents
- Code Execution
- Sandbox
- MCP
- Agent Coordination
- Idempotency
- Document Conversion
- Speech-to-Text
---
