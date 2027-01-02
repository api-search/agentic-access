---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 12
api_specs:
- filename: passalong-dev-board-api-openapi.yml
  format: yaml
  label: Passalong Board API
  slug: passalong-dev-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-board-api-openapi.yml
- filename: passalong-dev-log-api-openapi.yml
  format: yaml
  label: Passalong Log API
  slug: passalong-dev-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-log-api-openapi.yml
- filename: passalong-dev-me-api-openapi.yml
  format: yaml
  label: Passalong Me API
  slug: passalong-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-me-api-openapi.yml
- filename: passalong-dev-projects-api-openapi.yml
  format: yaml
  label: Passalong Projects API
  slug: passalong-dev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-projects-api-openapi.yml
- filename: passalong-dev-shots-api-openapi.yml
  format: yaml
  label: Passalong Shots API
  slug: passalong-dev-shots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-shots-api-openapi.yml
- filename: passalong-dev-take-api-openapi.yml
  format: yaml
  label: Passalong Take API
  slug: passalong-dev-take-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-take-api-openapi.yml
- filename: passalong-dev-tasks-api-openapi.yml
  format: yaml
  label: Passalong Tasks API
  slug: passalong-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-tasks-api-openapi.yml
- filename: passalong-dev-uploads-api-openapi.yml
  format: yaml
  label: Passalong Uploads API
  slug: passalong-dev-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-uploads-api-openapi.yml
- filename: passalong-dev-w-api-openapi.yml
  format: yaml
  label: Passalong W API
  slug: passalong-dev-w-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-w-api-openapi.yml
- filename: passalong-dev-work-api-openapi.yml
  format: yaml
  label: Passalong Work API
  slug: passalong-dev-work-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-work-api-openapi.yml
- filename: passalong-dev-working-api-openapi.yml
  format: yaml
  label: Passalong Working API
  slug: passalong-dev-working-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-working-api-openapi.yml
consequence_counts:
  physical: 1
  read: 12
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Passalong Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/uploads/{token}
operation_count: 28
overview: 'Passalong exposes 28 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 15 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Passalong
provider_slug: passalong-dev
slug: passalong-dev-agentic-access
source_filename: passalong-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/passalong-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 12\n    acting: 16\n  by_consequence:\n    read: 12\n    write: 15\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me\n  method: get\n  operationId: whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: post\n\
  \  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project}/documents\n  method: post\n  operationId: createProjectDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project}/documents/{document}\n  method: get\n  operationId: getProjectDocument\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project}/documents/{document}\n  method: put\n  operationId: saveProjectDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project}/files/{file}/agent\n  method: get\n  operationId: getProjectFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project}/work\n  method: post\n  operationId: linkProjectWork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/work\n  method: get\n  operationId: searchWork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/work/{id}\n  method: get\n  operationId: getWork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/work/{id}\n  method: put\n  operationId: publishWork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/take\n  method: post\n  operationId: take\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/work/{id}/progress\n  method: put\n  operationId: progress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/work/{id}/hand_in\n  method: post\n  operationId: handIn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/work/{id}/pass\n  method: post\n  operationId: pass\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/work/{id}/ask\n  method: post\n  operationId: ask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/work/{id}/reply\n  method: post\n  operationId: reply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/work/{id}/assign\n  method: post\n  operationId:\
  \ assign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/working\n  method: get\n  operationId: working\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks\n  method: get\n  operationId: listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/next\n  method: post\n  operationId: takeNextTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/board\n  method: get\n  operationId: board\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/log\n  method: get\n  operationId: log\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shots\n  method: post\n  operationId: uploadScreenshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads\n  method: post\n  operationId: createUploadLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{token}\n  method: put\n  operationId: sendToUploadLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /w/{id}/{key}.md\n  method: get\n  operationId: readSharedWork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/passalong-dev/agentic-access/passalong-dev-agentic-access.yml
summary_line: 28 operations · 16 acting
tags:
- Artificial Intelligence
- Collaboration
- Productivity
- Agents
- Platform
---
