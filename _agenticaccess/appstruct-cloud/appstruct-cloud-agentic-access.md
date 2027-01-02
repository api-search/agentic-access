---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 25
api_specs:
- filename: appstruct-cloud-analytics-api-openapi.yml
  format: yaml
  label: AppStruct Analytics API
  slug: appstruct-cloud-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-analytics-api-openapi.yml
- filename: appstruct-cloud-channels-api-openapi.yml
  format: yaml
  label: AppStruct Channels API
  slug: appstruct-cloud-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-channels-api-openapi.yml
- filename: appstruct-cloud-checks-api-openapi.yml
  format: yaml
  label: AppStruct Checks API
  slug: appstruct-cloud-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-checks-api-openapi.yml
- filename: appstruct-cloud-documents-api-openapi.yml
  format: yaml
  label: AppStruct Documents API
  slug: appstruct-cloud-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-documents-api-openapi.yml
- filename: appstruct-cloud-media-api-openapi.yml
  format: yaml
  label: AppStruct Media API
  slug: appstruct-cloud-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-media-api-openapi.yml
- filename: appstruct-cloud-posts-api-openapi.yml
  format: yaml
  label: AppStruct Posts API
  slug: appstruct-cloud-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-posts-api-openapi.yml
- filename: appstruct-cloud-presentations-api-openapi.yml
  format: yaml
  label: AppStruct Presentations API
  slug: appstruct-cloud-presentations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-presentations-api-openapi.yml
- filename: appstruct-cloud-publishing-api-openapi.yml
  format: yaml
  label: AppStruct Publishing API
  slug: appstruct-cloud-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-publishing-api-openapi.yml
- filename: appstruct-cloud-reports-api-openapi.yml
  format: yaml
  label: AppStruct Reports API
  slug: appstruct-cloud-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-reports-api-openapi.yml
- filename: appstruct-cloud-sites-api-openapi.yml
  format: yaml
  label: AppStruct Sites API
  slug: appstruct-cloud-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-sites-api-openapi.yml
- filename: appstruct-cloud-spreadsheets-api-openapi.yml
  format: yaml
  label: AppStruct Spreadsheets API
  slug: appstruct-cloud-spreadsheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-spreadsheets-api-openapi.yml
- filename: appstruct-cloud-values-api-openapi.yml
  format: yaml
  label: AppStruct Values API
  slug: appstruct-cloud-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-values-api-openapi.yml
- filename: appstruct-cloud-drafts-api-openapi.yml
  format: yaml
  label: AppStruct Drafts API
  slug: appstruct-cloud-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-drafts-api-openapi.yml
- filename: appstruct-cloud-editing-api-openapi.yml
  format: yaml
  label: AppStruct Editing API
  slug: appstruct-cloud-editing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-editing-api-openapi.yml
consequence_counts:
  read: 25
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AppStruct Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 46
overview: 'AppStruct exposes 46 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read and 21 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AppStruct
provider_slug: appstruct-cloud
slug: appstruct-cloud-agentic-access
source_filename: appstruct-cloud-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/appstruct-cloud-docs-openapi.yml, openapi/appstruct-cloud-seo-openapi.yml, openapi/appstruct-cloud-sheets-openapi.yml,\n  openapi/appstruct-cloud-slides-openapi.yml, openapi/appstruct-cloud-social-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    connected: 25\n    acting: 21\n  by_consequence:\n    read: 25\n    write: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/docs/documents\n  method: get\n  operationId: listDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/docs/documents\n  method: post\n  operationId: createDocument\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/docs/documents/{documentId}\n  method: get\n  operationId: getDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/docs/documents/{documentId}:batchUpdate\n  method: post\n  operationId: batchUpdateDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seo/projects\n  method: get\n  operationId: list_projects\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seo/projects/{project_id}/reports/latest\n  method: get\n  operationId: get_latest_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seo/projects/{project_id}/reports/{audit_id}\n  method: get\n  operationId: get_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seo/projects/{project_id}/reports/{audit_id}/pages\n  method: get\n  operationId: list_pages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seo/projects/{project_id}/reports/{audit_id}/prepared-changes\n  method: get\n  operationId: list_prepared_changes\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seo/projects/{project_id}/actions\n  method: get\n  operationId: list_actions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seo/projects/{project_id}/actions\n  method: post\n  operationId: create_action\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seo/projects/{project_id}/actions/{action_id}\n  method: get\n  operationId: get_action\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seo/projects/{project_id}/actions/{action_id}\n\
  \  method: put\n  operationId: update_draft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seo/projects/{project_id}/prepared-drafts\n  method: post\n  operationId: save_prepared_draft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seo/projects/{project_id}/checks\n  method: post\n  operationId: start_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seo/projects/{project_id}/checks/{check_id}\n  method: get\n  operationId: get_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seo/projects/{project_id}/checks/requests/{request_id}\n  method: get\n  operationId: find_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seo/projects/{project_id}/checks/{check_id}/cancel\n  method: post\n  operationId: cancel_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sheets/spreadsheets\n  method:\
  \ get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sheets/spreadsheets/{spreadsheetId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sheets/spreadsheets/{spreadsheetId}/sheets\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sheets/spreadsheets/{spreadsheetId}/sheets/{sheetId}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sheets/spreadsheets/{spreadsheetId}/formats/{range}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sheets/spreadsheets/{spreadsheetId}/values\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sheets/spreadsheets/{spreadsheetId}/values/batchUpdate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sheets/spreadsheets/{spreadsheetId}/values/{range}\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sheets/spreadsheets/{spreadsheetId}/values/{range}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sheets/spreadsheets/{spreadsheetId}/values/{range}/append\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/slides/presentations\n  method: get\n  operationId: listPresentations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/slides/presentations\n  method: post\n  operationId: createPresentation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/slides/presentations/{presentationId}\n  method: get\n  operationId: getPresentation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/slides/presentations/{presentationId}/slides/{slideId}\n  method: get\n  operationId: getSlide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/slides/presentations/{presentationId}:batchUpdate\n  method: post\n  operationId:\
  \ batchUpdatePresentation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social/channels\n  method: get\n  operationId: listChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social/media\n  method: get\n  operationId: listMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social/media\n  method: post\n  operationId: uploadMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social/posts\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social/posts\n  method: post\n  operationId: createPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social/posts/{postId}\n  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social/posts/{postId}\n  method: put\n  operationId: replacePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social/posts/{postId}\n  method: delete\n  operationId: deletePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social/posts/{postId}/validate\n  method: post\n  operationId: validatePost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social/posts/{postId}/schedule\n  method: post\n  operationId: schedulePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social/posts/{postId}/publish\n  method: post\n  operationId: publishPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social/posts/{postId}/cancel\n  method: post\n  operationId: cancelPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social/analytics\n  method: get\n  operationId: analytics\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/appstruct-cloud/agentic-access/appstruct-cloud-agentic-access.yml
summary_line: 46 operations · 21 acting
tags:
- App Builder
- No-Code
- Workspace
- Documents
- Spreadsheets
- Presentations
- Social Media
- SEO
- MCP
---
