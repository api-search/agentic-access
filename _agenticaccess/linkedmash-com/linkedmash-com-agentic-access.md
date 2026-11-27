---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 12
api_specs:
- filename: linkedmash-com-analytics-api-openapi.yml
  format: yaml
  label: LinkedMash Analytics API
  slug: linkedmash-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkedmash-com/openapi/linkedmash-com-analytics-api-openapi.yml
- filename: linkedmash-com-bookmarks-api-openapi.yml
  format: yaml
  label: LinkedMash Bookmarks API
  slug: linkedmash-com-bookmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkedmash-com/openapi/linkedmash-com-bookmarks-api-openapi.yml
- filename: linkedmash-com-drafts-api-openapi.yml
  format: yaml
  label: LinkedMash Drafts API
  slug: linkedmash-com-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkedmash-com/openapi/linkedmash-com-drafts-api-openapi.yml
- filename: linkedmash-com-labels-api-openapi.yml
  format: yaml
  label: LinkedMash Labels API
  slug: linkedmash-com-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkedmash-com/openapi/linkedmash-com-labels-api-openapi.yml
- filename: linkedmash-com-media-api-openapi.yml
  format: yaml
  label: LinkedMash Media API
  slug: linkedmash-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkedmash-com/openapi/linkedmash-com-media-api-openapi.yml
- filename: linkedmash-com-queue-api-openapi.yml
  format: yaml
  label: LinkedMash Queue API
  slug: linkedmash-com-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkedmash-com/openapi/linkedmash-com-queue-api-openapi.yml
- filename: linkedmash-com-schedule-api-openapi.yml
  format: yaml
  label: LinkedMash Schedule API
  slug: linkedmash-com-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkedmash-com/openapi/linkedmash-com-schedule-api-openapi.yml
consequence_counts:
  read: 12
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LinkedMash Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'LinkedMash exposes 26 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 14 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LinkedMash
provider_slug: linkedmash-com
slug: linkedmash-com-agentic-access
source_filename: linkedmash-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/linkedmash-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 12\n    acting: 14\n  by_consequence:\n    read: 12\n    write: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/bookmarks\n  method: get\n  operationId: fetchSavedPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - library:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookmarks/count\n  method: get\n  operationId: countSavedPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - library:read\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/labels\n  method: get\n  operationId: listLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - library:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/labels/add\n  method: post\n  operationId: addLabelsToBookmarks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - library:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/labels/remove\n  method: post\n  operationId: removeLabelsFromBookmarks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - library:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookmarks/{id}\n  method: get\n  operationId: getBookmark\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - library:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts\n  method: post\n  operationId: createDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts\n  method: get\n  operationId: listDrafts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/{id}\n  method: get\n  operationId: getDraft\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/{id}\n  method: patch\n  operationId: updateDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}\n  method: delete\n  operationId: deleteDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/media/upload\n  method: post\n  operationId: uploadMedia\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}/schedule\n  method: post\n  operationId: schedulePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/queue\n  method: get\n  operationId: getQueue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/queue/slots\n  method: get\n  operationId: getPostingSlots\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/queue/{scheduleId}\n  method: delete\n  operationId: cancelScheduledPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/queue/{scheduleId}/reschedule\n  method: post\n  operationId: reschedulePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedule\n  method: get\n  operationId:\
  \ getPostingSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schedule\n  method: put\n  operationId: setPostingSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analytics\n  method: get\n  operationId: getAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/posts\n  method: get\n  operationId: getPostAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/labels/add-by-filter\n  method: post\n  operationId: bulkAddLabelByFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - library:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/labels/remove-by-filter\n  method: post\n  operationId: bulkRemoveLabelByFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - library:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/bulk\n  method: post\n  operationId: bulkUpdateBookmarksByFilter\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - library:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/exports/pdf\n  method: post\n  operationId: startPdfExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - exports:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/exports/pdf/jobs/{job_id}\n  method: get\n  operationId: getPdfExportJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - exports:read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/linkedmash-com/agentic-access/linkedmash-com-agentic-access.yml
summary_line: 26 operations · 14 acting
tags:
- LinkedIn Integration
- Content Management
- Data Export
- AI Integration
- Productivity
---
