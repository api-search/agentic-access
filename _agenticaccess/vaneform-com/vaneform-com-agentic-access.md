---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 11
api_specs:
- filename: vaneform-com-compare-api-openapi.yml
  format: yaml
  label: Vaneform Compare API
  slug: vaneform-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaneform-com/openapi/vaneform-com-compare-api-openapi.yml
- filename: vaneform-com-domain-api-openapi.yml
  format: yaml
  label: Vaneform Domain API
  slug: vaneform-com-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaneform-com/openapi/vaneform-com-domain-api-openapi.yml
- filename: vaneform-com-keyword-api-openapi.yml
  format: yaml
  label: Vaneform Keyword API
  slug: vaneform-com-keyword-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaneform-com/openapi/vaneform-com-keyword-api-openapi.yml
- filename: vaneform-com-account-api-openapi.yml
  format: yaml
  label: Vaneform Account API
  slug: vaneform-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaneform-com/openapi/vaneform-com-account-api-openapi.yml
- filename: vaneform-com-bulk-traffic-api-openapi.yml
  format: yaml
  label: Vaneform Bulk Traffic API
  slug: vaneform-com-bulk-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaneform-com/openapi/vaneform-com-bulk-traffic-api-openapi.yml
consequence_counts:
  read: 11
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vaneform Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Vaneform exposes 13 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vaneform
provider_slug: vaneform-com
slug: vaneform-com-agentic-access
source_filename: vaneform-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/vaneform-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 11\n    acting: 2\n  by_consequence:\n    read: 11\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /domains/{domain}\n  method: get\n  operationId: lookupDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{domain}/scale\n  method: get\n  operationId: getDomainScale\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{domain}/registry\n\
  \  method: get\n  operationId: getDomainRegistry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{domain}/profile\n  method: get\n  operationId: getDomainProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{domain}/popularity\n  method: get\n  operationId: getDomainPopularity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{domain}/baidu\n  method: get\n  operationId: getDomainBaidu\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{domain}/search\n  method: get\n  operationId: getDomainSearch\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keyword\n  method: get\n  operationId: lookupKeyword\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk\n  method: get\n  operationId: compareBulk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tld\n  method: get\n  operationId: compareTld\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /traffic/bulk\n  method: post\n  operationId: bulkTrafficLookup\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /registry/bulk\n  method: post\n  operationId: bulkRegistryLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/vaneform-com/agentic-access/vaneform-com-agentic-access.yml
summary_line: 13 operations · 2 acting
tags:
- Analytics
- Traffic
- SEO
- Web
- Free
---
