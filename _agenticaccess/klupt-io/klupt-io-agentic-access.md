---
acting_count: 0
action_class_counts:
  connected: 44
api_specs:
- filename: klupt-io-account-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Account API
  slug: klupt-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-account-api-openapi.yml
- filename: klupt-io-audio-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Audio API
  slug: klupt-io-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-audio-api-openapi.yml
- filename: klupt-io-comments-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Comments API
  slug: klupt-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-comments-api-openapi.yml
- filename: klupt-io-hashtags-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Hashtags API
  slug: klupt-io-hashtags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-hashtags-api-openapi.yml
- filename: klupt-io-highlights-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Highlights API
  slug: klupt-io-highlights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-highlights-api-openapi.yml
- filename: klupt-io-places-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Places API
  slug: klupt-io-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-places-api-openapi.yml
- filename: klupt-io-posts-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Posts API
  slug: klupt-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-posts-api-openapi.yml
- filename: klupt-io-search-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Search API
  slug: klupt-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-search-api-openapi.yml
- filename: klupt-io-stories-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Stories API
  slug: klupt-io-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-stories-api-openapi.yml
- filename: klupt-io-users-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Users API
  slug: klupt-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-users-api-openapi.yml
- filename: klupt-io-utilities-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Utilities API
  slug: klupt-io-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-utilities-api-openapi.yml
consequence_counts:
  read: 44
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Klupt Instagram API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 44
overview: 'Klupt Instagram API exposes 44 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 44 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Klupt Instagram API
provider_slug: klupt-io
slug: klupt-io-agentic-access
source_filename: klupt-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/klupt-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    connected: 44\n  by_consequence:\n    read: 44\n  human_in_the_loop_required: 0\noperations:\n- path: /users/by-username/{username}\n  method: get\n  operationId: getProfileByUsername\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/by-id/{id}\n  method: get\n  operationId: getProfileById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{user}\n  method: get\n  operationId:\
  \ getProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{user}/followers\n  method: get\n  operationId: listFollowers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{user}/following\n  method: get\n  operationId: listFollowing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{user}/posts\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/users\n  method: get\n  operationId: searchUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /users/{user}/reels\n  method: get\n  operationId: userReels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{user}/tagged\n  method: get\n  operationId: userTagged\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{user}/reposts\n  method: get\n  operationId: userReposts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{user}/stories\n  method: get\n  operationId: userStories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{user}/highlights\n  method: get\n  operationId: userHighlights\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{user}/account-details\n  method: get\n  operationId: userDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{user}/related\n  method: get\n  operationId: userRelated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/stats\n  method: get\n  operationId: postStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{post}\n  method: get\n  operationId: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{post}/comments\n\
  \  method: get\n  operationId: postComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{post}/likers\n  method: get\n  operationId: postLikers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comments/{comment}/replies\n  method: get\n  operationId: commentReplies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comments/{comment}/likers\n  method: get\n  operationId: commentLikers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stories/{story}\n  method: get\n  operationId: story\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /highlights/{highlight}\n  method: get\n  operationId: highlight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/hashtags\n  method: get\n  operationId: searchHashtags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/places\n  method: get\n  operationId: searchPlaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/audio\n  method: get\n  operationId: searchAudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hashtags/{tag}\n  method: get\n  operationId: hashtag\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hashtags/{tag}/posts\n  method: get\n  operationId: hashtagPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /places/{place}\n  method: get\n  operationId: place\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /places/{place}/posts\n  method: get\n  operationId: placePosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audio/trending\n  method: get\n  operationId: audioTrending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /audio/{audio}\n  method: get\n  operationId: audio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audio/{audio}/reels\n  method: get\n  operationId: audioReels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{user}/following/search\n  method: get\n  operationId: userFollowingSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{post}/likers/all\n  method: get\n  operationId: postLikersAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/posts\n  method: get\n  operationId: searchPosts\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oembed\n  method: get\n  operationId: oembed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{user}/longform\n  method: get\n  operationId: userLongform\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{post}/insights\n  method: get\n  operationId: postInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /add-yours/{template}\n  method: get\n  operationId: addyoursTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /add-yours/{template}/participants\n\
  \  method: get\n  operationId: addyoursParticipants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /add-yours/{template}/stories\n  method: get\n  operationId: addyoursStories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resolve\n  method: get\n  operationId: resolveUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/klupt-io/agentic-access/klupt-io-agentic-access.yml
summary_line: 44 operations
tags:
- Instagram
- Follow Tracker
- Alerts
- No-Login
---
