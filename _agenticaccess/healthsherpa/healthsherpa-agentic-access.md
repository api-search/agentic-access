---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 10
api_specs:
- filename: healthsherpa-enrollment-sessions-api-openapi.yml
  format: yaml
  label: HealthSherpa Enrollment Sessions API
  slug: healthsherpa-enrollment-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthsherpa/openapi/healthsherpa-enrollment-sessions-api-openapi.yml
- filename: healthsherpa-enrollments-api-openapi.yml
  format: yaml
  label: HealthSherpa Enrollments API
  slug: healthsherpa-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthsherpa/openapi/healthsherpa-enrollments-api-openapi.yml
- filename: healthsherpa-quotes-api-openapi.yml
  format: yaml
  label: HealthSherpa Quotes API
  slug: healthsherpa-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthsherpa/openapi/healthsherpa-quotes-api-openapi.yml
- filename: healthsherpa-reference-api-openapi.yml
  format: yaml
  label: HealthSherpa Reference API
  slug: healthsherpa-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthsherpa/openapi/healthsherpa-reference-api-openapi.yml
- filename: healthsherpa-utility-api-openapi.yml
  format: yaml
  label: HealthSherpa Utility API
  slug: healthsherpa-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthsherpa/openapi/healthsherpa-utility-api-openapi.yml
- filename: healthsherpa-policy-status-api-openapi.yml
  format: yaml
  label: HealthSherpa Policy Status API
  slug: healthsherpa-policy-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthsherpa/openapi/healthsherpa-policy-status-api-openapi.yml
consequence_counts:
  read: 10
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: HealthSherpa Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/enrollments/{enrollment_id}/terminations
operation_count: 17
overview: 'HealthSherpa exposes 17 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 6 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HealthSherpa
provider_slug: healthsherpa
slug: healthsherpa-agentic-access
source_filename: healthsherpa-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/healthsherpa-enrollment-sessions-api-openapi.yml, openapi/healthsherpa-enrollments-api-openapi.yml,\n  openapi/healthsherpa-policy-status-api-openapi.yml, openapi/healthsherpa-quotes-api-openapi.yml,\n  openapi/healthsherpa-reference-api-openapi.yml, openapi/healthsherpa-utility-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    acting: 7\n    connected: 10\n  by_consequence:\n    write: 6\n    read: 10\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/enrollment-sessions\n  method: post\n  operationId: createEnrollmentSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/enrollments\n  method: get\n  operationId: listEnrollments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enrollments\n  method: post\n  operationId: createEnrollment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/enrollments/{enrollment_id}/submissions\n  method: post\n  operationId: submitEnrollmentApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/enrollments/{enrollment_id}/cancellations\n  method: post\n  operationId: cancelEnrollmentApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/enrollments/{enrollment_id}/terminations\n  method: post\n  operationId: terminateEnrollmentApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/enrollments/{enrollment_id}/payment_redirect\n\
  \  method: get\n  operationId: getEnrollmentPaymentRedirect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enrollments/{enrollment_id}/supporting_documentation\n  method: post\n  operationId: uploadEnrollmentSupportingDocumentation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/enrollments/{enrollment_id}\n  method: get\n  operationId: getEnrollment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enrollments/{enrollment_id}\n  method: put\n  operationId: updateEnrollment\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/policy-status/applications\n  method: get\n  operationId: listPolicyStatusApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/policy-status/applications/{confirmation_id}\n  method: get\n  operationId: getPolicyStatusApplication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quotes\n  method: post\n  operationId: createQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reference/counties\n  method: get\n  operationId: listCounties\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reference/issuers\n  method: get\n  operationId: listIssuers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reference/providers\n  method: get\n  operationId: searchProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ping\n  method: get\n  operationId: ping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/healthsherpa/agentic-access/healthsherpa-agentic-access.yml
summary_line: 17 operations · 7 acting · 1 human-in-the-loop
tags:
- Company
- Health Insurance
- Healthcare
- ACA
- Enrollment
- Quoting
- Insurance
- Enhanced Direct Enrollment
- ICHRA
---
