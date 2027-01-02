---
acting_count: 65
action_class_counts:
  acting: 65
  connected: 42
api_specs:
- filename: helpcenter-io-account-api-openapi.yml
  format: yaml
  label: HelpCenter.io Account API
  slug: helpcenter-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-account-api-openapi.yml
- filename: helpcenter-io-agent-help-centers-api-openapi.yml
  format: yaml
  label: HelpCenter.io Agent help centers API
  slug: helpcenter-io-agent-help-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-agent-help-centers-api-openapi.yml
- filename: helpcenter-io-ai-answers-api-openapi.yml
  format: yaml
  label: HelpCenter.io AI answers API
  slug: helpcenter-io-ai-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-ai-answers-api-openapi.yml
- filename: helpcenter-io-analytics-api-openapi.yml
  format: yaml
  label: HelpCenter.io Analytics API
  slug: helpcenter-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-analytics-api-openapi.yml
- filename: helpcenter-io-articles-api-openapi.yml
  format: yaml
  label: HelpCenter.io Articles API
  slug: helpcenter-io-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-articles-api-openapi.yml
- filename: helpcenter-io-categories-api-openapi.yml
  format: yaml
  label: HelpCenter.io Categories API
  slug: helpcenter-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-categories-api-openapi.yml
- filename: helpcenter-io-change-sets-api-openapi.yml
  format: yaml
  label: HelpCenter.io Change sets API
  slug: helpcenter-io-change-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-change-sets-api-openapi.yml
- filename: helpcenter-io-comments-api-openapi.yml
  format: yaml
  label: HelpCenter.io Comments API
  slug: helpcenter-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-comments-api-openapi.yml
- filename: helpcenter-io-custom-domain-api-openapi.yml
  format: yaml
  label: HelpCenter.io Custom domain API
  slug: helpcenter-io-custom-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-custom-domain-api-openapi.yml
- filename: helpcenter-io-images-api-openapi.yml
  format: yaml
  label: HelpCenter.io Images API
  slug: helpcenter-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-images-api-openapi.yml
- filename: helpcenter-io-imports-api-openapi.yml
  format: yaml
  label: HelpCenter.io Imports API
  slug: helpcenter-io-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-imports-api-openapi.yml
- filename: helpcenter-io-notes-api-openapi.yml
  format: yaml
  label: HelpCenter.io Notes API
  slug: helpcenter-io-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-notes-api-openapi.yml
- filename: helpcenter-io-redirects-api-openapi.yml
  format: yaml
  label: HelpCenter.io Redirects API
  slug: helpcenter-io-redirects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-redirects-api-openapi.yml
- filename: helpcenter-io-staged-changes-api-openapi.yml
  format: yaml
  label: HelpCenter.io Staged changes API
  slug: helpcenter-io-staged-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-staged-changes-api-openapi.yml
- filename: helpcenter-io-subfolder-hosting-api-openapi.yml
  format: yaml
  label: HelpCenter.io Subfolder hosting API
  slug: helpcenter-io-subfolder-hosting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-subfolder-hosting-api-openapi.yml
- filename: helpcenter-io-template-api-openapi.yml
  format: yaml
  label: HelpCenter.io Template API
  slug: helpcenter-io-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-template-api-openapi.yml
- filename: helpcenter-io-translations-api-openapi.yml
  format: yaml
  label: HelpCenter.io Translations API
  slug: helpcenter-io-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-translations-api-openapi.yml
- filename: helpcenter-io-webhooks-api-openapi.yml
  format: yaml
  label: HelpCenter.io Webhooks API
  slug: helpcenter-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-webhooks-api-openapi.yml
- filename: helpcenter-io-widget-and-faq-sections-api-openapi.yml
  format: yaml
  label: HelpCenter.io Widget and FAQ sections API
  slug: helpcenter-io-widget-and-faq-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-widget-and-faq-sections-api-openapi.yml
consequence_counts:
  physical: 3
  read: 42
  safety-critical: 1
  write: 61
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: HelpCenter.io Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/template/draft/discard
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/categories/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/categories/{categoryId}/articles/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/faq-sections/{sectionId}/articles/order
operation_count: 107
overview: 'HelpCenter.io exposes 107 API operations that an AI agent could call, of which 65 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 42 read, 61 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HelpCenter.io
provider_slug: helpcenter-io
slug: helpcenter-io-agentic-access
source_filename: helpcenter-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/helpcenter-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 107\n  by_action_class:\n    connected: 42\n    acting: 65\n  by_consequence:\n    read: 42\n    write: 61\n    physical: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1\n  method: get\n  operationId: getApiBanner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/export\n\
  \  method: get\n  operationId: exportContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public-articles\n  method: get\n  operationId: listPublicArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites\n  method: get\n  operationId: listSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/articles\n  method: get\n  operationId: listArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/articles\n  method: post\n\
  \  operationId: createArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/articles/bulk\n  method: post\n  operationId: bulkUpsertArticles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/articles/{articleId}\n  method: get\n  operationId: getArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/articles/{articleId}\n\
  \  method: patch\n  operationId: updateArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/articles/{articleId}\n  method: delete\n  operationId: deleteArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/articles/{articleId}/feedback\n  method: post\n  operationId: createArticleFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/categories\n  method: post\n  operationId: createCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/categories/order\n  method: put\n  operationId: reorderCategories\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - content.write\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/categories/{categoryId}\n  method: patch\n  operationId: updateCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/categories/{categoryId}\n  method: delete\n  operationId: deleteCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/categories/{categoryId}/articles/order\n  method: put\n  operationId: reorderCategoryArticles\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/articles/{articleId}/staged\n  method: get\n  operationId: getArticleStagedChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/articles/{articleId}/staged\n  method: patch\n  operationId: updateArticleStagedChanges\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/articles/{articleId}/staged\n  method: delete\n  operationId: discardArticleStagedChanges\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/articles/{articleId}/staged/publish\n  method: post\n  operationId: publishArticleStagedChanges\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/articles/{articleId}/versions\n  method: get\n  operationId: listArticleVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/articles/{articleId}/versions/{versionId}/restore\n  method: post\n  operationId: restoreArticleVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/change-sets\n  method: get\n  operationId: listChangeSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/change-sets\n  method: post\n  operationId:\
  \ createChangeSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/change-sets/{changeSetId}\n  method: get\n  operationId: getChangeSet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/change-sets/{changeSetId}\n  method: patch\n  operationId: updateChangeSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/change-sets/{changeSetId}\n\
  \  method: delete\n  operationId: deleteChangeSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/change-sets/{changeSetId}/items\n  method: post\n  operationId: addChangeSetItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/change-sets/{changeSetId}/items/{itemId}\n  method: delete\n  operationId: removeChangeSetItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/change-sets/{changeSetId}/publish\n  method: post\n  operationId: publishChangeSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/change-sets/{changeSetId}/schedule\n  method: delete\n  operationId: unscheduleChangeSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/change-sets/{changeSetId}/status\n  method: get\n  operationId: getChangeSetStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/articles/{articleId}/comments\n  method: get\n  operationId: listArticleComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/articles/{articleId}/comments\n  method: post\n  operationId: createArticleComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/comments\n  method: get\n  operationId:\
  \ listComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/comments/{commentId}\n  method: patch\n  operationId: moderateComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/comments/{commentId}\n  method: delete\n  operationId: deleteComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/articles/{articleId}/notes\n\
  \  method: get\n  operationId: listArticleNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - notes.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/articles/{articleId}/notes\n  method: post\n  operationId: createArticleNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - notes.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/articles/{articleId}/notes/{noteId}/replies\n  method: post\n  operationId: replyToArticleNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - notes.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /v1/articles/{articleId}/notes/{noteId}/resolve\n  method: post\n  operationId: resolveArticleNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - notes.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/images\n  method: get\n  operationId: listImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/images\n  method: post\n  operationId: uploadImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/images/bulk\n  method: post\n  operationId: bulkUploadImages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/images/uploads\n  method: post\n  operationId: createImageUploadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/images/uploads/{intent}\n  method: post\n  operationId: redeemImageUploadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/images/{imageId}\n  method: get\n  operationId: getImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/images/{imageId}\n  method: delete\n  operationId: deleteImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/translations\n  method: get\n  operationId: listTranslations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/translations\n  method: post\n  operationId: updateTranslations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/translations/{translationKey}\n  method: post\n  operationId: updateTranslation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - webhooks.manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhookId}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analytics/content\n  method: get\n  operationId: getAnalyticsContent\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/searches\n  method: get\n  operationId: getAnalyticsSearches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feedback\n  method: get\n  operationId: listFeedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/summary\n  method: get\n  operationId: getAnalyticsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ai/status\n  method: get\n  operationId: getAiStatus\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ai.answer\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ai/answers\n  method: post\n  operationId: askAi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ai.answer\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/widget\n  method: get\n  operationId: getWidgetInstall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/widget/embedding-origins\n  method: patch\n  operationId: updateEmbeddingOrigins\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  scope:\n    - embed.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subfolder-hosting\n  method: get\n  operationId: getSubfolderHosting\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - subfolder.manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subfolder-hosting\n  method: put\n  operationId: setSubfolderHosting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - subfolder.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subfolder-hosting\n  method: delete\n  operationId: removeSubfolderHosting\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - subfolder.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subfolder-hosting/check\n  method: post\n  operationId: checkSubfolderHosting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - subfolder.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/faq-sections\n  method: get\n  operationId: listFaqSections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/faq-sections\n  method: post\n  operationId: createFaqSection\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/faq-sections/{sectionId}\n  method: get\n  operationId: getFaqSection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/faq-sections/{sectionId}\n  method: patch\n  operationId: updateFaqSection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/faq-sections/{sectionId}\n\
  \  method: delete\n  operationId: deleteFaqSection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/faq-sections/{sectionId}/articles\n  method: post\n  operationId: addFaqSectionArticles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/faq-sections/{sectionId}/articles/order\n  method: put\n  operationId: reorderFaqSectionArticles\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - content.write\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/faq-sections/{sectionId}/articles/{articleId}\n  method: delete\n  operationId: removeFaqSectionArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/template\n  method: get\n  operationId: getTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - design.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/template/draft\n  method: get\n  operationId: getTemplateDraft\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - design.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/template/draft\n  method: patch\n  operationId: updateTemplateDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - design.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/template/draft/discard\n  method: post\n  operationId: discardTemplateDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - design.write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/template/publish\n\
  \  method: post\n  operationId: publishTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - design.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/template/schema\n  method: get\n  operationId: getTemplateSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - design.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/template/themes\n  method: get\n  operationId: listTemplateThemes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - design.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/template/themes/{theme}\n  method: get\n  operationId: getTemplateTheme\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - design.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/template/themes/{theme}/apply\n  method: post\n  operationId: applyTemplateTheme\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - design.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/template/versions\n  method: get\n  operationId: listTemplateVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - design.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/template/versions/{versionId}/restore\n  method: post\n  operationId: restoreTemplateVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - design.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/help-centers\n  method: post\n  operationId: createAgentHelpCenter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/help-centers/{id}\n  method: get\n  operationId: getAgentHelpCenter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/help-centers/{id}\n  method: delete\n  operationId: discardAgentHelpCenter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/help-centers/{id}/migration-request\n  method: post\n  operationId: createAgentHelpCenterMigrationRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/migration-requests\n  method: post\n  operationId: createAgentMigrationRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/agent/migration-requests/{id}\n  method: get\n  operationId: getAgentMigrationRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/custom-domain\n  method: get\n  operationId: getCustomDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - domain.manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/custom-domain\n  method: put\n  operationId: setCustomDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - domain.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/custom-domain\n  method: delete\n  operationId: removeCustomDomain\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - domain.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/imports\n  method: get\n  operationId: listContentImports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/imports\n  method: post\n  operationId: scanContentImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (34 KB total) ---\n# Full source:\
  \ https://artifacts.apis.io/helpcenter-io/agentic-access/helpcenter-io-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/helpcenter-io/agentic-access/helpcenter-io-agentic-access.yml
summary_line: 107 operations · 65 acting · 1 human-in-the-loop
tags:
- Company
- Knowledge Base
- Help Center
- Customer Service
- Documentation
- Self-Service
- AI Agents
- MCP
- REST API
- Webhook
---
