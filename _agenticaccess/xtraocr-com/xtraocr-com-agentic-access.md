---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 7
api_specs:
- filename: xtraocr-com-documents-api-openapi.yml
  format: yaml
  label: xtra-ocr Documents API
  slug: xtraocr-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtraocr-com/openapi/xtraocr-com-documents-api-openapi.yml
- filename: xtraocr-com-healthz-api-openapi.yml
  format: yaml
  label: xtra-ocr Healthz API
  slug: xtraocr-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtraocr-com/openapi/xtraocr-com-healthz-api-openapi.yml
- filename: xtraocr-com-jobs-api-openapi.yml
  format: yaml
  label: xtra-ocr Jobs API
  slug: xtraocr-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtraocr-com/openapi/xtraocr-com-jobs-api-openapi.yml
- filename: xtraocr-com-pricing-api-openapi.yml
  format: yaml
  label: xtra-ocr Pricing API
  slug: xtraocr-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtraocr-com/openapi/xtraocr-com-pricing-api-openapi.yml
- filename: xtraocr-com-usage-api-openapi.yml
  format: yaml
  label: xtra-ocr Usage API
  slug: xtraocr-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtraocr-com/openapi/xtraocr-com-usage-api-openapi.yml
consequence_counts:
  read: 7
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: xtra-ocr Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'xtra-ocr exposes 10 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: xtra-ocr
provider_slug: xtraocr-com
slug: xtraocr-com-agentic-access
source_filename: xtraocr-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: generated\nsource: openapi/xtraocr-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 3\n    connected: 7\n  by_consequence:\n    write: 3\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/parse\n  method: post\n  operationId: parse_v1_parse_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/limits\n  method: get\n  operationId: limits_v1_limits_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: post\n  operationId: creer_tache_v1_jobs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: etat_tache_v1_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}\n  method: delete\n  operationId: supprimer_tache_v1_jobs__job_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}/result\n  method: get\n  operationId: resultat_tache_v1_jobs__job_id__result_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}/pdf\n  method: get\n  operationId: pdf_tache_v1_jobs__job_id__pdf_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: usage_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pricing\n  method: get\n  operationId: pricing_v1_pricing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/xtraocr-com/agentic-access/xtraocr-com-agentic-access.yml
summary_line: 10 operations · 3 acting
tags:
- OCR
- PDF
- Markdown
- Artificial Intelligence
- Software-as-a-Service
---
