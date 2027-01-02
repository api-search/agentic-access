---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 7
api_specs:
- filename: vertodigital-com-case-studies-api-openapi.yml
  format: yaml
  label: VertoDigital Case Studies API
  slug: vertodigital-com-case-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertodigital-com/openapi/vertodigital-com-case-studies-api-openapi.yml
- filename: vertodigital-com-contact-api-openapi.yml
  format: yaml
  label: VertoDigital Contact API
  slug: vertodigital-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertodigital-com/openapi/vertodigital-com-contact-api-openapi.yml
- filename: vertodigital-com-meta-api-openapi.yml
  format: yaml
  label: VertoDigital Meta API
  slug: vertodigital-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertodigital-com/openapi/vertodigital-com-meta-api-openapi.yml
- filename: vertodigital-com-readiness-api-openapi.yml
  format: yaml
  label: VertoDigital Readiness API
  slug: vertodigital-com-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertodigital-com/openapi/vertodigital-com-readiness-api-openapi.yml
- filename: vertodigital-com-sandbox-api-openapi.yml
  format: yaml
  label: VertoDigital Sandbox API
  slug: vertodigital-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertodigital-com/openapi/vertodigital-com-sandbox-api-openapi.yml
consequence_counts:
  physical: 1
  read: 7
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: VertoDigital Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent/sandbox/contact
operation_count: 11
overview: 'VertoDigital exposes 11 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VertoDigital
provider_slug: vertodigital-com
slug: vertodigital-com-agentic-access
source_filename: vertodigital-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/vertodigital-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 7\n    acting: 4\n  by_consequence:\n    read: 7\n    write: 3\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /agent/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/contact\n  method: post\n  operationId: submitEnquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/sandbox/contact\n  method: post\n  operationId: submitSandboxEnquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/case-studies\n  method: get\n  operationId: listCaseStudies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/readiness/checks\n  method: post\n  operationId: startReadinessCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/readiness/checks/{job_id}\n  method: get\n  operationId: getReadinessCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/readiness/reports/{slug}\n  method: get\n  operationId: getReadinessReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/readiness/compare/{compare_id}\n  method: get\n  operationId: getReadinessComparison\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/v1/health\n  method: get\n  operationId: getHealthV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/v1/contact\n  method: post\n  operationId: submitEnquiryV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/v1/case-studies\n  method: get\n  operationId: listCaseStudiesV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vertodigital-com/agentic-access/vertodigital-com-agentic-access.yml
summary_line: 11 operations · 4 acting
tags:
- Company
- Marketing
- B2B
- Artificial Intelligence
- Tech
- Agency
---
