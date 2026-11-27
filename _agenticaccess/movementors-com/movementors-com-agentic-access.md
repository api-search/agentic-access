---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 20
api_specs:
- filename: movementors-com-auth-api-openapi.yml
  format: yaml
  label: MoveMentors Auth API
  slug: movementors-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-auth-api-openapi.yml
- filename: movementors-com-bookings-api-openapi.yml
  format: yaml
  label: MoveMentors Bookings API
  slug: movementors-com-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-bookings-api-openapi.yml
- filename: movementors-com-classes-api-openapi.yml
  format: yaml
  label: MoveMentors Classes API
  slug: movementors-com-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-classes-api-openapi.yml
- filename: movementors-com-notifications-api-openapi.yml
  format: yaml
  label: MoveMentors Notifications API
  slug: movementors-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-notifications-api-openapi.yml
- filename: movementors-com-public-api-openapi.yml
  format: yaml
  label: MoveMentors Public API
  slug: movementors-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-public-api-openapi.yml
- filename: movementors-com-public-api-v1-api-openapi.yml
  format: yaml
  label: MoveMentors Public API v1 API
  slug: movementors-com-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-public-api-v1-api-openapi.yml
- filename: movementors-com-push-api-openapi.yml
  format: yaml
  label: MoveMentors Push API
  slug: movementors-com-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-push-api-openapi.yml
- filename: movementors-com-reviews-api-openapi.yml
  format: yaml
  label: MoveMentors Reviews API
  slug: movementors-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-reviews-api-openapi.yml
- filename: movementors-com-search-api-openapi.yml
  format: yaml
  label: MoveMentors Search API
  slug: movementors-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-search-api-openapi.yml
- filename: movementors-com-settings-api-openapi.yml
  format: yaml
  label: MoveMentors Settings API
  slug: movementors-com-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-settings-api-openapi.yml
- filename: movementors-com-upload-api-openapi.yml
  format: yaml
  label: MoveMentors Upload API
  slug: movementors-com-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-upload-api-openapi.yml
consequence_counts:
  physical: 1
  read: 20
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MoveMentors Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/bookings/{id}/stripe-checkout
operation_count: 34
overview: 'MoveMentors exposes 34 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 13 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MoveMentors
provider_slug: movementors-com
slug: movementors-com-agentic-access
source_filename: movementors-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/movementors-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    acting: 14\n    connected: 20\n  by_consequence:\n    write: 13\n    read: 20\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/auth/token\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/token\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/token/refresh\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/notifications\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/notifications\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/push-subscription\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/push-subscription\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/teachers/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/studios/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/classes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/classes\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/bookings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bookings/{id}\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bookings/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/bookings/{id}/stripe-checkout\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reviews\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/reviews\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/teachers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/teachers/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/studios/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mentors\n  method: get\n  operationId: listMentors\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mentors/{slug}\n  method: get\n  operationId: getMentor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/studios\n  method: get\n  operationId: listStudios\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/studios/{slug}\n  method: get\n  operationId: getStudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/classes\n  method: get\n  operationId: listClasses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/classes/{id}\n  method:\
  \ get\n  operationId: getClass\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stripe/connect/authorize\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/stripe/connect/status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/notification-preferences\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/notification-preferences\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/upload/profile-image\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/upload/class-image\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/movementors-com/agentic-access/movementors-com-agentic-access.yml
summary_line: 34 operations · 14 acting
tags:
- Wellness
- Booking
- Yoga
- Pilates
- Independent
---
