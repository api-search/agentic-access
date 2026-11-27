---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 3
api_specs:
- filename: factorguide-io-diagnose-api-openapi.yml
  format: yaml
  label: FactorGuide Diagnose API
  slug: factorguide-io-diagnose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factorguide-io/openapi/factorguide-io-diagnose-api-openapi.yml
- filename: factorguide-io-explain-api-openapi.yml
  format: yaml
  label: FactorGuide Explain API
  slug: factorguide-io-explain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factorguide-io/openapi/factorguide-io-explain-api-openapi.yml
- filename: factorguide-io-factorguide-api-openapi.yml
  format: yaml
  label: FactorGuide Factor Guide API
  slug: factorguide-io-factorguide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factorguide-io/openapi/factorguide-io-factorguide-api-openapi.yml
- filename: factorguide-io-health-api-openapi.yml
  format: yaml
  label: FactorGuide Health API
  slug: factorguide-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factorguide-io/openapi/factorguide-io-health-api-openapi.yml
- filename: factorguide-io-llms-txt-api-openapi.yml
  format: yaml
  label: FactorGuide Llms.txt API
  slug: factorguide-io-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factorguide-io/openapi/factorguide-io-llms-txt-api-openapi.yml
- filename: factorguide-io-navigate-api-openapi.yml
  format: yaml
  label: FactorGuide Navigate API
  slug: factorguide-io-navigate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factorguide-io/openapi/factorguide-io-navigate-api-openapi.yml
- filename: factorguide-io-report-outcome-api-openapi.yml
  format: yaml
  label: FactorGuide Report Outcome API
  slug: factorguide-io-report-outcome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factorguide-io/openapi/factorguide-io-report-outcome-api-openapi.yml
- filename: factorguide-io-submit-payment-api-openapi.yml
  format: yaml
  label: FactorGuide Submit Payment API
  slug: factorguide-io-submit-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factorguide-io/openapi/factorguide-io-submit-payment-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FactorGuide Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /submit_payment
operation_count: 8
overview: 'FactorGuide exposes 8 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FactorGuide
provider_slug: factorguide-io
slug: factorguide-io-agentic-access
source_filename: factorguide-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/factorguide-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 5\n    connected: 3\n  by_consequence:\n    write: 4\n    physical: 1\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /navigate\n  method: post\n  operationId: navigate_navigate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /diagnose\n  method: post\n  operationId: diagnose_diagnose_post\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /explain\n  method: post\n  operationId: explain_explain_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /report_outcome\n  method: post\n  operationId: report_outcome_report_outcome_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /submit_payment\n  method:\
  \ post\n  operationId: submit_payment_submit_payment_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: llms_txt_llms_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /402\n  method: get\n  operationId: payment_requirements_402_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/factorguide-io/agentic-access/factorguide-io-agentic-access.yml
summary_line: 8 operations · 5 acting
tags:
- Artificial Intelligence
- Decision Intelligence
- Risk Assessment
- Coupling-Matrix
---
