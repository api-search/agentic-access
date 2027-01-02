---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 14
api_specs:
- filename: pitchghost-com-actions-api-openapi.yml
  format: yaml
  label: PitchGhost Actions API
  slug: pitchghost-com-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchghost-com/openapi/pitchghost-com-actions-api-openapi.yml
- filename: pitchghost-com-company-api-openapi.yml
  format: yaml
  label: PitchGhost Company API
  slug: pitchghost-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchghost-com/openapi/pitchghost-com-company-api-openapi.yml
- filename: pitchghost-com-contacts-api-openapi.yml
  format: yaml
  label: PitchGhost Contacts API
  slug: pitchghost-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchghost-com/openapi/pitchghost-com-contacts-api-openapi.yml
- filename: pitchghost-com-enrichment-api-openapi.yml
  format: yaml
  label: PitchGhost Enrichment API
  slug: pitchghost-com-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchghost-com/openapi/pitchghost-com-enrichment-api-openapi.yml
- filename: pitchghost-com-finds-api-openapi.yml
  format: yaml
  label: PitchGhost Finds API
  slug: pitchghost-com-finds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchghost-com/openapi/pitchghost-com-finds-api-openapi.yml
- filename: pitchghost-com-ghosts-api-openapi.yml
  format: yaml
  label: PitchGhost Ghosts API
  slug: pitchghost-com-ghosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchghost-com/openapi/pitchghost-com-ghosts-api-openapi.yml
- filename: pitchghost-com-scans-api-openapi.yml
  format: yaml
  label: PitchGhost Scans API
  slug: pitchghost-com-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchghost-com/openapi/pitchghost-com-scans-api-openapi.yml
- filename: pitchghost-com-system-api-openapi.yml
  format: yaml
  label: PitchGhost System API
  slug: pitchghost-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchghost-com/openapi/pitchghost-com-system-api-openapi.yml
consequence_counts:
  read: 14
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PitchGhost Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'PitchGhost exposes 26 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PitchGhost
provider_slug: pitchghost-com
slug: pitchghost-com-agentic-access
source_filename: pitchghost-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pitchghost-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 14\n    acting: 12\n  by_consequence:\n    read: 14\n    write: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pitchghost/ghosts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pitchghost/ghosts\n  method: post\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pitchghost/finds/search\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pitchghost/finds\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pitchghost/finds/update/:id\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pitchghost/contacts/search\n  method: post\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pitchghost/company/members\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pitchghost/ghosts/update/:id\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pitchghost/ghosts/search\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pitchghost/contacts/update/:id\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pitchghost/scan\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pitchghost/scan/:runId\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pitchghost/scan/:runId\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /pitchghost/ghosts/:id\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pitchghost/search/estimate\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pitchghost/action-accounts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pitchghost/actions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pitchghost/finds/:id/actions\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pitchghost/finds/:id/actions\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pitchghost/actions/:id\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pitchghost/finds/:id\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pitchghost/finds/:id/tags\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pitchghost/finds/tags\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enrichment/email/lookup\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enrichment/company/employees\n\
  \  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pitchghost-com/agentic-access/pitchghost-com-agentic-access.yml
summary_line: 26 operations · 12 acting
tags:
- Company
- Social Listening
- Marketing
- Sales
- Communications
- Software-as-a-Service
---
