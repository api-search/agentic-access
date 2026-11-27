---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 19
api_specs:
- filename: feednest-com-ai-api-openapi.yml
  format: yaml
  label: FeedNest AI API
  slug: feednest-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-ai-api-openapi.yml
- filename: feednest-com-articles-api-openapi.yml
  format: yaml
  label: FeedNest Articles API
  slug: feednest-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-articles-api-openapi.yml
- filename: feednest-com-feeds-api-openapi.yml
  format: yaml
  label: FeedNest Feeds API
  slug: feednest-com-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-feeds-api-openapi.yml
- filename: feednest-com-folders-api-openapi.yml
  format: yaml
  label: FeedNest Folders API
  slug: feednest-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-folders-api-openapi.yml
- filename: feednest-com-health-api-openapi.yml
  format: yaml
  label: FeedNest Health API
  slug: feednest-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-health-api-openapi.yml
- filename: feednest-com-highlights-api-openapi.yml
  format: yaml
  label: FeedNest Highlights API
  slug: feednest-com-highlights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-highlights-api-openapi.yml
- filename: feednest-com-notes-api-openapi.yml
  format: yaml
  label: FeedNest Notes API
  slug: feednest-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-notes-api-openapi.yml
- filename: feednest-com-output-feeds-api-openapi.yml
  format: yaml
  label: FeedNest Output Feeds API
  slug: feednest-com-output-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-output-feeds-api-openapi.yml
- filename: feednest-com-saved-api-openapi.yml
  format: yaml
  label: FeedNest Saved API
  slug: feednest-com-saved-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-saved-api-openapi.yml
- filename: feednest-com-stats-api-openapi.yml
  format: yaml
  label: FeedNest Stats API
  slug: feednest-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-stats-api-openapi.yml
- filename: feednest-com-tags-api-openapi.yml
  format: yaml
  label: FeedNest Tags API
  slug: feednest-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-tags-api-openapi.yml
consequence_counts:
  read: 19
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FeedNest Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 35
overview: 'FeedNest exposes 35 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 16 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FeedNest
provider_slug: feednest-com
slug: feednest-com-agentic-access
source_filename: feednest-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/feednest-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 19\n    acting: 16\n  by_consequence:\n    read: 19\n    write: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles\n  method: get\n  operationId: listArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/by-feed/{feedId}\n\
  \  method: get\n  operationId: listArticlesByFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/by-folder/{folderId}\n  method: get\n  operationId: listArticlesByFolder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/by-tag/{tagId}\n  method: get\n  operationId: listArticlesByTag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/tagged\n  method: get\n  operationId: listTaggedArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/highlighted\n  method: get\n  operationId: listHighlightedArticles\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/noted\n  method: get\n  operationId: listNotedArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/recently-read\n  method: get\n  operationId: listRecentlyRead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/mark-all-read\n  method: post\n  operationId: markAllRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/{id}\n\
  \  method: get\n  operationId: getArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/{id}/extract\n  method: post\n  operationId: extractArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/{id}/read\n  method: post\n  operationId: markArticleRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/{id}/unread\n  method: post\n  operationId: markArticleUnread\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/{id}/save\n  method: post\n  operationId: saveArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/{id}/save\n  method: delete\n  operationId: unsaveArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/articles/{id}/highlights\n  method: get\n  operationId: listHighlights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/{id}/highlights\n  method: post\n  operationId: createHighlight\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/{id}/highlights/{highlightId}\n  method: delete\n  operationId: deleteHighlight\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/{id}/tags\n\
  \  method: post\n  operationId: addTagToArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/{id}/tags/{tagId}\n  method: delete\n  operationId: removeTagFromArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/{id}/notes\n  method: get\n  operationId: getArticleNote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/{id}/notes\n  method: post\n  operationId: createArticleNote\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/{id}/notes\n  method: delete\n  operationId: deleteArticleNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/feeds\n  method: get\n  operationId: listFeeds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/export-opml\n  method: get\n  operationId: exportOpml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/folders\n  method: get\n  operationId: listFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tags\n  method: get\n  operationId: listTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tags\n  method: post\n  operationId: createTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tags/{id}\n  method: delete\n  operationId: deleteTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/saved\n  method: get\n  operationId: listSaved\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/saved/url\n  method: post\n  operationId: saveUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/output-feeds\n  method: get\n  operationId:\
  \ listOutputFeeds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai/text-to-speech\n  method: post\n  operationId: textToSpeech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/feednest-com/agentic-access/feednest-com-agentic-access.yml
summary_line: 35 operations · 16 acting
tags:
- Artificial Intelligence
- News
- Aggregation
- Privacy
- Productivity
- Company
---
