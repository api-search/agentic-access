---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 8
api_specs:
- filename: nitrozen-io-authentication-api-openapi.yml
  format: yaml
  label: Nitrozen Authentication API
  slug: nitrozen-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-authentication-api-openapi.yml
- filename: nitrozen-io-entries-api-openapi.yml
  format: yaml
  label: Nitrozen Entries API
  slug: nitrozen-io-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-entries-api-openapi.yml
- filename: nitrozen-io-projects-api-openapi.yml
  format: yaml
  label: Nitrozen Projects API
  slug: nitrozen-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-projects-api-openapi.yml
- filename: nitrozen-io-public-api-openapi.yml
  format: yaml
  label: Nitrozen Public API
  slug: nitrozen-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-public-api-openapi.yml
- filename: nitrozen-io-users-api-openapi.yml
  format: yaml
  label: Nitrozen Users API
  slug: nitrozen-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-users-api-openapi.yml
consequence_counts:
  read: 8
  safety-critical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Nitrozen Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /tokens/{token}
operation_count: 16
overview: 'Nitrozen exposes 16 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 7 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nitrozen
provider_slug: nitrozen-io
slug: nitrozen-io-agentic-access
source_filename: nitrozen-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/nitrozen-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 8\n    acting: 8\n  by_consequence:\n    read: 8\n    write: 7\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /user\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/usage\n  method: get\n  operationId: getUserUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: get\n\
  \  operationId: getProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: post\n  operationId: postProjects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}\n  method: get\n  operationId: getProjectsByProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}\n  method: put\n  operationId: putProjectsByProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}\n  method: delete\n  operationId: deleteProjectsByProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/entries\n  method: get\n  operationId: getProjectsByProjectEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/entries\n  method: post\n  operationId: postProjectsByProjectEntries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/entries/{entry}\n  method: get\n  operationId: getProjectsByProjectEntriesByEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/entries/{entry}\n  method: put\n  operationId: putProjectsByProjectEntriesByEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/entries/{entry}\n  method: delete\n  operationId: deleteProjectsByProjectEntriesByEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokens\n  method: get\n  operationId: getTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens\n  method: post\n  operationId: postTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokens/{token}\n  method: delete\n  operationId: deleteTokensByToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /public/projects/{slug}/entries\n  method: get\n  operationId: getPublicProjectsBySlugEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nitrozen-io/agentic-access/nitrozen-io-agentic-access.yml
summary_line: 16 operations · 8 acting · 1 human-in-the-loop
tags:
- Changelog
- Release Notes
- Product Updates
- Developer Tools
- Software-as-a-Service
- MCP
- Widgets
---
