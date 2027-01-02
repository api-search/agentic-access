---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 7
api_specs:
- filename: tweetsmash-com-bookmarks-api-openapi.yml
  format: yaml
  label: Tweetsmash Bookmarks API
  slug: tweetsmash-com-bookmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetsmash-com/openapi/tweetsmash-com-bookmarks-api-openapi.yml
- filename: tweetsmash-com-exports-api-openapi.yml
  format: yaml
  label: Tweetsmash Exports API
  slug: tweetsmash-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetsmash-com/openapi/tweetsmash-com-exports-api-openapi.yml
- filename: tweetsmash-com-labels-api-openapi.yml
  format: yaml
  label: Tweetsmash Labels API
  slug: tweetsmash-com-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetsmash-com/openapi/tweetsmash-com-labels-api-openapi.yml
- filename: tweetsmash-com-smart-views-api-openapi.yml
  format: yaml
  label: Tweetsmash Smart views API
  slug: tweetsmash-com-smart-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetsmash-com/openapi/tweetsmash-com-smart-views-api-openapi.yml
consequence_counts:
  read: 7
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tweetsmash Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Tweetsmash exposes 14 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tweetsmash
provider_slug: tweetsmash-com
slug: tweetsmash-com-agentic-access
source_filename: tweetsmash-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/tweetsmash-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 7\n    acting: 7\n  by_consequence:\n    read: 7\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /bookmarks\n  method: get\n  operationId: FetchSavedPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labels\n  method: get\n  operationId: ManageLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labels/add\n  method: post\n  operationId:\
  \ AddLabels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /labels/remove\n  method: post\n  operationId: RemoveLabels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bookmarks/{id}\n  method: get\n  operationId: GetBookmark\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labels/add-by-filter\n  method: post\n  operationId: AddLabelsByFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /views\n  method: get\n  operationId: ListSmartViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /views/{slug}\n  method: get\n  operationId: GetSmartView\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /views/{slug}/bookmarks\n  method: get\n  operationId: GetSmartViewBookmarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports/pdf\n  method: post\n  operationId: ExportPDF\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exports/csv\n  method: post\n  operationId: ExportCSV\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exports/json\n  method: post\n  operationId: ExportJSON\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exports/{job_id}\n  method: get\n  operationId: GetExportJob\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labels/batch\n  method: post\n  operationId: BatchLabels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tweetsmash-com/agentic-access/tweetsmash-com-agentic-access.yml
summary_line: 14 operations · 7 acting
tags:
- Company
- Bookmarks
- XPlatform
- Artificial Intelligence
---
