---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 23
api_specs:
- filename: nubela-company-api-api-openapi.yml
  format: yaml
  label: NinjaPear Company API
  slug: nubela-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-company-api-api-openapi.yml
- filename: nubela-competitor-api-api-openapi.yml
  format: yaml
  label: NinjaPear Competitor API
  slug: nubela-competitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-competitor-api-api-openapi.yml
- filename: nubela-customer-api-api-openapi.yml
  format: yaml
  label: NinjaPear Customer API
  slug: nubela-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-customer-api-api-openapi.yml
- filename: nubela-employee-api-api-openapi.yml
  format: yaml
  label: NinjaPear Employee API
  slug: nubela-employee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-employee-api-api-openapi.yml
- filename: nubela-product-api-api-openapi.yml
  format: yaml
  label: NinjaPear Product API
  slug: nubela-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-product-api-api-openapi.yml
- filename: nubela-monitor-api-api-openapi.yml
  format: yaml
  label: NinjaPear Monitor API
  slug: nubela-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-monitor-api-api-openapi.yml
- filename: nubela-contact-api-api-openapi.yml
  format: yaml
  label: NinjaPear Contact API
  slug: nubela-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-contact-api-api-openapi.yml
- filename: nubela-meta-api-api-openapi.yml
  format: yaml
  label: NinjaPear Meta API
  slug: nubela-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-meta-api-api-openapi.yml
consequence_counts:
  read: 23
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nubela Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'Nubela exposes 29 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nubela
provider_slug: nubela
slug: nubela-agentic-access
source_filename: nubela-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/nubela-company-api-api-openapi.yml, openapi/nubela-competitor-api-api-openapi.yml,\n  openapi/nubela-contact-api-api-openapi.yml, openapi/nubela-customer-api-api-openapi.yml, openapi/nubela-employee-api-api-openapi.yml,\n  openapi/nubela-meta-api-api-openapi.yml, openapi/nubela-monitor-api-api-openapi.yml, openapi/nubela-product-api-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 23\n    acting: 6\n  by_consequence:\n    read: 23\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/company/logo\n  method: get\n  operationId: getCompanyLogo\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/company/details\n  method: get\n  operationId: getCompanyDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/company/employee-count\n  method: get\n  operationId: getEmployeeCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/company/website\n  method: get\n  operationId: getCompanyWebsite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/company/search\n  method: get\n  operationId: searchCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/company/updates\n  method: get\n  operationId: getCompanyUpdates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/company/funding\n  method: get\n  operationId: getCompanyFunding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/competitor/listing\n  method: get\n  operationId: getCompetitorListing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contact/disposable-email\n  method: get\n  operationId: checkDisposableEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/customer/listing\n  method: get\n  operationId: getCustomerListing\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/employee/profile\n  method: get\n  operationId: getPersonProfileV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/employee/profile\n  method: get\n  operationId: getPersonProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/employee/similar\n  method: get\n  operationId: getSimilarPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/employee/work-email\n  method: get\n  operationId: getWorkEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/employee/search\n  method: get\n  operationId: searchEmployees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/meta/credit-balance\n  method: get\n  operationId: getCreditBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monitor/feeds\n  method: get\n  operationId: listFeeds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monitor/feeds\n  method: post\n  operationId: createFeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/monitor/feeds/{feed_id}\n  method: get\n  operationId: getFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monitor/feeds/{feed_id}\n  method: patch\n  operationId: updateFeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/monitor/feeds/{feed_id}\n  method: delete\n  operationId: deleteFeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/monitor/feeds/{feed_id}/targets\n  method: post\n  operationId: addTarget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/monitor/feeds/{feed_id}/targets/{target_id}\n  method: patch\n  operationId: updateTarget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/monitor/feeds/{feed_id}/targets/{target_id}\n  method: delete\n  operationId: deleteTarget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/monitor/feeds/{feed_id}/rss.xml\n  method: get\n  operationId: getRssFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monitor/feeds/{feed_id}/feed.json\n  method: get\n  operationId: getJsonFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/product/listing\n  method: get\n  operationId: getProductListing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/product/search\n  method: get\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/product/details\n  method: get\n  operationId: getProductDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nubela/agentic-access/nubela-agentic-access.yml
summary_line: 29 operations · 6 acting
tags:
- Companies
- Company Data
- Competitive Intelligence
- Data
- Data Enrichment
- Monitoring
- People
---
