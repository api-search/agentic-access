---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 2
api_specs:
- filename: lifebyspot-enrollments-api-openapi.yml
  format: yaml
  label: Enrollments
  slug: enrollments
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifebyspot/openapi/lifebyspot-enrollments-api-openapi.yml
- filename: lifebyspot-events-api-openapi.yml
  format: yaml
  label: Events
  slug: events
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifebyspot/openapi/lifebyspot-events-api-openapi.yml
- filename: lifebyspot-bearer-token-api-openapi.yml
  format: yaml
  label: Spot Insurance Bearer Token API
  slug: lifebyspot-bearer-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifebyspot/openapi/lifebyspot-bearer-token-api-openapi.yml
- filename: lifebyspot-quote-v1-api-openapi.yml
  format: yaml
  label: Spot Insurance Quote v1 API
  slug: lifebyspot-quote-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifebyspot/openapi/lifebyspot-quote-v1-api-openapi.yml
consequence_counts:
  read: 2
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Spot Insurance Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Spot Insurance exposes 11 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Spot Insurance
provider_slug: lifebyspot
slug: lifebyspot-agentic-access
source_filename: lifebyspot-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: generated\nsource: openapi/lifebyspot-authentication-api-openapi.yml, openapi/lifebyspot-enrollments-api-openapi.yml,\n  openapi/lifebyspot-events-api-openapi.yml, openapi/lifebyspot-quoting-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 9\n    connected: 2\n  by_consequence:\n    write: 9\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/oauth/token\n  method: post\n  operationId: fetchPartnerToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /api/v2/enrollments/{id}\n  method: get\n  operationId: getEnrollment v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/enrollments/{id}\n  method: put\n  operationId: updateEnrollment v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/enrollments/{id}/cancel\n  method: put\n  operationId: cancelEnrollmentOmni v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v2/enrollments/events/{eventId}\n  method: put\n  operationId: updateEvent v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/enrollments/events/{eventId}/cancel\n  method: post\n  operationId: cancelEvent v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quote/batch\n  method: post\n  operationId: getBatchQuotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quote/batch/accept\n\
  \  method: post\n  operationId: acceptBatchQuotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quote/batch/decline\n  method: post\n  operationId: declineBatchQuotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quote/batch/requote\n  method: post\n  operationId: requoteBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quote/batch/requote/accept\n  method: post\n  operationId: acceptRequoteBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/lifebyspot/agentic-access/lifebyspot-agentic-access.yml
summary_line: 11 operations · 9 acting
tags:
- Company
- Insurance
- Embedded
- Finance
---
