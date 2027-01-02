---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 13
api_specs:
- filename: smarterdata-account-api-openapi.yml
  format: yaml
  label: Smarter Data Account API
  slug: smarterdata-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-account-api-openapi.yml
- filename: smarterdata-companies-api-openapi.yml
  format: yaml
  label: Smarter Data Companies API
  slug: smarterdata-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-companies-api-openapi.yml
- filename: smarterdata-contacts-api-openapi.yml
  format: yaml
  label: Smarter Data Contacts API
  slug: smarterdata-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-contacts-api-openapi.yml
- filename: smarterdata-live-api-openapi.yml
  format: yaml
  label: Smarter Data Live API
  slug: smarterdata-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-live-api-openapi.yml
- filename: smarterdata-size-api-openapi.yml
  format: yaml
  label: Smarter Data Size API
  slug: smarterdata-size-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-size-api-openapi.yml
- filename: smarterdata-verify-and-crawl-api-openapi.yml
  format: yaml
  label: Smarter Data Verify and crawl API
  slug: smarterdata-verify-and-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-verify-and-crawl-api-openapi.yml
consequence_counts:
  read: 13
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Smarter Data Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Smarter Data exposes 16 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Smarter Data
provider_slug: smarterdata
slug: smarterdata-agentic-access
source_filename: smarterdata-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/smarterdata-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 13\n    acting: 3\n  by_consequence:\n    read: 13\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/count\n  method: get\n  operationId: count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schema\n  method: get\n  operationId: getSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies\n  method: get\n  operationId: searchCompanies\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{business_id}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{business_id}/contacts\n  method: get\n  operationId: revealContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts\n  method: get\n  operationId: searchContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/live/places\n  method: get\n  operationId: livePlaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/live/search\n  method: get\n  operationId: liveSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify/email\n  method: post\n  operationId: verifyEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify/bulk\n  method: post\n  operationId: verifyBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scrape\n  method: post\n  operationId: crawlWebsites\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/usage\n  method: get\n  operationId: usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/list\n  method: get\n  operationId: myList\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/packs\n  method: get\n  operationId: creditPacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/smarterdata/agentic-access/smarterdata-agentic-access.yml
summary_line: 16 operations · 3 acting
tags:
- Data
- Business
- US
- Local
---
