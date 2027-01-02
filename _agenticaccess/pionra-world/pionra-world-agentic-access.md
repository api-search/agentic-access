---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 16
api_specs:
- filename: pionra-world-ai-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL AI API
  slug: pionra-world-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-ai-api-openapi.yml
- filename: pionra-world-auth-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Auth API
  slug: pionra-world-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-auth-api-openapi.yml
- filename: pionra-world-businesses-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Businesses API
  slug: pionra-world-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-businesses-api-openapi.yml
- filename: pionra-world-cities-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Cities API
  slug: pionra-world-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-cities-api-openapi.yml
- filename: pionra-world-comments-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Comments API
  slug: pionra-world-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-comments-api-openapi.yml
- filename: pionra-world-conversations-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Conversations API
  slug: pionra-world-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-conversations-api-openapi.yml
- filename: pionra-world-countries-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Countries API
  slug: pionra-world-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-countries-api-openapi.yml
- filename: pionra-world-events-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Events API
  slug: pionra-world-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-events-api-openapi.yml
- filename: pionra-world-housing-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Housing API
  slug: pionra-world-housing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-housing-api-openapi.yml
- filename: pionra-world-jobs-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Jobs API
  slug: pionra-world-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-jobs-api-openapi.yml
- filename: pionra-world-marketplace-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Marketplace API
  slug: pionra-world-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-marketplace-api-openapi.yml
- filename: pionra-world-me-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Me API
  slug: pionra-world-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-me-api-openapi.yml
- filename: pionra-world-notifications-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Notifications API
  slug: pionra-world-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-notifications-api-openapi.yml
- filename: pionra-world-posts-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Posts API
  slug: pionra-world-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-posts-api-openapi.yml
- filename: pionra-world-push-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Push API
  slug: pionra-world-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-push-api-openapi.yml
- filename: pionra-world-uploads-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Uploads API
  slug: pionra-world-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-uploads-api-openapi.yml
consequence_counts:
  physical: 1
  read: 16
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SMART GADGET HOME SARL Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/conversations/{id}/messages
operation_count: 36
overview: 'SMART GADGET HOME SARL exposes 36 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 19 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SMART GADGET HOME SARL
provider_slug: pionra-world
slug: pionra-world-agentic-access
source_filename: pionra-world-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pionra-world-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    acting: 20\n    connected: 16\n  by_consequence:\n    write: 19\n    read: 16\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/ai/publish\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/uploads/cover\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/uploads/gallery\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/posts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/posts\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/posts/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/posts/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/posts/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/posts/{id}/vote\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/posts/{id}/like\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/posts/{id}/bookmark\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/posts/{id}/comments\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/posts/{id}/comments\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/comments/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/countries\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/countries/{code}/posts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cities/{slug}/posts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/marketplace\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/housing\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/businesses\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/signup\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/login\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /api/v1/auth/logout\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/notifications\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/notifications/{id}/read\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/notifications/read-all\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{id}/messages\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{id}/messages\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/push/devices\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/push/devices/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pionra-world/agentic-access/pionra-world-agentic-access.yml
summary_line: 36 operations · 20 acting
tags:
- Company
- Community
- Guides
- France
- Multilingual
---
