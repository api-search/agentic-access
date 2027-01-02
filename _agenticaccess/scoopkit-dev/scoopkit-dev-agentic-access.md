---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 20
api_specs:
- filename: scoopkit-dev-auth-api-openapi.yml
  format: yaml
  label: Scoopkit Auth API
  slug: scoopkit-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-auth-api-openapi.yml
- filename: scoopkit-dev-demo-api-openapi.yml
  format: yaml
  label: Scoopkit Demo API
  slug: scoopkit-dev-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-demo-api-openapi.yml
- filename: scoopkit-dev-events-api-openapi.yml
  format: yaml
  label: Scoopkit Events API
  slug: scoopkit-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-events-api-openapi.yml
- filename: scoopkit-dev-health-api-openapi.yml
  format: yaml
  label: Scoopkit Health API
  slug: scoopkit-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-health-api-openapi.yml
- filename: scoopkit-dev-search-api-openapi.yml
  format: yaml
  label: Scoopkit Search API
  slug: scoopkit-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-search-api-openapi.yml
- filename: scoopkit-dev-taxonomy-api-openapi.yml
  format: yaml
  label: Scoopkit Taxonomy API
  slug: scoopkit-dev-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-taxonomy-api-openapi.yml
- filename: scoopkit-dev-webhooks-api-openapi.yml
  format: yaml
  label: Scoopkit Webhooks API
  slug: scoopkit-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-webhooks-api-openapi.yml
consequence_counts:
  read: 20
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Scoopkit Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 28
overview: 'Scoopkit exposes 28 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Scoopkit
provider_slug: scoopkit-dev
slug: scoopkit-dev-agentic-access
source_filename: scoopkit-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/openapi.json, openapi/scoopkit-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    acting: 8\n    connected: 20\n  by_consequence:\n    write: 8\n    read: 20\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/auth/magic-link\n  method: post\n  operationId: request_magic_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/verify\n  method: get\n  operationId: get_verify_v1_auth_verify_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/verify/confirm\n  method: post\n  operationId: post_verify_confirm_v1_auth_verify_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/me\n  method: get\n  operationId: get_me_v1_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/demo/events\n  method: get\n  operationId: demo_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method:\
  \ get\n  operationId: list_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}\n  method: get\n  operationId: get_event\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/taxonomy\n  method: get\n  operationId: taxonomy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: get\n  operationId: list_webhooks_v1_webhooks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: create_webhook_v1_webhooks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}\n  method: delete\n  operationId: delete_webhook_v1_webhooks__webhook_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health/live\n  method: get\n  operationId: health_live_health_live_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/magic-link\n  method: post\n  operationId: request_magic_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/verify\n  method: get\n  operationId: get_verify_v1_auth_verify_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/verify/confirm\n  method: post\n  operationId: post_verify_confirm_v1_auth_verify_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/me\n  method: get\n  operationId: get_me_v1_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/demo/events\n  method: get\n  operationId: demo_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: list_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}\n  method: get\n  operationId: get_event\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/taxonomy\n  method: get\n  operationId: taxonomy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: get\n  operationId: list_webhooks_v1_webhooks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: create_webhook_v1_webhooks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}\n  method: delete\n  operationId: delete_webhook_v1_webhooks__webhook_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health/live\n  method: get\n  operationId: health_live_health_live_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/scoopkit-dev/agentic-access/scoopkit-dev-agentic-access.yml
summary_line: 28 operations · 8 acting
tags:
- Artificial Intelligence
- News
- Event
- Open Source
---
