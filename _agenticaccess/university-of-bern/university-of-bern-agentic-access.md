---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 30
api_specs:
- filename: university-of-bern-activities-api-openapi.yml
  format: yaml
  label: University of Bern Activities API
  slug: university-of-bern-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-activities-api-openapi.yml
- filename: university-of-bern-client-prefixes-api-openapi.yml
  format: yaml
  label: University of Bern Client Prefixes API
  slug: university-of-bern-client-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-client-prefixes-api-openapi.yml
- filename: university-of-bern-clients-api-openapi.yml
  format: yaml
  label: University of Bern Clients API
  slug: university-of-bern-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-clients-api-openapi.yml
- filename: university-of-bern-credentials-api-openapi.yml
  format: yaml
  label: University of Bern Credentials API
  slug: university-of-bern-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-credentials-api-openapi.yml
- filename: university-of-bern-doi-api-openapi.yml
  format: yaml
  label: University of Bern Doi API
  slug: university-of-bern-doi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-doi-api-openapi.yml
- filename: university-of-bern-dois-api-openapi.yml
  format: yaml
  label: University of Bern Dois API
  slug: university-of-bern-dois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-dois-api-openapi.yml
- filename: university-of-bern-events-api-openapi.yml
  format: yaml
  label: University of Bern Events API
  slug: university-of-bern-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-events-api-openapi.yml
- filename: university-of-bern-heartbeat-api-openapi.yml
  format: yaml
  label: University of Bern Heartbeat API
  slug: university-of-bern-heartbeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-heartbeat-api-openapi.yml
- filename: university-of-bern-media-api-openapi.yml
  format: yaml
  label: University of Bern Media API
  slug: university-of-bern-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-media-api-openapi.yml
- filename: university-of-bern-metadata-api-openapi.yml
  format: yaml
  label: University of Bern Metadata API
  slug: university-of-bern-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-metadata-api-openapi.yml
- filename: university-of-bern-prefixes-api-openapi.yml
  format: yaml
  label: University of Bern Prefixes API
  slug: university-of-bern-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-prefixes-api-openapi.yml
- filename: university-of-bern-provider-prefixes-api-openapi.yml
  format: yaml
  label: University of Bern Provider Prefixes API
  slug: university-of-bern-provider-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-provider-prefixes-api-openapi.yml
- filename: university-of-bern-providers-api-openapi.yml
  format: yaml
  label: University of Bern Providers API
  slug: university-of-bern-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-providers-api-openapi.yml
- filename: university-of-bern-reports-api-openapi.yml
  format: yaml
  label: University of Bern Reports API
  slug: university-of-bern-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-reports-api-openapi.yml
- filename: university-of-bern-repositories-api-openapi.yml
  format: yaml
  label: University of Bern Repositories API
  slug: university-of-bern-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-repositories-api-openapi.yml
- filename: university-of-bern-usage-tracker-api-openapi.yml
  format: yaml
  label: University of Bern Usage Tracker API
  slug: university-of-bern-usage-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-usage-tracker-api-openapi.yml
consequence_counts:
  read: 30
  safety-critical: 1
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: University of Bern Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /credentials/api-keys/{id}
operation_count: 46
overview: 'University of Bern exposes 46 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 15 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: University of Bern
provider_slug: university-of-bern
slug: university-of-bern-agentic-access
source_filename: university-of-bern-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/university-of-bern-mds-api-openapi.yml, openapi/university-of-bern-rest-api-openapi.yml,\n  openapi/university-of-bern-usage-tracker-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    connected: 30\n    acting: 16\n  by_consequence:\n    read: 30\n    write: 15\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /doi\n  method: get\n  operationId: list-all-dois\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /doi/{doi}\n  method: get\n  operationId: list-doi-name\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /doi/{doi}\n  method: put\n  operationId: create-doi-name\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /doi/{doi}\n  method: delete\n  operationId: delete-doi-1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /doi/{doi}/media/{id}\n  method: delete\n  operationId: delete-media-for-doi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{doi}\n  method: get\n  operationId: list-media-for-doi-name\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{doi}\n  method: post\n  operationId: list-media-for-doi-name-1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/{doi}\n  method: get\n  operationId: create-metadata-record-1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/{doi}\n  method: put\n  operationId: create-metadata-record-2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /metadata/{doi}\n  method: delete\n  operationId: delete-metadata-record-for-doi-name\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /activities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /activities/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /client-prefixes\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/totals\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{id}/activities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credentials/api-keys\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /credentials/api-keys\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credentials/api-keys/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dois\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dois\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dois/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dois/{id}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dois/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /dois/{id}/activities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /heartbeat\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prefixes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prefixes/totals\n  method: get\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prefixes/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /provider-prefixes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/totals\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{id}/activities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/{id}\n  method: put\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{id}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/check/{data-repoid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/metric\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/university-of-bern/agentic-access/university-of-bern-agentic-access.yml
summary_line: 46 operations · 16 acting · 1 human-in-the-loop
tags:
- University
- Higher Education
- Education
- Switzerland
- Public Research University
- Research
- Open Science
- Open Access
- Institutional Repository
- Library
- OAI-PMH
- Identity Federation
- Shibboleth
- Research Computing
- Scholarly Publishing
---
