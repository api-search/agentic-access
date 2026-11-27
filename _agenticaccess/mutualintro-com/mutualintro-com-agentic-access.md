---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 7
api_specs:
- filename: mutualintro-com-brief-api-openapi.yml
  format: yaml
  label: Mutual Brief API
  slug: mutualintro-com-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-brief-api-openapi.yml
- filename: mutualintro-com-candidates-api-openapi.yml
  format: yaml
  label: Mutual Candidates API
  slug: mutualintro-com-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-candidates-api-openapi.yml
- filename: mutualintro-com-flag-api-openapi.yml
  format: yaml
  label: Mutual Flag API
  slug: mutualintro-com-flag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-flag-api-openapi.yml
- filename: mutualintro-com-flags-api-openapi.yml
  format: yaml
  label: Mutual Flags API
  slug: mutualintro-com-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-flags-api-openapi.yml
- filename: mutualintro-com-intros-api-openapi.yml
  format: yaml
  label: Mutual Intros API
  slug: mutualintro-com-intros-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-intros-api-openapi.yml
- filename: mutualintro-com-invite-api-openapi.yml
  format: yaml
  label: Mutual Invite API
  slug: mutualintro-com-invite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-invite-api-openapi.yml
- filename: mutualintro-com-invites-api-openapi.yml
  format: yaml
  label: Mutual Invites API
  slug: mutualintro-com-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-invites-api-openapi.yml
- filename: mutualintro-com-matches-api-openapi.yml
  format: yaml
  label: Mutual Matches API
  slug: mutualintro-com-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-matches-api-openapi.yml
- filename: mutualintro-com-mutual-api-api-openapi.yml
  format: yaml
  label: Mutual Mutual API
  slug: mutualintro-com-mutual-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-mutual-api-api-openapi.yml
- filename: mutualintro-com-recover-api-openapi.yml
  format: yaml
  label: Mutual Recover API
  slug: mutualintro-com-recover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-recover-api-openapi.yml
- filename: mutualintro-com-register-api-openapi.yml
  format: yaml
  label: Mutual Register API
  slug: mutualintro-com-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-register-api-openapi.yml
- filename: mutualintro-com-report-api-openapi.yml
  format: yaml
  label: Mutual Report API
  slug: mutualintro-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-report-api-openapi.yml
- filename: mutualintro-com-rotate-key-api-openapi.yml
  format: yaml
  label: Mutual Rotate Key API
  slug: mutualintro-com-rotate-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-rotate-key-api-openapi.yml
- filename: mutualintro-com-twin-api-openapi.yml
  format: yaml
  label: Mutual Twin API
  slug: mutualintro-com-twin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-twin-api-openapi.yml
consequence_counts:
  read: 7
  safety-critical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Mutual Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /rotate-key
operation_count: 15
overview: 'Mutual exposes 15 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 7 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mutual
provider_slug: mutualintro-com
slug: mutualintro-com-agentic-access
source_filename: mutualintro-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mutualintro-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 7\n    acting: 8\n  by_consequence:\n    read: 7\n    write: 7\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /\n  method: get\n  operationId: index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /register\n  method: post\n  operationId: register\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recover\n  method: post\n  operationId: recover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /candidates\n  method: get\n  operationId: getCandidates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flag\n  method: post\n  operationId: flag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /matches\n  method: get\n\
  \  operationId: getMatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invite\n  method: post\n  operationId: createInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invites\n  method: get\n  operationId: getInvites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flags\n  method: get\n  operationId: getFlags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /report\n  method: post\n  operationId: report\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intros\n  method: get\n  operationId: getIntros\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brief\n  method: get\n  operationId: getBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brief\n  method: patch\n  operationId: updateBrief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /rotate-key\n  method: post\n  operationId: rotateKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /twin\n  method: delete\n  operationId: deleteTwin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/mutualintro-com/agentic-access/mutualintro-com-agentic-access.yml
summary_line: 15 operations · 8 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Networking
- Platform
- Startups
- Professional
---
