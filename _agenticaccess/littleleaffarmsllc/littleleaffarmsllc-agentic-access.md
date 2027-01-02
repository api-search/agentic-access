---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 9
api_specs:
- filename: littleleaffarmsllc-health-api-openapi.yml
  format: yaml
  label: Little Leaf Farms Health API
  slug: littleleaffarmsllc-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/littleleaffarmsllc/openapi/littleleaffarmsllc-health-api-openapi.yml
- filename: littleleaffarmsllc-log-api-openapi.yml
  format: yaml
  label: Little Leaf Farms Log API
  slug: littleleaffarmsllc-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/littleleaffarmsllc/openapi/littleleaffarmsllc-log-api-openapi.yml
- filename: littleleaffarmsllc-lu-api-openapi.yml
  format: yaml
  label: Little Leaf Farms Lu API
  slug: littleleaffarmsllc-lu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/littleleaffarmsllc/openapi/littleleaffarmsllc-lu-api-openapi.yml
- filename: littleleaffarmsllc-notification-api-openapi.yml
  format: yaml
  label: Little Leaf Farms Notification API
  slug: littleleaffarmsllc-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/littleleaffarmsllc/openapi/littleleaffarmsllc-notification-api-openapi.yml
- filename: littleleaffarmsllc-review-api-openapi.yml
  format: yaml
  label: Little Leaf Farms Review API
  slug: littleleaffarmsllc-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/littleleaffarmsllc/openapi/littleleaffarmsllc-review-api-openapi.yml
- filename: littleleaffarmsllc-version-api-openapi.yml
  format: yaml
  label: Little Leaf Farms Version API
  slug: littleleaffarmsllc-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/littleleaffarmsllc/openapi/littleleaffarmsllc-version-api-openapi.yml
- filename: littleleaffarmsllc-view-api-openapi.yml
  format: yaml
  label: Little Leaf Farms View API
  slug: littleleaffarmsllc-view-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/littleleaffarmsllc/openapi/littleleaffarmsllc-view-api-openapi.yml
consequence_counts:
  physical: 1
  read: 9
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Little Leaf Farms Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/notification
operation_count: 13
overview: 'Little Leaf Farms exposes 13 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Little Leaf Farms
provider_slug: littleleaffarmsllc
slug: littleleaffarmsllc-agentic-access
source_filename: littleleaffarmsllc-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/littleleaffarmsllc-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 4\n    connected: 9\n  by_consequence:\n    write: 3\n    read: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/log\n  method: post\n  operationId: log_api_log_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/view/{name}\n  method: get\n  operationId: view_api_view__name__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/view_internal/{name}\n  method: get\n  operationId: view_internal_api_view_internal__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lu/alias\n  method: get\n  operationId: lu_alias_api_lu_alias_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lu/alias_internal\n  method: get\n  operationId: lu_alias_internal_api_lu_alias_internal_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/review/{name}\n  method: get\n  operationId: review_api_review__name__get\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/notification\n  method: post\n  operationId: send_notification_api_notification_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/notification/unread\n  method: get\n  operationId: unread_notifications_api_notification_unread_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/notification/read\n  method: post\n  operationId: mark_notifications_read_api_notification_read_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/notification/device\n  method: post\n  operationId: register_device_api_notification_device_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/notification/stream\n  method: get\n  operationId: stream_notifications_api_notification_stream_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: health_api_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/version\n  method: get\n  operationId: version_api_version_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/littleleaffarmsllc/agentic-access/littleleaffarmsllc-agentic-access.yml
summary_line: 13 operations · 4 acting
tags:
- Lettuce
- Baby Greens
- Salad Kits
- Greenhouse
- Grocery
- Food Service
---
