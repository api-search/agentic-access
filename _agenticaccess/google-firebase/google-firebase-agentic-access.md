---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 1
api_specs:
- filename: google-firebase-availableprojects-api-openapi.yml
  format: yaml
  label: Google Firebase Available Projects API
  slug: google-firebase-availableprojects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-firebase/openapi/google-firebase-availableprojects-api-openapi.yml
- filename: google-firebase-jwks-api-openapi.yml
  format: yaml
  label: Google Firebase Jwks API
  slug: google-firebase-jwks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-firebase/openapi/google-firebase-jwks-api-openapi.yml
- filename: google-firebase-media-api-openapi.yml
  format: yaml
  label: Google Firebase Media API
  slug: google-firebase-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-firebase/openapi/google-firebase-media-api-openapi.yml
- filename: google-firebase-oauthclients-api-openapi.yml
  format: yaml
  label: Google Firebase OAUTH Clients API
  slug: google-firebase-oauthclients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-firebase/openapi/google-firebase-oauthclients-api-openapi.yml
- filename: google-firebase-operations-api-openapi.yml
  format: yaml
  label: Google Firebase Operations API
  slug: google-firebase-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-firebase/openapi/google-firebase-operations-api-openapi.yml
- filename: google-firebase-projects-api-openapi.yml
  format: yaml
  label: Google Firebase Projects API
  slug: google-firebase-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-firebase/openapi/google-firebase-projects-api-openapi.yml
consequence_counts:
  physical: 1
  read: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Firebase Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /projects/{projectId}/messages:send
operation_count: 6
overview: 'Google Firebase exposes 6 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Firebase
provider_slug: google-firebase
slug: google-firebase-agentic-access
source_filename: google-firebase-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/firebase-cloud-messaging-openapi.yml, openapi/firebase-realtime-database-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 5\n    connected: 1\n  by_consequence:\n    physical: 1\n    read: 1\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /projects/{projectId}/messages:send\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /{path}.json\n  method: get\n  operationId: getData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{path}.json\n  method: put\n  operationId: setData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{path}.json\n  method: patch\n  operationId: updateData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{path}.json\n  method: post\n  operationId: pushData\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{path}.json\n  method: delete\n  operationId: deleteData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/google-firebase/agentic-access/google-firebase-agentic-access.yml
summary_line: 6 operations · 5 acting
tags:
- Analytics
- Authentication
- Backend-as-a-Service
- Cloud Messaging
- Google Cloud
- Hosting
- Mobile
- Real-Time Database
- Identity Federation
---
