---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 19
api_specs:
- filename: zetesis-science-app-api-openapi.yml
  format: yaml
  label: Zetesis App API
  slug: zetesis-science-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-app-api-openapi.yml
- filename: zetesis-science-billing-api-openapi.yml
  format: yaml
  label: Zetesis Billing API
  slug: zetesis-science-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-billing-api-openapi.yml
- filename: zetesis-science-d-api-openapi.yml
  format: yaml
  label: Zetesis D API
  slug: zetesis-science-d-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-d-api-openapi.yml
- filename: zetesis-science-docs-api-openapi.yml
  format: yaml
  label: Zetesis Docs API
  slug: zetesis-science-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-docs-api-openapi.yml
- filename: zetesis-science-evaluate-api-openapi.yml
  format: yaml
  label: Zetesis Evaluate API
  slug: zetesis-science-evaluate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-evaluate-api-openapi.yml
- filename: zetesis-science-healthz-api-openapi.yml
  format: yaml
  label: Zetesis Healthz API
  slug: zetesis-science-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-healthz-api-openapi.yml
- filename: zetesis-science-jobs-api-openapi.yml
  format: yaml
  label: Zetesis Jobs API
  slug: zetesis-science-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-jobs-api-openapi.yml
- filename: zetesis-science-me-api-openapi.yml
  format: yaml
  label: Zetesis Me API
  slug: zetesis-science-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-me-api-openapi.yml
- filename: zetesis-science-plans-api-openapi.yml
  format: yaml
  label: Zetesis Plans API
  slug: zetesis-science-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-plans-api-openapi.yml
- filename: zetesis-science-privacy-api-openapi.yml
  format: yaml
  label: Zetesis Privacy API
  slug: zetesis-science-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-privacy-api-openapi.yml
- filename: zetesis-science-readyz-api-openapi.yml
  format: yaml
  label: Zetesis Readyz API
  slug: zetesis-science-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-readyz-api-openapi.yml
- filename: zetesis-science-request-access-api-openapi.yml
  format: yaml
  label: Zetesis Request Access API
  slug: zetesis-science-request-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-request-access-api-openapi.yml
- filename: zetesis-science-screen-api-openapi.yml
  format: yaml
  label: Zetesis Screen API
  slug: zetesis-science-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-screen-api-openapi.yml
- filename: zetesis-science-signup-api-openapi.yml
  format: yaml
  label: Zetesis Signup API
  slug: zetesis-science-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-signup-api-openapi.yml
- filename: zetesis-science-terms-api-openapi.yml
  format: yaml
  label: Zetesis Terms API
  slug: zetesis-science-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-terms-api-openapi.yml
- filename: zetesis-science-verify-api-openapi.yml
  format: yaml
  label: Zetesis Verify API
  slug: zetesis-science-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-verify-api-openapi.yml
- filename: zetesis-science-well-known-api-openapi.yml
  format: yaml
  label: Zetesis .well Known API
  slug: zetesis-science-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-well-known-api-openapi.yml
- filename: zetesis-science-zetesis-engine-api-openapi.yml
  format: yaml
  label: Zetesis Zetesis Engine API
  slug: zetesis-science-zetesis-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetesis-science/openapi/zetesis-science-zetesis-engine-api-openapi.yml
consequence_counts:
  read: 19
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Zetesis Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 28
overview: 'Zetesis exposes 28 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Zetesis
provider_slug: zetesis-science
slug: zetesis-science-agentic-access
source_filename: zetesis-science-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/zetesis-science-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 19\n    acting: 9\n  by_consequence:\n    read: 19\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: landing__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /request-access\n  method: get\n  operationId: request_page_request_access_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /request-access\n  method:\
  \ post\n  operationId: request_access_request_access_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /docs\n  method: get\n  operationId: docs_page_docs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ard.json\n  method: get\n  operationId: ard_manifest__well_known_ard_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terms\n  method: get\n  operationId: terms_page_terms_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /privacy\n  method: get\n  operationId: privacy_page_privacy_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signup\n  method: get\n  operationId: signup_redirect_signup_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/webhook\n  method: post\n  operationId: billing_webhook_billing_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/success\n  method: get\n  operationId: billing_success_billing_success_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: readyz_readyz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify\n  method: post\n  operationId: verify_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  operationId: me_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /screen\n  method: post\n  operationId: screen_screen_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /evaluate\n  method: post\n  operationId: evaluate_ep_evaluate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{job_id}\n  method: get\n  operationId: job_ep_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /d/{job_id}\n  method: get\n  operationId:\
  \ dossier_page_d__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /app\n  method: get\n  operationId: app_page_app_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plans\n  method: get\n  operationId: plans_page_plans_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /app/classic\n  method: get\n  operationId: app_classic_app_classic_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /app/claim\n  method: post\n  operationId: app_claim_app_claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /app/assess\n  method: post\n  operationId: app_assess_app_assess_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /app/case/{case_id}\n  method: get\n  operationId: app_case_app_case__case_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /app/job/{job_id}\n  method: get\n  operationId: app_job_app_job__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /app/chat\n  method: post\n  operationId: app_chat_app_chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /app/agent/{sid}\n  method: get\n  operationId: agent_history_app_agent__sid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /app/agent\n  method: post\n  operationId: agent_app_agent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/zetesis-science/agentic-access/zetesis-science-agentic-access.yml
summary_line: 28 operations · 9 acting
tags:
- Science
- Artificial Intelligence
- Due Diligence
- Investment
- Platform
---
