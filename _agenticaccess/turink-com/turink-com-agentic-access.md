---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 19
api_specs:
- filename: turink-com-account-api-key-controller-api-openapi.yml
  format: yaml
  label: Turink Account API Key Controller API
  slug: turink-com-account-api-key-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-account-api-key-controller-api-openapi.yml
- filename: turink-com-account-note-color-controller-api-openapi.yml
  format: yaml
  label: Turink Account Note Color Controller API
  slug: turink-com-account-note-color-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-account-note-color-controller-api-openapi.yml
- filename: turink-com-account-storage-controller-api-openapi.yml
  format: yaml
  label: Turink Account Storage Controller API
  slug: turink-com-account-storage-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-account-storage-controller-api-openapi.yml
- filename: turink-com-auth-controller-api-openapi.yml
  format: yaml
  label: Turink Auth Controller API
  slug: turink-com-auth-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-auth-controller-api-openapi.yml
- filename: turink-com-document-controller-api-openapi.yml
  format: yaml
  label: Turink Document Controller API
  slug: turink-com-document-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-document-controller-api-openapi.yml
- filename: turink-com-document-edit-controller-api-openapi.yml
  format: yaml
  label: Turink Document Edit Controller API
  slug: turink-com-document-edit-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-document-edit-controller-api-openapi.yml
- filename: turink-com-document-note-controller-api-openapi.yml
  format: yaml
  label: Turink Document Note Controller API
  slug: turink-com-document-note-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-document-note-controller-api-openapi.yml
- filename: turink-com-group-controller-api-openapi.yml
  format: yaml
  label: Turink Group Controller API
  slug: turink-com-group-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-group-controller-api-openapi.yml
- filename: turink-com-image-controller-api-openapi.yml
  format: yaml
  label: Turink Image Controller API
  slug: turink-com-image-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-image-controller-api-openapi.yml
- filename: turink-com-my-note-controller-api-openapi.yml
  format: yaml
  label: Turink My Note Controller API
  slug: turink-com-my-note-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-my-note-controller-api-openapi.yml
- filename: turink-com-public-docs-controller-api-openapi.yml
  format: yaml
  label: Turink Public Docs Controller API
  slug: turink-com-public-docs-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-public-docs-controller-api-openapi.yml
- filename: turink-com-share-meta-controller-api-openapi.yml
  format: yaml
  label: Turink Share Meta Controller API
  slug: turink-com-share-meta-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-share-meta-controller-api-openapi.yml
consequence_counts:
  physical: 1
  read: 19
  safety-critical: 2
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Turink Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/account/api-keys/{id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/account/note-colors/reset
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/auth/withdraw
operation_count: 47
overview: 'Turink exposes 47 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 25 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Turink
provider_slug: turink-com
slug: turink-com-agentic-access
source_filename: turink-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/postmd-turink-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 47\n  by_action_class:\n    connected: 19\n    acting: 28\n  by_consequence:\n    read: 19\n    write: 25\n    physical: 1\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/groups\n  method: get\n  operationId: list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/groups\n  method: post\n  operationId: create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/groups/{groupId}/update\n  method: post\n  operationId: update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/groups/{groupId}/delete\n  method: post\n  operationId: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/documents\n  method: post\n  operationId: upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/documents/{docCode}/update\n  method: post\n  operationId: update_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/documents/{docCode}/notes\n  method: get\n  operationId: list_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/documents/{docCode}/notes\n  method: post\n  operationId: create_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/documents/{docCode}/notes/{noteId}/update\n  method: post\n  operationId: update_2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/documents/{docCode}/notes/{noteId}/resolve\n  method: post\n  operationId: resolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/documents/{docCode}/notes/{noteId}/delete\n  method: post\n  operationId: delete_1\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/documents/{docCode}/group\n  method: post\n  operationId: moveToGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/documents/{docCode}/edit/takeover\n  method: post\n  operationId: takeover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/documents/{docCode}/edit/start\n\
  \  method: post\n  operationId: start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/documents/{docCode}/edit/publish\n  method: post\n  operationId: publish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/documents/{docCode}/edit/discard\n  method: post\n  operationId: discard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/documents/{docCode}/edit/content\n  method: get\n  operationId: readContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/documents/{docCode}/edit/content\n  method: post\n  operationId: saveContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/documents/{docCode}/delete\n  method: post\n  operationId: delete_2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/documents/bulk\n  method: post\n  operationId: uploadBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/withdraw\n  method: post\n  operationId: withdraw\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/register\n  method: post\n  operationId: register\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/refresh\n  method: post\n  operationId: refresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/me/password\n  method: post\n  operationId: changePassword\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/me/language\n  method: post\n  operationId: updateLanguage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/logout\n  method: post\n  operationId: logout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/login\n  method: post\n  operationId: login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/note-colors\n  method: get\n  operationId: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/note-colors\n  method: post\n  operationId: save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/note-colors/reset\n  method: post\n  operationId: reset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/account/api-keys\n  method: get\n  operationId: list_2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/api-keys\n  method: post\n  operationId: create_2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/api-keys/{id}/revoke\n  method: post\n  operationId: revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /uploads/{file}\n  method: get\n  operationId: image\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /share/{docCode}\n  method: get\n  operationId: preview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: llmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docs\n  method: get\n  operationId: index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docs/{slug}\n  method: get\n  operationId: doc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/notes\n  method: get\n  operationId: mine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/groups/{groupId}/documents\n  method: get\n  operationId: documents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/documents/{docCode}\n  method: get\n  operationId: view\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/documents/{docCode}/raw\n  method: get\n  operationId: raw\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/documents/{docCode}/meta\n  method: get\n  operationId: meta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/documents/{docCode}/edit/status\n  method: get\n  operationId: status\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/me\n  method: get\n  operationId: me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/storage\n  method: get\n  operationId: storage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/api-key-scopes\n  method: get\n  operationId: scopeOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/turink-com/agentic-access/turink-com-agentic-access.yml
summary_line: 47 operations · 28 acting · 2 human-in-the-loop
tags:
- Agentic Engineering
- AI Agents
- macOS Utilities
- Research Publications
- Markdown Sharing
- Transcription
---
