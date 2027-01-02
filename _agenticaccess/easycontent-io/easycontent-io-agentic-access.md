---
acting_count: 46
action_class_counts:
  acting: 46
  connected: 36
api_specs:
- filename: easycontent-io-account-and-projects-api-openapi.yml
  format: yaml
  label: EasyContent Account and projects API
  slug: easycontent-io-account-and-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-account-and-projects-api-openapi.yml
- filename: easycontent-io-briefs-api-openapi.yml
  format: yaml
  label: EasyContent Briefs API
  slug: easycontent-io-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-briefs-api-openapi.yml
- filename: easycontent-io-comments-api-openapi.yml
  format: yaml
  label: EasyContent Comments API
  slug: easycontent-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-comments-api-openapi.yml
- filename: easycontent-io-content-items-api-openapi.yml
  format: yaml
  label: EasyContent Content items API
  slug: easycontent-io-content-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-content-items-api-openapi.yml
- filename: easycontent-io-custom-structure-api-openapi.yml
  format: yaml
  label: EasyContent Custom Structure API
  slug: easycontent-io-custom-structure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-custom-structure-api-openapi.yml
- filename: easycontent-io-fields-and-suggestions-api-openapi.yml
  format: yaml
  label: EasyContent Fields and suggestions API
  slug: easycontent-io-fields-and-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-fields-and-suggestions-api-openapi.yml
- filename: easycontent-io-files-api-openapi.yml
  format: yaml
  label: EasyContent Files API
  slug: easycontent-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-files-api-openapi.yml
- filename: easycontent-io-folders-api-openapi.yml
  format: yaml
  label: EasyContent Folders API
  slug: easycontent-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-folders-api-openapi.yml
- filename: easycontent-io-history-and-activity-api-openapi.yml
  format: yaml
  label: EasyContent History and activity API
  slug: easycontent-io-history-and-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-history-and-activity-api-openapi.yml
- filename: easycontent-io-share-links-api-openapi.yml
  format: yaml
  label: EasyContent Share links API
  slug: easycontent-io-share-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-share-links-api-openapi.yml
- filename: easycontent-io-tags-and-categories-api-openapi.yml
  format: yaml
  label: EasyContent Tags and categories API
  slug: easycontent-io-tags-and-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-tags-and-categories-api-openapi.yml
- filename: easycontent-io-templates-api-openapi.yml
  format: yaml
  label: EasyContent Templates API
  slug: easycontent-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-templates-api-openapi.yml
- filename: easycontent-io-users-api-openapi.yml
  format: yaml
  label: EasyContent Users API
  slug: easycontent-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-users-api-openapi.yml
- filename: easycontent-io-versions-api-openapi.yml
  format: yaml
  label: EasyContent Versions API
  slug: easycontent-io-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-versions-api-openapi.yml
- filename: easycontent-io-workflow-and-assignments-api-openapi.yml
  format: yaml
  label: EasyContent Workflow and assignments API
  slug: easycontent-io-workflow-and-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-workflow-and-assignments-api-openapi.yml
- filename: easycontent-io-zapier-api-openapi.yml
  format: yaml
  label: EasyContent Zapier API
  slug: easycontent-io-zapier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-zapier-api-openapi.yml
- filename: easycontent-io-styleguides-api-openapi.yml
  format: yaml
  label: EasyContent Styleguides API
  slug: easycontent-io-styleguides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-styleguides-api-openapi.yml
consequence_counts:
  read: 36
  safety-critical: 1
  write: 45
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: EasyContent Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /projects/{projectId}/content-items/{itemId}/share-link
operation_count: 82
overview: 'EasyContent exposes 82 API operations that an AI agent could call, of which 46 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 36 read, 45 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EasyContent
provider_slug: easycontent-io
slug: easycontent-io-agentic-access
source_filename: easycontent-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/easycontent-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 82\n  by_action_class:\n    connected: 36\n    acting: 46\n  by_consequence:\n    read: 36\n    write: 45\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /auth\n  method: get\n  operationId: v3GetAuth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/briefs\n  method: get\n  operationId: v3ListBriefs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/briefs\n\
  \  method: post\n  operationId: v3CreateBrief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/briefs/{briefId}\n  method: get\n  operationId: v3GetBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/briefs/{briefId}\n  method: delete\n  operationId: v3DeleteBrief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/briefs/{briefId}\n  method: patch\n \
  \ operationId: v3UpdateBrief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/categories\n  method: get\n  operationId: v3ListCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/categories\n  method: post\n  operationId: v3CreateCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/categories/{categoryId}\n  method: get\n  operationId: v3GetCategory\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/comments\n  method: get\n  operationId: v3ListComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/comments/{commentId}\n  method: get\n  operationId: v3GetComment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/comments/{commentId}\n  method: delete\n  operationId: v3DeleteComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /projects/{projectId}/comments/{commentId}/replies\n  method: post\n  operationId: v3ReplyToComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/comments/{commentId}/resolve\n  method: post\n  operationId: v3ResolveComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/comments/{commentId}/reopen\n  method: post\n  operationId: v3ReopenComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/comments/{commentId}/replies/{replyId}\n  method: delete\n  operationId: v3DeleteCommentReply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/comments\n  method: get\n  operationId: v3ListContentItemComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/content-items/{itemId}/comments\n  method: post\n  operationId: v3AddContentItemComment\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/fields/{fieldId}/files\n  method: post\n  operationId: v3AttachFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/fields/{fieldId}/files/{fileId}\n  method: delete\n  operationId: v3RemoveFileFromField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/fields\n  method: patch\n  operationId: v3UpdateContentItemFields\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/structure/tabs\n  method: post\n  operationId: v3AddStructureTab\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/structure/fields\n  method: post\n  operationId: v3AddStructureField\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/structure/tabs/{tabId}\n  method: delete\n  operationId: v3DeleteStructureTab\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/structure/tabs/{tabId}\n  method: patch\n  operationId: v3UpdateStructureTab\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/structure/fields/{fieldId}\n  method: delete\n  operationId: v3DeleteStructureField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/structure/fields/{fieldId}\n  method: patch\n  operationId: v3UpdateStructureField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/structure/tabs/{tabId}/duplicate\n  method: post\n  operationId: v3DuplicateStructureTab\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/suggestions\n  method: post\n  operationId: v3ApplySuggestions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/versions\n  method: get\n  operationId: v3ListVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/content-items/{itemId}/versions\n  method:\
  \ post\n  operationId: v3SaveVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/versions/{versionId}\n  method: get\n  operationId: v3GetVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/content-items/{itemId}/versions/{versionId}\n  method: patch\n  operationId: v3NameVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/versions/compare\n\
  \  method: get\n  operationId: v3CompareVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/content-items/{itemId}/versions/{versionId}/restore\n  method: post\n  operationId: v3RestoreVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items\n  method: get\n  operationId: v3ListContentItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/content-items\n  method: post\n  operationId: v3CreateContentItem\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}\n  method: get\n  operationId: v3GetContentItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/content-items/{itemId}\n  method: delete\n  operationId: v3DeleteContentItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}\n  method: patch\n  operationId: v3UpdateContentItem\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/status\n  method: post\n  operationId: v3ChangeContentItemStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/template\n  method: post\n  operationId: v3ChangeItemTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/duplicate\n  method: post\n  operationId: v3DuplicateContentItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/copy\n  method: post\n  operationId: v3CopyContentItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/assignments/{statusId}\n  method: put\n  operationId: v3AssignContentItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content-items\n  method: get\n  operationId: v3FindContentItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/files\n  method: get\n  operationId: v3ListFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/files\n  method: post\n  operationId: v3AddFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /projects/{projectId}/files/{fileId}\n  method: get\n  operationId: v3GetFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/files/{fileId}\n  method: delete\n  operationId: v3DeleteFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/file-folders\n  method: get\n  operationId: v3ListFileFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/folders\n  method: get\n  operationId: v3ListFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/folders\n  method: post\n  operationId: v3CreateFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/folders/{folderId}\n  method: delete\n  operationId: v3DeleteFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/folders/{folderId}\n  method: patch\n  operationId: v3UpdateFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects\n  method: get\n  operationId: v3ListProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: post\n  operationId: v3CreateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}\n  method: get\n  operationId: v3GetProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/content-items/{itemId}/share-link\n\
  \  method: get\n  operationId: v3GetShareLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/content-items/{itemId}/share-link\n  method: put\n  operationId: v3UpsertShareLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/content-items/{itemId}/share-link\n  method: delete\n  operationId: v3DisableShareLink\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit:\
  \ required\n- path: /projects/{projectId}/style-guides\n  method: get\n  operationId: v3ListStyleGuides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/tags\n  method: get\n  operationId: v3ListTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/tags\n  method: post\n  operationId: v3CreateTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/tags/{tagId}\n  method: delete\n  operationId: v3DeleteTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/tags/{tagId}\n  method: patch\n  operationId: v3UpdateTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/templates\n  method: get\n  operationId: v3ListTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/templates/{templateId}\n  method: get\n  operationId: v3GetTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/status-history\n  method: get\n  operationId: v3ListStatusHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/activity\n  method: get\n  operationId: v3ListActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/users\n  method: get\n  operationId: v3ListUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/workflow\n  method: get\n  operationId: v3GetWorkflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /zapier/auth\n  method:\
  \ get\n  operationId: zapierAuth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /zapier/actions/create/change_item_status\n  method: post\n  operationId: zapierChangeItemStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /zapier/actions/create/change_item_assignees_and_due_dates\n  method: post\n  operationId: zapierChangeItemAssigneesAndDueDates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /zapier/actions/create/create_an_item\n\
  \  method: post\n  operationId: zapierCreateAnItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /zapier/resources/projects\n  method: get\n  operationId: zapierListProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /zapier/resources/articles\n  method: get\n  operationId: zapierListArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /zapier/resources/statuses\n  method: get\n  operationId: zapierListStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /zapier/resources/templates\n  method: get\n  operationId: zapierListTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /zapier/resources/categories\n  method: get\n  operationId: zapierListCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /zapier/resources/users-that-can-be-assigned-to-status\n  method: get\n  operationId: zapierListAssignableUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/easycontent-io/agentic-access/easycontent-io-agentic-access.yml
summary_line: 82 operations · 46 acting · 1 human-in-the-loop
tags:
- Company
- Content Management
- Content Workflow
- Approvals
- Collaboration
- Marketing
- MCP
- Webhook
---
