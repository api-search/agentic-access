---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 17
api_specs:
- filename: apple-apps-api-openapi.yml
  format: yaml
  label: Apple Apps API
  slug: apple-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apple/openapi/apple-apps-api-openapi.yml
- filename: apple-beta-testers-api-openapi.yml
  format: yaml
  label: Apple Beta Testers API
  slug: apple-beta-testers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apple/openapi/apple-beta-testers-api-openapi.yml
- filename: apple-builds-api-openapi.yml
  format: yaml
  label: Apple Builds API
  slug: apple-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apple/openapi/apple-builds-api-openapi.yml
consequence_counts:
  read: 17
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Apple Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'Apple exposes 26 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Apple
provider_slug: apple
slug: apple-agentic-access
source_filename: apple-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/apple-apps-api-openapi.yml, openapi/apple-beta-testers-api-openapi.yml, openapi/apple-builds-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 17\n    acting: 9\n  by_consequence:\n    read: 17\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/apps\n  method: get\n  operationId: listApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{id}\n  method: get\n  operationId: readApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/apps/{id}\n  method: patch\n  operationId: modifyApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{id}/builds\n  method: get\n  operationId: listAppBuilds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/betaTesters/{id}/apps\n  method: get\n  operationId: listBetaTesterApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/builds/{id}/individualTesters\n  method: get\n  operationId: listBuildIndividualTesters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/betaTesters\n  method: get\n  operationId: listBetaTesters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/betaTesters\n  method: post\n  operationId: createBetaTester\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/betaTesters/{id}\n  method: get\n  operationId: readBetaTester\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/betaTesters/{id}\n  method: delete\n  operationId: deleteBetaTester\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/betaTesters/{id}/apps\n  method: get\n  operationId: listBetaTesterApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/betaTesters/{id}/builds\n  method: get\n  operationId: listBetaTesterBuilds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/betaGroups\n  method: get\n  operationId: listBetaGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/betaGroups\n  method: post\n  operationId: createBetaGroup\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/betaGroups/{id}\n  method: get\n  operationId: readBetaGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/betaGroups/{id}\n  method: patch\n  operationId: modifyBetaGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/betaGroups/{id}\n  method: delete\n  operationId: deleteBetaGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/betaGroups/{id}/betaTesters\n  method: get\n  operationId: listBetaGroupBetaTesters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/betaGroups/{id}/relationships/betaTesters\n  method: post\n  operationId: addBetaTestersToBetaGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/betaGroups/{id}/relationships/betaTesters\n  method: delete\n  operationId: removeBetaTestersFromBetaGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{id}/builds\n  method: get\n  operationId: listAppBuilds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/builds\n  method: get\n  operationId: listBuilds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/builds/{id}\n  method: get\n  operationId: readBuild\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/builds/{id}\n  method: patch\n  operationId: modifyBuild\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/builds/{id}/individualTesters\n  method: get\n  operationId: listBuildIndividualTesters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/betaTesters/{id}/builds\n  method: get\n  operationId: listBetaTesterBuilds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/apple/agentic-access/apple-agentic-access.yml
summary_line: 26 operations · 9 acting
tags:
- Apple
- Developers
- iOS
- macOS
- Mobile
- Technology
- Fortune 100
- Music
- Streaming
- Music Kit
- Catalog
- Library
- Audio
---
