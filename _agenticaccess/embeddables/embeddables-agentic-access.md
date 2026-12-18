---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 10
api_specs:
- filename: embeddables-embeddables-api-openapi.yml
  format: yaml
  label: Embeddables Embeddables API
  slug: embeddables-embeddables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embeddables/openapi/embeddables-embeddables-api-openapi.yml
- filename: embeddables-entries-api-openapi.yml
  format: yaml
  label: Embeddables Entries API
  slug: embeddables-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embeddables/openapi/embeddables-entries-api-openapi.yml
- filename: embeddables-entriespageviews-api-openapi.yml
  format: yaml
  label: Embeddables Entries Page Views API
  slug: embeddables-entriespageviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embeddables/openapi/embeddables-entriespageviews-api-openapi.yml
- filename: embeddables-events-api-openapi.yml
  format: yaml
  label: Embeddables Events API
  slug: embeddables-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embeddables/openapi/embeddables-events-api-openapi.yml
- filename: embeddables-experiments-api-openapi.yml
  format: yaml
  label: Embeddables Experiments API
  slug: embeddables-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embeddables/openapi/embeddables-experiments-api-openapi.yml
consequence_counts:
  read: 10
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Embeddables Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Embeddables exposes 11 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Embeddables
provider_slug: embeddables
slug: embeddables-agentic-access
source_filename: embeddables-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/embeddables-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 1\n    connected: 10\n  by_consequence:\n    write: 1\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /projects/{projectId}/events\n  method: post\n  operationId: events_createEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/embeddables/{embeddableId}/versions/{versionNumber}\n  method: get\n  operationId:\
  \ embeddables_getEmbeddableVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/embeddables/{embeddableId}/versions\n  method: get\n  operationId: embeddables_getEmbeddableVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/embeddables/{embeddableId}\n  method: get\n  operationId: embeddables_getEmbeddable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/embeddables\n  method: get\n  operationId: embeddables_getEmbeddables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/entries-page-views\n\
  \  method: get\n  operationId: entriesPageViews_getEntriesPageViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/entries\n  method: get\n  operationId: entries_getEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/entries/{entryId}/events\n  method: get\n  operationId: entries_getEntryEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/entries/{entryId}\n  method: get\n  operationId: entries_getEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/experiments/{experimentId}\n\
  \  method: get\n  operationId: experiments_getExperiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/experiments\n  method: get\n  operationId: experiments_getExperiments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/embeddables/agentic-access/embeddables-agentic-access.yml
summary_line: 11 operations · 1 acting
tags:
- Company
- Forms
- Quizzes
- Customer Onboarding
- No-Code
- Split Testing
- Analytics
---
