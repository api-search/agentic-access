---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 20
api_specs:
- filename: xometry-jobs-api-openapi.yml
  format: yaml
  label: Xometry API
  slug: xometry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-jobs-api-openapi.yml
- filename: xometry-job-media-api-openapi.yml
  format: yaml
  label: Xometry Job Media API
  slug: xometry-job-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-job-media-api-openapi.yml
- filename: xometry-line-items-api-openapi.yml
  format: yaml
  label: Xometry Line Items API
  slug: xometry-line-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-line-items-api-openapi.yml
- filename: xometry-offer-media-api-openapi.yml
  format: yaml
  label: Xometry Offer Media API
  slug: xometry-offer-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-offer-media-api-openapi.yml
- filename: xometry-offers-api-openapi.yml
  format: yaml
  label: Xometry Offers API
  slug: xometry-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-offers-api-openapi.yml
- filename: xometry-webhook-events-api-openapi.yml
  format: yaml
  label: Xometry Webhook Events API
  slug: xometry-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-webhook-events-api-openapi.yml
- filename: xometry-webhooks-api-openapi.yml
  format: yaml
  label: Xometry Webhooks API
  slug: xometry-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-webhooks-api-openapi.yml
consequence_counts:
  read: 20
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Xometry Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'Xometry exposes 29 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Xometry
provider_slug: xometry
slug: xometry-agentic-access
source_filename: xometry-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: generated\nsource: openapi/xometry-jobs-api-openapi.yml, openapi/xometry-offers-api-openapi.yml, openapi/xometry-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 20\n    acting: 9\n  by_consequence:\n    read: 20\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v0/jobs/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/jobs/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/jobs/{id}\n\
  \  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/jobs/{id}/advance-milestone\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/jobs/{id}/line-items/{lineItemId}/advance-status\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/jobs/{id}/line-items/{lineItemId}/{fileType}\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/jobs/{id}/line-items/{lineItemId}/{fileType}/stream\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/jobs/{id}/line-items/{lineItemId}/{fileType}/{fileId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/jobs/{id}/line-items/{lineItemId}/{fileType}/{fileId}/stream\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/jobs/{id}/line-items/{lineItemId}/{fileType}/{subFileType}/{fileId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/jobs/{id}/line-items/{lineItemId}/{fileType}/{subFileType}/{fileId}/stream\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/jobs/{id}/{fileType}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/jobs/{id}/{fileType}/stream\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/offers/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/offers/{offerId}/accept\n  method: post\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/offers/{offerId}/line-items/{lineItemId}/{fileType}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/offers/{offerId}/line-items/{lineItemId}/{fileType}/stream\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/offers/{offerId}/line-items/{lineItemId}/{fileType}/{fileId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/offers/{offerId}/line-items/{lineItemId}/{fileType}/{fileId}/stream\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/offers/{offerId}/reject\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/webhooks/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/webhooks/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v0/webhooks/:id/unarchive\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/webhooks/events/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/webhooks/events/{webhookEventId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/webhooks/events/{webhookEventId}/retry\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/webhooks/{webhookId}\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/webhooks/{webhookId}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/webhooks/{webhookId}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/xometry/agentic-access/xometry-agentic-access.yml
summary_line: 29 operations · 9 acting
tags:
- Manufacturing
- CNC Machining
- 3D Printing
- Injection Molding
- Supply Chain
- Digital Marketplace
- Prototyping
- Production Parts
---
