---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 17
api_specs:
- filename: poll-everywhere-folders-api-openapi.yml
  format: yaml
  label: Poll Everywhere Folders API
  slug: poll-everywhere-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-folders-api-openapi.yml
- filename: poll-everywhere-key-api-openapi.yml
  format: yaml
  label: Poll Everywhere Key API
  slug: poll-everywhere-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-key-api-openapi.yml
- filename: poll-everywhere-participants-api-openapi.yml
  format: yaml
  label: Poll Everywhere Participants API
  slug: poll-everywhere-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-participants-api-openapi.yml
- filename: poll-everywhere-poll-responses-api-openapi.yml
  format: yaml
  label: Poll Everywhere Poll responses API
  slug: poll-everywhere-poll-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-poll-responses-api-openapi.yml
- filename: poll-everywhere-polls-api-openapi.yml
  format: yaml
  label: Poll Everywhere Polls API
  slug: poll-everywhere-polls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-polls-api-openapi.yml
- filename: poll-everywhere-presenters-api-openapi.yml
  format: yaml
  label: Poll Everywhere Presenters API
  slug: poll-everywhere-presenters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-presenters-api-openapi.yml
- filename: poll-everywhere-slides-api-openapi.yml
  format: yaml
  label: Poll Everywhere Slides API
  slug: poll-everywhere-slides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-slides-api-openapi.yml
- filename: poll-everywhere-survey-responses-api-openapi.yml
  format: yaml
  label: Poll Everywhere Survey responses API
  slug: poll-everywhere-survey-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-survey-responses-api-openapi.yml
- filename: poll-everywhere-surveys-api-openapi.yml
  format: yaml
  label: Poll Everywhere Surveys API
  slug: poll-everywhere-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-surveys-api-openapi.yml
- filename: poll-everywhere-themes-api-openapi.yml
  format: yaml
  label: Poll Everywhere Themes API
  slug: poll-everywhere-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-themes-api-openapi.yml
consequence_counts:
  read: 17
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Poll Everywhere Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'Poll Everywhere exposes 26 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Poll Everywhere
provider_slug: poll-everywhere
slug: poll-everywhere-agentic-access
source_filename: poll-everywhere-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/poll-everywhere-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 17\n    acting: 9\n  by_consequence:\n    read: 17\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /key\n  method: get\n  operationId: key.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polls\n  method: get\n  operationId: polls.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polls\n  method: post\n  operationId: polls.create\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /polls/{id}\n  method: get\n  operationId: polls.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polls/{id}\n  method: patch\n  operationId: polls.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /polls/{id}\n  method: delete\n  operationId: polls.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /polls/{poll_id}/slides\n  method: get\n  operationId: slides.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polls/{poll_id}/slides\n  method: post\n  operationId: slides.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /polls/{poll_id}/slides/{id}\n  method: get\n  operationId: slides.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polls/{poll_id}/slides/{id}\n\
  \  method: patch\n  operationId: slides.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /polls/{poll_id}/slides/{id}\n  method: delete\n  operationId: slides.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /themes\n  method: get\n  operationId: themes.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /folders\n  method: get\n  operationId: folders.list\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /folders\n  method: post\n  operationId: folders.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folders/{id}\n  method: get\n  operationId: folders.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /folders/{id}\n  method: patch\n  operationId: folders.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /folders/{id}\n  method: delete\n  operationId: folders.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /responses\n  method: get\n  operationId: responses.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveys\n  method: get\n  operationId: surveys.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveys/{id}\n  method: get\n  operationId: surveys.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveys/{survey_id}/responses\n\
  \  method: get\n  operationId: survey_responses.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization/presenters\n  method: get\n  operationId: organization_presenters.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization/participants\n  method: get\n  operationId: organization_participants.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization/responses\n  method: get\n  operationId: organization_responses.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization/surveys\n  method: get\n  operationId: organization_surveys.list\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization/surveys/{survey_id}/responses\n  method: get\n  operationId: organization_survey_responses.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/poll-everywhere/agentic-access/poll-everywhere-agentic-access.yml
summary_line: 26 operations · 9 acting
tags:
- Company
- Audience Response
- Live Polling
- Surveys
- Education Technology
- Presentations
- Event
- MCP
---
