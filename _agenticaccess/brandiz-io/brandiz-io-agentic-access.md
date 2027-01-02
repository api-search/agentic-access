---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 14
api_specs:
- filename: brandiz-io-business-api-openapi.yml
  format: yaml
  label: Brandiz.io Business API
  slug: brandiz-io-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-business-api-openapi.yml
- filename: brandiz-io-calendar-api-openapi.yml
  format: yaml
  label: Brandiz.io Calendar API
  slug: brandiz-io-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-calendar-api-openapi.yml
- filename: brandiz-io-channels-api-openapi.yml
  format: yaml
  label: Brandiz.io Channels API
  slug: brandiz-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-channels-api-openapi.yml
- filename: brandiz-io-ideas-api-openapi.yml
  format: yaml
  label: Brandiz.io Ideas API
  slug: brandiz-io-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-ideas-api-openapi.yml
- filename: brandiz-io-me-api-openapi.yml
  format: yaml
  label: Brandiz.io Me API
  slug: brandiz-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-me-api-openapi.yml
- filename: brandiz-io-media-api-openapi.yml
  format: yaml
  label: Brandiz.io Media API
  slug: brandiz-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-media-api-openapi.yml
- filename: brandiz-io-openapi-json-api-openapi.yml
  format: yaml
  label: Brandiz.io Openapi.json API
  slug: brandiz-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-openapi-json-api-openapi.yml
- filename: brandiz-io-package-api-openapi.yml
  format: yaml
  label: Brandiz.io Package API
  slug: brandiz-io-package-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-package-api-openapi.yml
- filename: brandiz-io-posts-api-openapi.yml
  format: yaml
  label: Brandiz.io Posts API
  slug: brandiz-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-posts-api-openapi.yml
- filename: brandiz-io-results-api-openapi.yml
  format: yaml
  label: Brandiz.io Results API
  slug: brandiz-io-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-results-api-openapi.yml
- filename: brandiz-io-settings-api-openapi.yml
  format: yaml
  label: Brandiz.io Settings API
  slug: brandiz-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-settings-api-openapi.yml
- filename: brandiz-io-working-api-openapi.yml
  format: yaml
  label: Brandiz.io Working API
  slug: brandiz-io-working-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-working-api-openapi.yml
consequence_counts:
  read: 14
  safety-critical: 1
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Brandiz.io Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /posts/{id}/stop
operation_count: 31
overview: 'Brandiz.io exposes 31 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 16 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Brandiz.io
provider_slug: brandiz-io
slug: brandiz-io-agentic-access
source_filename: brandiz-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/brandiz-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 14\n    acting: 17\n  by_consequence:\n    read: 14\n    write: 16\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /me\n  method: get\n  operationId: me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /business\n  method: get\n  operationId: getBusiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ideas\n  method: get\n  operationId:\
  \ getIdeas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels\n  method: get\n  operationId: getChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calendar\n  method: get\n  operationId: getCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /package\n  method: get\n  operationId: getPackage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings\n  method: get\n  operationId: getSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings\n\
  \  method: patch\n  operationId: changeSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /results\n  method: get\n  operationId: getResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /working\n  method: get\n  operationId: getWorking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /working/{id}/version\n  method: post\n  operationId: makeOurVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts\n  method: post\n  operationId: addPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/own\n  method: post\n  operationId: addOwnPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/ask\n  method: post\n\
  \  operationId: askTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}\n  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{id}\n  method: patch\n  operationId: editPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{id}/poster\n  method: post\n  operationId: makePoster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/reel\n  method: post\n  operationId: makeReel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/schedule\n  method: post\n  operationId: schedulePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/reschedule\n  method: post\n  operationId: reschedulePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/stop\n  method: post\n  operationId: stopPost\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /posts/{id}/approve\n  method: post\n  operationId: approvePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/changes\n  method: post\n  operationId: askForChanges\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/disapprove\n  method: post\n  operationId: disapprovePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media\n  method: post\n  operationId: uploadMedia\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/uploads\n  method: post\n  operationId: startUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/uploads/finish\n  method: post\n  operationId: finishUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/file\n  method: get\n  operationId: getMediaFile\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: openApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/brandiz-io/agentic-access/brandiz-io-agentic-access.yml
summary_line: 31 operations · 17 acting · 1 human-in-the-loop
tags:
- Company
- Social Media
- Content Creation
- Marketing
- Artificial Intelligence
- Scheduling
- MCP
- Agents
---
