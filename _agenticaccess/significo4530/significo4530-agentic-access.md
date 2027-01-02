---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 15
api_specs:
- filename: significo4530-app-user-api-openapi.yml
  format: yaml
  label: Significo App user API
  slug: significo4530-app-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-app-user-api-openapi.yml
- filename: significo4530-authentication-api-openapi.yml
  format: yaml
  label: Significo Authentication API
  slug: significo4530-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-authentication-api-openapi.yml
- filename: significo4530-feed-api-openapi.yml
  format: yaml
  label: Significo Feed API
  slug: significo4530-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-feed-api-openapi.yml
- filename: significo4530-metric-api-openapi.yml
  format: yaml
  label: Significo Metric API
  slug: significo4530-metric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-metric-api-openapi.yml
- filename: significo4530-questionnaire-api-openapi.yml
  format: yaml
  label: Significo Questionnaire API
  slug: significo4530-questionnaire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-questionnaire-api-openapi.yml
- filename: significo4530-recommendation-api-openapi.yml
  format: yaml
  label: Significo Recommendation API
  slug: significo4530-recommendation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-recommendation-api-openapi.yml
consequence_counts:
  read: 15
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Significo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'Significo exposes 24 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Significo
provider_slug: significo4530
slug: significo4530-agentic-access
source_filename: significo4530-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/significo4530-recco-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    acting: 9\n    connected: 15\n  by_consequence:\n    write: 9\n    read: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/me/recommendations/rating\n  method: put\n  operationId: setRating\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/recommendations/bookmark\n  method: put\n  operationId: setBookmark\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/questionnaire/onboarding_answers\n  method: post\n  operationId: onboardingAnswers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/questionnaire/answers\n  method: post\n  operationId: answers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/me/metric\n  method: post\n  operationId: logEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/app_users/transient_tokens\n  method: post\n  operationId: transientTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/app_users/tokens\n  method: post\n  operationId: tokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/app_users/logout\n  method: post\n  operationId: logout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/app_users/login\n  method: post\n  operationId: login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me\n  method: get\n  operationId: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/recommendations/videos\n\
  \  method: get\n  operationId: getVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/recommendations/tailored/topics/{topic}\n  method: get\n  operationId: getTailoredRecommendationsByTopic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/recommendations/starting\n  method: get\n  operationId: getStartingRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/recommendations/preferred\n  method: get\n  operationId: getUserPreferredRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/recommendations/newest\n\
  \  method: get\n  operationId: getNewestContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/recommendations/most_popular\n  method: get\n  operationId: getMostPopularContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/recommendations/explore/topics/{topic}\n  method: get\n  operationId: exploreContentByTopic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/recommendations/bookmarked\n  method: get\n  operationId: getBookmarkedRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/recommendations/audios\n  method:\
  \ get\n  operationId: getAudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/recommendations/articles\n  method: get\n  operationId: getArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/questionnaire\n  method: get\n  operationId: getQuestionnaire\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/questionnaire/topics/{topic}\n  method: get\n  operationId: getQuestionnaireByTopic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/questionnaire/onboarding_questionnaires\n  method: get\n  operationId: onboarding\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/feed\n  method: get\n  operationId: getFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/significo4530/agentic-access/significo4530-agentic-access.yml
summary_line: 24 operations · 9 acting
tags:
- Company
- Healthcare
- Digital Health
- Health Insurance
- Employee Wellbeing
- HR Technology
- Software Development
---
