---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 27
api_specs:
- filename: imgur-account-api-openapi.yml
  format: yaml
  label: Imgur Account API
  slug: imgur-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-account-api-openapi.yml
- filename: imgur-album-api-openapi.yml
  format: yaml
  label: Imgur Album API
  slug: imgur-album-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-album-api-openapi.yml
- filename: imgur-auth-api-openapi.yml
  format: yaml
  label: Imgur Auth API
  slug: imgur-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-auth-api-openapi.yml
- filename: imgur-comment-api-openapi.yml
  format: yaml
  label: Imgur Comment API
  slug: imgur-comment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-comment-api-openapi.yml
- filename: imgur-gallery-api-openapi.yml
  format: yaml
  label: Imgur Gallery API
  slug: imgur-gallery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-gallery-api-openapi.yml
- filename: imgur-image-api-openapi.yml
  format: yaml
  label: Imgur Image API
  slug: imgur-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-image-api-openapi.yml
- filename: imgur-memegen-api-openapi.yml
  format: yaml
  label: Imgur Memegen API
  slug: imgur-memegen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-memegen-api-openapi.yml
- filename: imgur-notification-api-openapi.yml
  format: yaml
  label: Imgur Notification API
  slug: imgur-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-notification-api-openapi.yml
- filename: imgur-tags-api-openapi.yml
  format: yaml
  label: Imgur Tags API
  slug: imgur-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-tags-api-openapi.yml
- filename: imgur-topic-api-openapi.yml
  format: yaml
  label: Imgur Topic API
  slug: imgur-topic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-topic-api-openapi.yml
consequence_counts:
  read: 27
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Imgur Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 45
overview: 'Imgur exposes 45 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read and 18 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Imgur
provider_slug: imgur
slug: imgur-agentic-access
source_filename: imgur-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/imgur-account-api-openapi.yml, openapi/imgur-album-api-openapi.yml, openapi/imgur-auth-api-openapi.yml,\n  openapi/imgur-comment-api-openapi.yml, openapi/imgur-gallery-api-openapi.yml, openapi/imgur-image-api-openapi.yml,\n  openapi/imgur-memegen-api-openapi.yml, openapi/imgur-notification-api-openapi.yml, openapi/imgur-tags-api-openapi.yml,\n  openapi/imgur-topic-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 27\n    acting: 18\n  by_consequence:\n    read: 27\n    write: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /3/account/{username}\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/account/{username}/images\n  method: get\n  operationId: getAccountImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/account/{username}/albums\n  method: get\n  operationId: getAccountAlbums\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/account/{username}/comments\n  method: get\n  operationId: getAccountComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/account/{username}/favorites\n  method: get\n  operationId: getAccountFavorites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /3/account/{username}/gallery_favorites\n  method: get\n  operationId: getAccountGalleryFavorites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/account/{username}/submissions\n  method: get\n  operationId: getAccountSubmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/account/{username}/settings\n  method: get\n  operationId: getAccountSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/account/{username}/settings\n  method: put\n  operationId: updateAccountSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/account/me/notifications\n  method: get\n  operationId: getAccountNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/credits\n  method: get\n  operationId: getRateLimitCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/album/{albumHash}\n  method: get\n  operationId: getAlbum\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/album/{albumHash}\n  method: delete\n  operationId: deleteAlbum\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/album/{albumHash}\n  method: put\n  operationId: updateAlbum\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/album\n  method: post\n  operationId: createAlbum\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/album/{albumHash}/images\n  method: get\n  operationId: getAlbumImages\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/album/{albumHash}/favorite\n  method: post\n  operationId: favoriteAlbum\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth2/authorize\n  method: get\n  operationId: authorizeUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth2/token\n  method: post\n  operationId: issueAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /3/comment/{commentId}\n  method: get\n  operationId: getComment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/comment/{commentId}\n  method: delete\n  operationId: deleteComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/comment\n  method: post\n  operationId: createComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/comment/{commentId}/reply\n  method: post\n  operationId:\
  \ replyToComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/comment/{commentId}/vote/{vote}\n  method: post\n  operationId: voteOnComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/gallery/{section}/{sort}/{window}/{page}\n  method: get\n  operationId: getGallery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/gallery/search\n  method: get\n  operationId: searchGallery\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/gallery/image/{galleryHash}\n  method: get\n  operationId: getGalleryImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/gallery/album/{galleryHash}\n  method: get\n  operationId: getGalleryAlbum\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/gallery/{galleryHash}/vote/{vote}\n  method: post\n  operationId: voteGalleryItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/gallery/{galleryHash}/report\n\
  \  method: post\n  operationId: reportGalleryItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/gallery/image\n  method: post\n  operationId: submitImageToGallery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/image\n  method: post\n  operationId: uploadImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /3/image/{imageHash}\n  method: get\n  operationId: getImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/image/{imageHash}\n  method: delete\n  operationId: deleteImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/image/{imageHash}\n  method: post\n  operationId: updateImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/image/{imageHash}/favorite\n  method: post\n  operationId:\
  \ favoriteImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/memegen/defaults\n  method: get\n  operationId: getMemeDefaults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/account/me/notifications\n  method: get\n  operationId: getAccountNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/notification/{notificationId}\n  method: get\n  operationId: getNotification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/notification/{notificationId}\n\
  \  method: post\n  operationId: markNotificationViewed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/tags\n  method: get\n  operationId: getDefaultTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/gallery/t/{tagName}\n  method: get\n  operationId: getTagGallery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/gallery/t/{tagName}/{galleryHash}\n  method: get\n  operationId: getTagGalleryItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /3/topics/defaults\n  method: get\n  operationId: getDefaultTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/topics/{topicId}/{sort}/{window}/{page}\n  method: get\n  operationId: getTopicGallery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/imgur/agentic-access/imgur-agentic-access.yml
summary_line: 45 operations · 18 acting
tags:
- Photography
- Image
- Image Hosting
- Albums
- Gallery
- Social
- Memes
- Content Sharing
- Public APIs
---
