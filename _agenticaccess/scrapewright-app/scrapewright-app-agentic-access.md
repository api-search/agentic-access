---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 6
api_specs:
- filename: scrapewright-app-crawl-api-openapi.yml
  format: yaml
  label: scrapewright Crawl API
  slug: scrapewright-app-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapewright-app/openapi/scrapewright-app-crawl-api-openapi.yml
- filename: scrapewright-app-credits-api-openapi.yml
  format: yaml
  label: scrapewright Credits API
  slug: scrapewright-app-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapewright-app/openapi/scrapewright-app-credits-api-openapi.yml
- filename: scrapewright-app-demo-api-openapi.yml
  format: yaml
  label: scrapewright Demo API
  slug: scrapewright-app-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapewright-app/openapi/scrapewright-app-demo-api-openapi.yml
- filename: scrapewright-app-detect-api-openapi.yml
  format: yaml
  label: scrapewright Detect API
  slug: scrapewright-app-detect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapewright-app/openapi/scrapewright-app-detect-api-openapi.yml
- filename: scrapewright-app-extract-api-openapi.yml
  format: yaml
  label: scrapewright Extract API
  slug: scrapewright-app-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapewright-app/openapi/scrapewright-app-extract-api-openapi.yml
- filename: scrapewright-app-health-api-openapi.yml
  format: yaml
  label: scrapewright Health API
  slug: scrapewright-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapewright-app/openapi/scrapewright-app-health-api-openapi.yml
- filename: scrapewright-app-jobs-api-openapi.yml
  format: yaml
  label: scrapewright Jobs API
  slug: scrapewright-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapewright-app/openapi/scrapewright-app-jobs-api-openapi.yml
- filename: scrapewright-app-signup-api-openapi.yml
  format: yaml
  label: scrapewright Signup API
  slug: scrapewright-app-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapewright-app/openapi/scrapewright-app-signup-api-openapi.yml
- filename: scrapewright-app-usage-api-openapi.yml
  format: yaml
  label: scrapewright Usage API
  slug: scrapewright-app-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapewright-app/openapi/scrapewright-app-usage-api-openapi.yml
- filename: scrapewright-app-webhooks-api-openapi.yml
  format: yaml
  label: scrapewright Webhooks API
  slug: scrapewright-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapewright-app/openapi/scrapewright-app-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 6
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: scrapewright Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/credits/checkout
operation_count: 13
overview: 'scrapewright exposes 13 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: scrapewright
provider_slug: scrapewright-app
slug: scrapewright-app-agentic-access
source_filename: scrapewright-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/scrapewright-app-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 6\n    acting: 7\n  by_consequence:\n    read: 6\n    write: 6\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/detect\n  method: post\n  operationId: detect_endpoint_v1_detect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/extract\n  method: post\n  operationId: extract_endpoint_v1_extract_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/crawl\n  method: post\n  operationId: crawl_endpoint_v1_crawl_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: job_endpoint_v1_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}/download\n  method: get\n  operationId: job_download_v1_jobs__job_id__download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: get\n  operationId: jobs_endpoint_v1_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/demo\n  method: post\n  operationId: demo_endpoint_v1_demo_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signup\n  method: post\n  operationId: signup_endpoint_v1_signup_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credits/packs\n  method: get\n  operationId: packs_endpoint_v1_credits_packs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credits/checkout\n  method: post\n  operationId: checkout_endpoint_v1_credits_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/stripe\n  method: post\n  operationId: stripe_webhook_v1_webhooks_stripe_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: usage_endpoint_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/scrapewright-app/agentic-access/scrapewright-app-agentic-access.yml
summary_line: 13 operations · 7 acting
tags:
- Company
- Web Scraping
- Software-as-a-Service
- Python
- Open Source
---
