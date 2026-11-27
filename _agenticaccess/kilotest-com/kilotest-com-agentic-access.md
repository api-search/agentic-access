---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 6
api_specs:
- filename: kilotest-com-awaittest-api-openapi.yml
  format: yaml
  label: Kilotest Await Test API
  slug: kilotest-com-awaittest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-awaittest-api-openapi.yml
- filename: kilotest-com-getreport-api-openapi.yml
  format: yaml
  label: Kilotest Get Report API
  slug: kilotest-com-getreport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-getreport-api-openapi.yml
- filename: kilotest-com-listdiagnoses-api-openapi.yml
  format: yaml
  label: Kilotest List Diagnoses API
  slug: kilotest-com-listdiagnoses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-listdiagnoses-api-openapi.yml
- filename: kilotest-com-listissues-api-openapi.yml
  format: yaml
  label: Kilotest List Issues API
  slug: kilotest-com-listissues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-listissues-api-openapi.yml
- filename: kilotest-com-listpages-api-openapi.yml
  format: yaml
  label: Kilotest List Pages API
  slug: kilotest-com-listpages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-listpages-api-openapi.yml
- filename: kilotest-com-listsites-api-openapi.yml
  format: yaml
  label: Kilotest List Sites API
  slug: kilotest-com-listsites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-listsites-api-openapi.yml
- filename: kilotest-com-listviolators-api-openapi.yml
  format: yaml
  label: Kilotest List Violators API
  slug: kilotest-com-listviolators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-listviolators-api-openapi.yml
- filename: kilotest-com-questiondiagnosis-api-openapi.yml
  format: yaml
  label: Kilotest Question Diagnosis API
  slug: kilotest-com-questiondiagnosis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-questiondiagnosis-api-openapi.yml
- filename: kilotest-com-requestfeature-api-openapi.yml
  format: yaml
  label: Kilotest Request Feature API
  slug: kilotest-com-requestfeature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-requestfeature-api-openapi.yml
- filename: kilotest-com-requestnewtest-api-openapi.yml
  format: yaml
  label: Kilotest Request New Test API
  slug: kilotest-com-requestnewtest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-requestnewtest-api-openapi.yml
- filename: kilotest-com-requestretest-api-openapi.yml
  format: yaml
  label: Kilotest Request Retest API
  slug: kilotest-com-requestretest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-requestretest-api-openapi.yml
consequence_counts:
  physical: 1
  read: 6
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kilotest Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/awaitTest/{reportID}
operation_count: 11
overview: 'Kilotest exposes 11 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kilotest
provider_slug: kilotest-com
slug: kilotest-com-agentic-access
source_filename: kilotest-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/kilotest-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 6\n    acting: 5\n  by_consequence:\n    read: 6\n    write: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/listSites\n  method: get\n  operationId: listSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/listPages/{siteID}\n  method: get\n  operationId: listPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/listIssues/{reportID}\n\
  \  method: get\n  operationId: listIssues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/listViolators/{issueID}/{reportID}\n  method: get\n  operationId: listViolators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/listDiagnoses/{issueID}/{reportID}/{catalogIndex}\n  method: get\n  operationId: listDiagnoses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/questionDiagnosis/{issueID}/{reportID}/{catalogIndex}\n  method: post\n  operationId: questionDiagnosis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/getReport/{reportID}\n  method: get\n  operationId: getReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/requestNewTest\n  method: post\n  operationId: requestNewTest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/requestRetest/{reportID}\n  method: post\n  operationId: requestRetest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/requestFeature\n  method: post\n  operationId: requestFeature\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/awaitTest/{reportID}\n  method: post\n  operationId: awaitTest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/kilotest-com/agentic-access/kilotest-com-agentic-access.yml
summary_line: 11 operations · 5 acting
tags:
- Front‑end testing
- Accessibility
- Usability
- Web Standards
- Ensemble testing
---
