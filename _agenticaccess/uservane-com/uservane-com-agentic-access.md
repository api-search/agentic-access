---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 2
api_specs:
- filename: uservane-com-privacy-api-openapi.yml
  format: yaml
  label: UserVane Privacy API
  slug: uservane-com-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uservane-com/openapi/uservane-com-privacy-api-openapi.yml
- filename: uservane-com-public-sdk-api-openapi.yml
  format: yaml
  label: UserVane Public SDK API
  slug: uservane-com-public-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uservane-com/openapi/uservane-com-public-sdk-api-openapi.yml
- filename: uservane-com-secret-sdk-api-openapi.yml
  format: yaml
  label: UserVane Secret SDK API
  slug: uservane-com-secret-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uservane-com/openapi/uservane-com-secret-sdk-api-openapi.yml
consequence_counts:
  read: 2
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: UserVane Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'UserVane exposes 8 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: UserVane
provider_slug: uservane-com
slug: uservane-com-agentic-access
source_filename: uservane-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/uservane-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 6\n    connected: 2\n  by_consequence:\n    write: 6\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/sdk/bootstrap\n  method: post\n  operationId: sdkBootstrap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sdk/responses\n  method: post\n  operationId: sdkSubmitResponse\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dismissals\n  method: post\n  operationId: dismissSurvey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sdk/tokens\n  method: post\n  operationId: mintBoundTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sdk/pending-scores\n  method: get\n  operationId: listPendingScores\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sdk/pending-scores/ack\n  method: post\n  operationId: ackPendingScores\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/privacy/export\n  method: get\n  operationId: privacyExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/privacy/erase\n  method: delete\n  operationId: privacyErase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/uservane-com/agentic-access/uservane-com-agentic-access.yml
summary_line: 8 operations · 6 acting
tags:
- Company
- Software-as-a-Service
- Surveys
- Artificial Intelligence
- Customer Feedback
---
