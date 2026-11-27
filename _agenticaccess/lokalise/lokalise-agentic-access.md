---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 19
api_specs:
- filename: lokalise-files-api-openapi.yml
  format: yaml
  label: Lokalise Files API
  slug: lokalise-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-files-api-openapi.yml
- filename: lokalise-keys-api-openapi.yml
  format: yaml
  label: Lokalise Keys API
  slug: lokalise-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-keys-api-openapi.yml
- filename: lokalise-projects-api-openapi.yml
  format: yaml
  label: Lokalise Projects API
  slug: lokalise-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-projects-api-openapi.yml
- filename: lokalise-branches-api-openapi.yml
  format: yaml
  label: Lokalise Branches API
  slug: lokalise-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-branches-api-openapi.yml
- filename: lokalise-comments-api-openapi.yml
  format: yaml
  label: Lokalise Comments API
  slug: lokalise-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-comments-api-openapi.yml
- filename: lokalise-languages-api-openapi.yml
  format: yaml
  label: Lokalise Languages API
  slug: lokalise-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-languages-api-openapi.yml
- filename: lokalise-queued-processes-api-openapi.yml
  format: yaml
  label: Lokalise Queued Processes API
  slug: lokalise-queued-processes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-queued-processes-api-openapi.yml
- filename: lokalise-screenshots-api-openapi.yml
  format: yaml
  label: Lokalise Screenshots API
  slug: lokalise-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-screenshots-api-openapi.yml
- filename: lokalise-tasks-api-openapi.yml
  format: yaml
  label: Lokalise Tasks API
  slug: lokalise-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-tasks-api-openapi.yml
- filename: lokalise-translations-api-openapi.yml
  format: yaml
  label: Lokalise Translations API
  slug: lokalise-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-translations-api-openapi.yml
consequence_counts:
  read: 19
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Lokalise Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 46
overview: 'Lokalise exposes 46 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 27 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lokalise
provider_slug: lokalise
slug: lokalise-agentic-access
source_filename: lokalise-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/lokalise-branches-api-openapi.yml, openapi/lokalise-comments-api-openapi.yml,\n  openapi/lokalise-files-api-openapi.yml, openapi/lokalise-keys-api-openapi.yml, openapi/lokalise-languages-api-openapi.yml,\n  openapi/lokalise-projects-api-openapi.yml, openapi/lokalise-queued-processes-api-openapi.yml,\n  openapi/lokalise-screenshots-api-openapi.yml, openapi/lokalise-tasks-api-openapi.yml, openapi/lokalise-translations-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    connected: 19\n    acting: 27\n  by_consequence:\n    read: 19\n    write: 27\n  human_in_the_loop_required: 0\noperations:\n- path: /projects/{project_id}/branches\n  method: get\n\
  \  operationId: ListAllBranches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/branches\n  method: post\n  operationId: CreateABranch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/branches/{branch_id}\n  method: get\n  operationId: RetrieveABranch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/branches/{branch_id}\n  method: put\n  operationId: UpdateABranch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/branches/{branch_id}\n  method: delete\n  operationId: DeleteABranch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/branches/{branch_id}/merge\n  method: post\n  operationId: MergeABranch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/comments\n  method: get\n  operationId:\
  \ ListProjectComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}:{branch}/keys/{key_id}/comments\n  method: get\n  operationId: ListKeyComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}:{branch}/keys/{key_id}/comments\n  method: post\n  operationId: CreateComments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/keys/{key_id}/comments/{comment_id}\n  method: get\n  operationId: RetrieveAComment\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}:{branch}/keys/{key_id}/comments/{comment_id}\n  method: delete\n  operationId: DeleteAComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/files\n  method: get\n  operationId: ListAllFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}:{branch}/files/upload\n  method: post\n  operationId: UploadAFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/files/async-download\n  method: post\n  operationId: DownloadFiles(Async)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/files/download\n  method: post\n  operationId: DownloadFiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/files/{file_id}\n  method: delete\n  operationId: DeleteAFile\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/keys\n  method: get\n  operationId: ListAllKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}:{branch}/keys\n  method: post\n  operationId: CreateKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/keys\n  method: put\n  operationId: BulkUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/keys\n  method: delete\n  operationId: DeleteMultipleKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/keys/{key_id}\n  method: get\n  operationId: RetrieveAKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}:{branch}/keys/{key_id}\n  method: put\n  operationId: UpdateAKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/keys/{key_id}\n  method: delete\n  operationId: DeleteAKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/languages\n  method: get\n  operationId: ListProjectLanguages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}:{branch}/languages\n  method: post\n  operationId: CreateLanguages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/languages/{lang_id}\n  method: get\n  operationId: RetrieveALanguage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}:{branch}/languages/{lang_id}\n  method: put\n  operationId: UpdateALanguage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/languages/{lang_id}\n  method: delete\n  operationId: DeleteALanguage\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects\n  method: get\n  operationId: ListAllProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: post\n  operationId: CreateAProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}\n  method: get\n  operationId: RetrieveAProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /projects/{project_id}\n  method: put\n  operationId: UpdateAProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}\n  method: delete\n  operationId: DeleteAProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/empty\n  method: put\n  operationId: EmptyAProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/processes\n  method: get\n  operationId: ListAllProcesses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}:{branch}/processes/{process_id}\n  method: get\n  operationId: RetrieveAProcess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}:{branch}/screenshots/{screenshot_id}\n  method: put\n  operationId: UpdateAScreenshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/tasks\n\
  \  method: get\n  operationId: ListAllTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}:{branch}/tasks\n  method: post\n  operationId: CreateATask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/tasks/{task_id}/usage-metrics\n  method: get\n  operationId: RetrieveTaskUsageMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}:{branch}/tasks/{task_id}\n  method: get\n  operationId: RetrieveATask\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}:{branch}/tasks/{task_id}\n  method: put\n  operationId: UpdateATask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/tasks/{task_id}\n  method: delete\n  operationId: DeleteATask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}:{branch}/translations\n  method: get\n  operationId: ListAllTranslations\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}:{branch}/translations/{translation_id}\n  method: get\n  operationId: RetrieveATranslation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}:{branch}/translations/{translation_id}\n  method: put\n  operationId: UpdateATranslation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/lokalise/agentic-access/lokalise-agentic-access.yml
summary_line: 46 operations · 27 acting
tags:
- Localization
- Translation
- TMS
- AI Machine Translation
- REST
- Developer Tools
---
