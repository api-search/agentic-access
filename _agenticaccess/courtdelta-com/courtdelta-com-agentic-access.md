---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 6
api_specs:
- filename: courtdelta-com-attorney-cta-api-openapi.yml
  format: yaml
  label: Court Delta Attorney Cta API
  slug: courtdelta-com-attorney-cta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-attorney-cta-api-openapi.yml
- filename: courtdelta-com-calendar-api-openapi.yml
  format: yaml
  label: Court Delta Calendar API
  slug: courtdelta-com-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-calendar-api-openapi.yml
- filename: courtdelta-com-case-lookup-public-api-openapi.yml
  format: yaml
  label: Court Delta Case Lookup Public API
  slug: courtdelta-com-case-lookup-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-case-lookup-public-api-openapi.yml
- filename: courtdelta-com-case-summary-api-openapi.yml
  format: yaml
  label: Court Delta Case Summary API
  slug: courtdelta-com-case-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-case-summary-api-openapi.yml
- filename: courtdelta-com-citation-check-api-openapi.yml
  format: yaml
  label: Court Delta Citation Check API
  slug: courtdelta-com-citation-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-citation-check-api-openapi.yml
- filename: courtdelta-com-court-date-lookup-api-openapi.yml
  format: yaml
  label: Court Delta Court Date Lookup API
  slug: courtdelta-com-court-date-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-court-date-lookup-api-openapi.yml
- filename: courtdelta-com-courthouse-info-api-openapi.yml
  format: yaml
  label: Court Delta Courthouse Info API
  slug: courtdelta-com-courthouse-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-courthouse-info-api-openapi.yml
- filename: courtdelta-com-expunction-options-api-openapi.yml
  format: yaml
  label: Court Delta Expunction Options API
  slug: courtdelta-com-expunction-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-expunction-options-api-openapi.yml
- filename: courtdelta-com-license-points-api-openapi.yml
  format: yaml
  label: Court Delta License Points API
  slug: courtdelta-com-license-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-license-points-api-openapi.yml
- filename: courtdelta-com-public-api-openapi.yml
  format: yaml
  label: Court Delta Public API
  slug: courtdelta-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-public-api-openapi.yml
- filename: courtdelta-com-settings-api-openapi.yml
  format: yaml
  label: Court Delta Settings API
  slug: courtdelta-com-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-settings-api-openapi.yml
- filename: courtdelta-com-subscribe-api-openapi.yml
  format: yaml
  label: Court Delta Subscribe API
  slug: courtdelta-com-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-subscribe-api-openapi.yml
consequence_counts:
  physical: 2
  read: 6
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Court Delta Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/citation-check
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/court-scam-check
operation_count: 13
overview: 'Court Delta exposes 13 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 5 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Court Delta
provider_slug: courtdelta-com
slug: courtdelta-com-agentic-access
source_filename: courtdelta-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/courtdelta-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 6\n    acting: 7\n  by_consequence:\n    read: 6\n    write: 5\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/case-lookup-public\n  method: get\n  operationId: caseLookupPublic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/court-date-lookup\n  method: post\n  operationId: courtDateLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/case-summary\n  method: get\n  operationId: caseSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calendar\n  method: get\n  operationId: calendarExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/settings\n  method: get\n  operationId: getSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/subscribe\n  method: post\n  operationId: subscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/expunction-options\n  method: get\n  operationId: expunctionOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/license-points\n  method: post\n  operationId: licensePoints\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/courthouse-info\n  method: get\n  operationId: courthouseInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/citation-check\n  method: post\n  operationId: citationCheck\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/attorney-cta\n  method: post\n  operationId: attorneyCta\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/subscribe/confirm\n  method: post\n  operationId: confirmSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/court-scam-check\n  method: post\n  operationId: courtScamCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/courtdelta-com/agentic-access/courtdelta-com-agentic-access.yml
summary_line: 13 operations · 7 acting
tags:
- Company
- Legal
- Court Records
- Case Tracking
- Notification
- North Carolina
- MCP
---
