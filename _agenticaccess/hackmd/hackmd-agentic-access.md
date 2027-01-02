---
acting_count: 29
action_class_counts:
  acting: 29
  connected: 30
api_specs:
- filename: hackmd-history-api-openapi.yml
  format: yaml
  label: HackMD History API
  slug: hackmd-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-history-api-openapi.yml
- filename: hackmd-profile-api-openapi.yml
  format: yaml
  label: HackMD Profile API
  slug: hackmd-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-profile-api-openapi.yml
- filename: hackmd-team-folders-api-openapi.yml
  format: yaml
  label: HackMD Team Folders API
  slug: hackmd-team-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-team-folders-api-openapi.yml
- filename: hackmd-team-notes-api-openapi.yml
  format: yaml
  label: HackMD Team Notes API
  slug: hackmd-team-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-team-notes-api-openapi.yml
- filename: hackmd-teams-api-openapi.yml
  format: yaml
  label: HackMD Teams API
  slug: hackmd-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-teams-api-openapi.yml
- filename: hackmd-trash-api-openapi.yml
  format: yaml
  label: HackMD Trash API
  slug: hackmd-trash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-trash-api-openapi.yml
- filename: hackmd-user-folders-api-openapi.yml
  format: yaml
  label: HackMD User Folders API
  slug: hackmd-user-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-user-folders-api-openapi.yml
- filename: hackmd-user-notes-api-openapi.yml
  format: yaml
  label: HackMD User Notes API
  slug: hackmd-user-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-user-notes-api-openapi.yml
- filename: hackmd-comments-api-openapi.yml
  format: yaml
  label: HackMD Comments API
  slug: hackmd-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-comments-api-openapi.yml
- filename: hackmd-team-webhooks-api-openapi.yml
  format: yaml
  label: HackMD Team Webhooks API
  slug: hackmd-team-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-team-webhooks-api-openapi.yml
- filename: hackmd-versions-api-openapi.yml
  format: yaml
  label: HackMD Versions API
  slug: hackmd-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-versions-api-openapi.yml
- filename: hackmd-webhooks-api-openapi.yml
  format: yaml
  label: HackMD Webhooks API
  slug: hackmd-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 30
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HackMD Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /folders/folder-order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /teams/{teampath}/folders/folder-order
operation_count: 59
overview: 'HackMD exposes 59 API operations that an AI agent could call, of which 29 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 27 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HackMD
provider_slug: hackmd
slug: hackmd-agentic-access
source_filename: hackmd-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/hackmd-comments-api-openapi.yml, openapi/hackmd-history-api-openapi.yml, openapi/hackmd-profile-api-openapi.yml,\n  openapi/hackmd-team-folders-api-openapi.yml, openapi/hackmd-team-notes-api-openapi.yml, openapi/hackmd-team-webhooks-api-openapi.yml,\n  openapi/hackmd-teams-api-openapi.yml, openapi/hackmd-trash-api-openapi.yml, openapi/hackmd-user-folders-api-openapi.yml,\n  openapi/hackmd-user-notes-api-openapi.yml, openapi/hackmd-versions-api-openapi.yml, openapi/hackmd-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 59\n  by_action_class:\n    connected: 30\n    acting: 29\n  by_consequence:\n    read: 30\n    write: 27\n    physical: 2\n  human_in_the_loop_required:\
  \ 0\noperations:\n- path: /notes/{noteId}/comments\n  method: get\n  operationId: ListNoteComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notes/{noteId}/comments/{commentId}\n  method: get\n  operationId: GetNoteComment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notes/{noteId}/comments/{commentId}/resolution\n  method: put\n  operationId: ResolveNoteComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notes/{noteId}/comments/{commentId}/resolution\n  method: delete\n  operationId: UnresolveNoteComment\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /history\n  method: get\n  operationId: GetHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: GetMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{teampath}/folders\n  method: get\n  operationId: ListTeamFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{teampath}/folders\n  method: post\n  operationId: CreateTeamFolder\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{teampath}/folders/folder-order\n  method: get\n  operationId: GetTeamFolderOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{teampath}/folders/folder-order\n  method: put\n  operationId: UpdateTeamFolderOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{teampath}/folders/{folderId}\n  method: get\n  operationId: GetTeamFolder\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{teampath}/folders/{folderId}\n  method: patch\n  operationId: UpdateTeamFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{teampath}/folders/{folderId}\n  method: delete\n  operationId: DeleteTeamFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{teampath}/notes\n  method: get\n  operationId: ListTeamNotes\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{teampath}/notes\n  method: post\n  operationId: CreateTeamNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{teampath}/notes/{noteId}\n  method: get\n  operationId: GetTeamNote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{teampath}/notes/{noteId}\n  method: patch\n  operationId: UpdateTeamNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{teampath}/notes/{noteId}\n  method: delete\n  operationId: DeleteTeamNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{teampath}/webhooks\n  method: get\n  operationId: ListTeamWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{teampath}/webhooks\n  method: post\n  operationId: CreateTeamWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /teams/{teampath}/webhooks/{hookId}\n  method: get\n  operationId: GetTeamWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{teampath}/webhooks/{hookId}\n  method: patch\n  operationId: UpdateTeamWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{teampath}/webhooks/{hookId}\n  method: delete\n  operationId: DeleteTeamWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /teams/{teampath}/webhooks/{hookId}/ping\n  method: post\n  operationId: PingTeamWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{teampath}/webhooks/{hookId}/deliveries\n  method: get\n  operationId: ListTeamWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{teampath}/webhooks/{hookId}/deliveries/export\n  method: get\n  operationId: ExportTeamWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{teampath}/webhooks/{hookId}/deliveries/{deliveryId}\n  method: get\n  operationId:\
  \ GetTeamWebhookDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams\n  method: get\n  operationId: ListTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trash\n  method: get\n  operationId: ListTrash\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trash/batch-restore\n  method: put\n  operationId: BatchRestore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trash/{noteId}/restore\n  method: put\n  operationId: RestoreNote\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{teampath}/trash\n  method: get\n  operationId: ListTeamTrash\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /folders\n  method: get\n  operationId: ListFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /folders\n  method: post\n  operationId: CreateFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /folders/folder-order\n  method: get\n  operationId: GetFolderOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /folders/folder-order\n  method: put\n  operationId: UpdateFolderOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folders/{folderId}\n  method: get\n  operationId: GetFolder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /folders/{folderId}\n  method: patch\n  operationId: UpdateFolder\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folders/{folderId}\n  method: delete\n  operationId: DeleteFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notes\n  method: get\n  operationId: ListNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notes\n  method: post\n  operationId: CreateNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notes/{noteId}\n  method: get\n  operationId: GetNote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notes/{noteId}\n  method: delete\n  operationId: DeleteNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notes/{noteId}\n  method: patch\n  operationId: UpdateNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /notes/{noteId}/images\n  method: post\n  operationId: UploadNoteImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notes/{noteId}/versions\n  method: get\n  operationId: ListVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notes/{noteId}/versions\n  method: post\n  operationId: CreateVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notes/{noteId}/versions\n\
  \  method: patch\n  operationId: UpdateVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notes/{noteId}/versions/compare\n  method: get\n  operationId: CompareVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notes/{noteId}/versions/{versionId}\n  method: get\n  operationId: GetVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: ListWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /webhooks\n  method: post\n  operationId: CreateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{hookId}\n  method: get\n  operationId: GetWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{hookId}\n  method: patch\n  operationId: UpdateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{hookId}\n  method: delete\n  operationId: DeleteWebhook\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{hookId}/ping\n  method: post\n  operationId: PingWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{hookId}/deliveries\n  method: get\n  operationId: ListWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{hookId}/deliveries/export\n  method: get\n  operationId: ExportWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{hookId}/deliveries/{deliveryId}\n  method: get\n  operationId: GetWebhookDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hackmd/agentic-access/hackmd-agentic-access.yml
summary_line: 59 operations · 29 acting
tags:
- Company
- Markdown
- Collaboration
- Documentation
- Note Taking
- Knowledge Base
- Productivity
- Content
---
