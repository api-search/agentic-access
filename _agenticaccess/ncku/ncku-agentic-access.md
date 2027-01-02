---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 30
api_specs:
- filename: ncku-activities-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Activities API
  slug: ncku-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-activities-api-openapi.yml
- filename: ncku-client-prefixes-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Client Prefixes API
  slug: ncku-client-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-client-prefixes-api-openapi.yml
- filename: ncku-clients-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Clients API
  slug: ncku-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-clients-api-openapi.yml
- filename: ncku-credentials-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Credentials API
  slug: ncku-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-credentials-api-openapi.yml
- filename: ncku-doi-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Doi API
  slug: ncku-doi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-doi-api-openapi.yml
- filename: ncku-dois-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Dois API
  slug: ncku-dois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-dois-api-openapi.yml
- filename: ncku-events-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Events API
  slug: ncku-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-events-api-openapi.yml
- filename: ncku-heartbeat-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Heartbeat API
  slug: ncku-heartbeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-heartbeat-api-openapi.yml
- filename: ncku-media-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Media API
  slug: ncku-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-media-api-openapi.yml
- filename: ncku-metadata-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Metadata API
  slug: ncku-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-metadata-api-openapi.yml
- filename: ncku-prefixes-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Prefixes API
  slug: ncku-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-prefixes-api-openapi.yml
- filename: ncku-provider-prefixes-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Provider Prefixes API
  slug: ncku-provider-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-provider-prefixes-api-openapi.yml
- filename: ncku-providers-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Providers API
  slug: ncku-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-providers-api-openapi.yml
- filename: ncku-reports-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Reports API
  slug: ncku-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-reports-api-openapi.yml
- filename: ncku-repositories-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Repositories API
  slug: ncku-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-repositories-api-openapi.yml
- filename: ncku-usage-tracker-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Usage Tracker API
  slug: ncku-usage-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-usage-tracker-api-openapi.yml
consequence_counts:
  read: 30
  safety-critical: 1
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: National Cheng Kung University Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /credentials/api-keys/{id}
operation_count: 46
overview: 'National Cheng Kung University exposes 46 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 15 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: National Cheng Kung University
provider_slug: ncku
slug: ncku-agentic-access
source_filename: ncku-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/ncku-mds-api-openapi.yml, openapi/ncku-rest-api-openapi.yml, openapi/ncku-usage-tracker-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    connected: 30\n    acting: 16\n  by_consequence:\n    read: 30\n    write: 15\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /doi\n  method: get\n  operationId: list-all-dois\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /doi/{doi}\n  method: get\n  operationId: list-doi-name\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /doi/{doi}\n  method: put\n  operationId: create-doi-name\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /doi/{doi}\n  method: delete\n  operationId: delete-doi-1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /doi/{doi}/media/{id}\n  method: delete\n  operationId: delete-media-for-doi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{doi}\n  method: get\n  operationId: list-media-for-doi-name\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{doi}\n  method: post\n  operationId: list-media-for-doi-name-1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/{doi}\n  method: get\n  operationId: create-metadata-record-1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/{doi}\n  method: put\n  operationId: create-metadata-record-2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /metadata/{doi}\n  method: delete\n  operationId: delete-metadata-record-for-doi-name\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /activities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /activities/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /client-prefixes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /clients\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/totals\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{id}/activities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credentials/api-keys\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credentials/api-keys\n\
  \  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credentials/api-keys/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dois\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dois\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dois/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dois/{id}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dois/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dois/{id}/activities\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /heartbeat\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prefixes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prefixes/totals\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /prefixes/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /provider-prefixes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/totals\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{id}/activities\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/{id}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{id}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/check/{data-repoid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/metric\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ncku/agentic-access/ncku-agentic-access.yml
summary_line: 46 operations · 16 acting · 1 human-in-the-loop
tags:
- University
- Higher Education
- Education
- Taiwan
- Asia
- Public Research University
- Open Data
- CKAN
- Research Data
- Library
- Course Catalog
- Institutional Repository
---
