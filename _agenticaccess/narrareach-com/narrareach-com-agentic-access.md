---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 26
api_specs:
- filename: narrareach-com-article-briefs-api-openapi.yml
  format: yaml
  label: Narrareach Article briefs API
  slug: narrareach-com-article-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrareach-com/openapi/narrareach-com-article-briefs-api-openapi.yml
- filename: narrareach-com-articles-api-openapi.yml
  format: yaml
  label: Narrareach Articles API
  slug: narrareach-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrareach-com/openapi/narrareach-com-articles-api-openapi.yml
- filename: narrareach-com-authentication-api-openapi.yml
  format: yaml
  label: Narrareach Authentication API
  slug: narrareach-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrareach-com/openapi/narrareach-com-authentication-api-openapi.yml
- filename: narrareach-com-direct-messages-api-openapi.yml
  format: yaml
  label: Narrareach Direct Messages API
  slug: narrareach-com-direct-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrareach-com/openapi/narrareach-com-direct-messages-api-openapi.yml
- filename: narrareach-com-notes-api-openapi.yml
  format: yaml
  label: Narrareach Notes API
  slug: narrareach-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrareach-com/openapi/narrareach-com-notes-api-openapi.yml
- filename: narrareach-com-operations-api-openapi.yml
  format: yaml
  label: Narrareach Operations API
  slug: narrareach-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrareach-com/openapi/narrareach-com-operations-api-openapi.yml
- filename: narrareach-com-reader-activity-api-openapi.yml
  format: yaml
  label: Narrareach Reader Activity API
  slug: narrareach-com-reader-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrareach-com/openapi/narrareach-com-reader-activity-api-openapi.yml
- filename: narrareach-com-stats-api-openapi.yml
  format: yaml
  label: Narrareach Stats API
  slug: narrareach-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrareach-com/openapi/narrareach-com-stats-api-openapi.yml
- filename: narrareach-com-saved-posts-api-openapi.yml
  format: yaml
  label: Narrareach Saved Posts API
  slug: narrareach-com-saved-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrareach-com/openapi/narrareach-com-saved-posts-api-openapi.yml
- filename: narrareach-com-topics-api-openapi.yml
  format: yaml
  label: Narrareach Topics API
  slug: narrareach-com-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrareach-com/openapi/narrareach-com-topics-api-openapi.yml
- filename: narrareach-com-transcripts-api-openapi.yml
  format: yaml
  label: Narrareach Transcripts API
  slug: narrareach-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrareach-com/openapi/narrareach-com-transcripts-api-openapi.yml
- filename: narrareach-com-webhooks-api-openapi.yml
  format: yaml
  label: Narrareach Webhooks API
  slug: narrareach-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrareach-com/openapi/narrareach-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 26
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Narrareach Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/conversation-reply-drafts/{id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/reader-reply-drafts/{id}/send
operation_count: 49
overview: 'Narrareach exposes 49 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read, 21 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Narrareach
provider_slug: narrareach-com
slug: narrareach-com-agentic-access
source_filename: narrareach-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/narrareach-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 49\n  by_action_class:\n    connected: 26\n    acting: 23\n  by_consequence:\n    read: 26\n    write: 21\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/reader-reply-drafts\n  method: get\n  operationId: listReaderReplyDrafts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - activity:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reader-reply-drafts\n  method: post\n  operationId: createReaderReplyDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - activity:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reader-reply-drafts/{id}\n  method: get\n  operationId: getReaderReplyDraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - activity:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reader-reply-drafts/{id}\n  method: patch\n  operationId: updateReaderReplyDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - activity:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reader-reply-drafts/{id}\n  method: delete\n  operationId: dismissReaderReplyDraft\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - activity:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reader-reply-drafts/{id}/send\n  method: post\n  operationId: sendReaderReplyDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - activity:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/notes/quote-preview\n  method: post\n  operationId: previewNoteQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - notes:read\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/check\n  method: get\n  operationId: checkAutomationToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/notes\n  method: post\n  operationId: createNotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - notes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/notes/{id}\n  method: get\n  operationId: getNote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - notes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/notes/{id}\n  method: patch\n  operationId: updateNote\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - notes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/notes/{id}\n  method: delete\n  operationId: deleteNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - notes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/notes/{id}/versions\n  method: get\n  operationId: listNoteVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - notes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/notes/{id}/versions\n  method: post\n  operationId: createNoteArticleVersion\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - articles:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/notes/hashtag-sets\n  method: get\n  operationId: listHashtagSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - notes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/notes/hashtag-sets\n  method: put\n  operationId: saveHashtagSets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - notes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles\n  method: post\n\
  \  operationId: scheduleArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - articles:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/substack/verification\n  method: post\n  operationId: verifySubstack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - articles:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/linkedin/destinations\n  method: get\n  operationId: listLinkedInNoteDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - notes:write\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/notes/{id}/social-account\n  method: post\n  operationId: changeScheduledNoteAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - notes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/social-accounts\n  method: get\n  operationId: listSocialAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - notes:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/instagram/destinations\n  method: get\n  operationId: listInstagramNoteDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - notes:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/linkedin/article-destinations\n\
  \  method: get\n  operationId: listLinkedInArticleDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - articles:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/medium/publications\n  method: get\n  operationId: listMediumPublications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - articles:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/article-schedules/{id}\n  method: get\n  operationId: getArticleSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - articles:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/article-schedules/{id}\n  method: patch\n  operationId: rescheduleArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - articles:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/article-schedules/{id}\n  method: delete\n  operationId: cancelArticleSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - articles:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/operations/{id}\n  method: get\n  operationId: getNoteOperation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - notes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations\n  method: get\n  operationId: listConversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - activity:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{id}\n  method: get\n  operationId: getConversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - activity:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{id}/reply-drafts\n  method: get\n  operationId: getConversationReplyDraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - activity:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{id}/reply-drafts\n  method: post\n  operationId: createConversationReplyDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - activity:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversation-reply-drafts/{id}\n  method: get\n  operationId: getConversationReplyDraftById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - activity:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversation-reply-drafts/{id}\n  method: patch\n  operationId: updateConversationReplyDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - activity:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversation-reply-drafts/{id}/send\n  method: post\n  operationId: sendConversationReplyDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n\
  \    - activity:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversation-reply-drafts/{id}/dismiss\n  method: post\n  operationId: dismissConversationReplyDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - activity:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversation-reply-drafts/{id}/release\n  method: post\n  operationId: releaseConversationReplyDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - activity:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reader-activities\n  method: get\n  operationId: listReaderActivities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - activity:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reader-activities/{id}\n  method: patch\n  operationId: updateReaderActivity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - activity:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reader-activities/{id}/replies\n  method: post\n  operationId: replyToReaderActivity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    -\
  \ activity:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transcripts\n  method: post\n  operationId: createTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/topics\n  method: get\n  operationId: listTopicSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    - research:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/article-briefs\n  method: get\n  operationId: listArticleBriefs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    - research:write\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/article-briefs\n  method: post\n  operationId: generateArticleBriefs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/article-briefs/{id}\n  method: get\n  operationId: getArticleBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    - research:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/article-briefs/{id}/draft\n  method: post\n  operationId: queueArticleDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transcripts/{id}\n  method: get\n  operationId: getTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    - research:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/stats\n  method: get\n  operationId: listArticleStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - notes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats/outcomes\n  method: get\n  operationId: getStatsOutcomes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - notes:read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/narrareach-com/agentic-access/narrareach-com-agentic-access.yml
summary_line: 49 operations · 23 acting
tags:
- Artificial Intelligence
- Publishing
- Content Automation
- Multi-Channel
- Software-as-a-Service
---
