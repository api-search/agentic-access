---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 23
api_specs:
- filename: ragfeed-de-batch-api-openapi.yml
  format: yaml
  label: ragfeed-de Batch API
  slug: ragfeed-de-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-batch-api-openapi.yml
- filename: ragfeed-de-crawl-api-openapi.yml
  format: yaml
  label: ragfeed-de Crawl API
  slug: ragfeed-de-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-crawl-api-openapi.yml
- filename: ragfeed-de-extract-api-openapi.yml
  format: yaml
  label: ragfeed-de Extract API
  slug: ragfeed-de-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-extract-api-openapi.yml
- filename: ragfeed-de-map-api-openapi.yml
  format: yaml
  label: ragfeed-de Map API
  slug: ragfeed-de-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-map-api-openapi.yml
- filename: ragfeed-de-monitor-api-openapi.yml
  format: yaml
  label: ragfeed-de Monitor API
  slug: ragfeed-de-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-monitor-api-openapi.yml
- filename: ragfeed-de-parse-api-openapi.yml
  format: yaml
  label: ragfeed-de Parse API
  slug: ragfeed-de-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-parse-api-openapi.yml
- filename: ragfeed-de-scrape-api-openapi.yml
  format: yaml
  label: ragfeed-de Scrape API
  slug: ragfeed-de-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-scrape-api-openapi.yml
- filename: ragfeed-de-search-api-openapi.yml
  format: yaml
  label: ragfeed-de Search API
  slug: ragfeed-de-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-search-api-openapi.yml
- filename: ragfeed-de-team-api-openapi.yml
  format: yaml
  label: ragfeed-de Team API
  slug: ragfeed-de-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-team-api-openapi.yml
- filename: ragfeed-de-v1-legacy-api-openapi.yml
  format: yaml
  label: ragfeed-de v1 (legacy) API
  slug: ragfeed-de-v1-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-v1-legacy-api-openapi.yml
consequence_counts:
  read: 23
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ragfeed-de Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 44
overview: 'ragfeed-de exposes 44 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read and 21 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ragfeed-de
provider_slug: ragfeed-de
slug: ragfeed-de-agentic-access
source_filename: ragfeed-de-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-10-31'\nmethod: generated\nsource: openapi/ragfeed-de-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    acting: 21\n    connected: 23\n  by_consequence:\n    write: 21\n    read: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/scrape\n  method: post\n  operationId: scrape_v2_scrape_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/parse\n  method: post\n  operationId: parse_v2_parse_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/batch/scrape\n  method: post\n  operationId: batch_scrape_v2_batch_scrape_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/batch/scrape/{job_id}\n  method: get\n  operationId: batch_status_v2_batch_scrape__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/batch/scrape/{job_id}\n  method: delete\n  operationId: batch_cancel_v2_batch_scrape__job_id__delete\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/batch/scrape/{job_id}/errors\n  method: get\n  operationId: batch_errors_v2_batch_scrape__job_id__errors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/crawl/params-preview\n  method: post\n  operationId: crawl_params_preview_v2_crawl_params_preview_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/crawl\n  method: post\n  operationId: crawl_v2_crawl_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/crawl/active\n  method: get\n  operationId: crawl_active_v2_crawl_active_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/crawl/{job_id}\n  method: get\n  operationId: crawl_status_v2_crawl__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/crawl/{job_id}\n  method: delete\n  operationId: crawl_cancel_v2_crawl__job_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/crawl/{job_id}/errors\n  method: get\n  operationId: crawl_errors_v2_crawl__job_id__errors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/map\n  method: post\n  operationId: map_endpoint_v2_map_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/search\n  method: post\n  operationId: search_endpoint_v2_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/extract\n  method: post\n  operationId: extract_v2_extract_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/extract/{job_id}\n  method: get\n  operationId: extract_status_v2_extract__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/monitor\n  method: post\n  operationId: monitor_create_v2_monitor_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/monitor\n  method: get\n  operationId: monitor_list_v2_monitor_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/monitor/estimate\n  method: post\n  operationId: monitor_estimate_v2_monitor_estimate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/monitor/{monitor_id}\n  method: get\n  operationId: monitor_get_v2_monitor__monitor_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/monitor/{monitor_id}\n  method: patch\n  operationId: monitor_update_v2_monitor__monitor_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/monitor/{monitor_id}\n  method: delete\n  operationId: monitor_delete_v2_monitor__monitor_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/monitor/{monitor_id}/run\n  method: post\n  operationId: monitor_run_v2_monitor__monitor_id__run_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/monitor/{monitor_id}/checks\n  method: get\n  operationId: monitor_checks_v2_monitor__monitor_id__checks_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/monitor/{monitor_id}/checks/{check_id}\n  method: get\n  operationId: monitor_check_v2_monitor__monitor_id__checks__check_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/team/credit-usage\n  method: get\n  operationId: credit_usage_v2_team_credit_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/team/credit-usage/historical\n  method: get\n  operationId: credit_usage_historical_v2_team_credit_usage_historical_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/team/queue-status\n  method:\
  \ get\n  operationId: queue_status_v2_team_queue_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scrape\n  method: post\n  operationId: scrape_v1_scrape_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/crawl\n  method: post\n  operationId: crawl_v1_crawl_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/crawl/active\n  method: get\n  operationId: crawl_active_v1_crawl_active_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crawl/{job_id}\n  method: get\n  operationId: crawl_status_v1_crawl__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crawl/{job_id}\n  method: delete\n  operationId: crawl_cancel_v1_crawl__job_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/crawl/{job_id}/errors\n  method: get\n  operationId: crawl_errors_v1_crawl__job_id__errors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/batch/scrape\n  method: post\n  operationId: batch_scrape_v1_batch_scrape_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batch/scrape/{job_id}\n  method: get\n  operationId: batch_status_v1_batch_scrape__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batch/scrape/{job_id}\n  method: delete\n  operationId: batch_cancel_v1_batch_scrape__job_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/batch/scrape/{job_id}/errors\n  method: get\n  operationId: batch_errors_v1_batch_scrape__job_id__errors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/map\n  method: post\n  operationId: map_endpoint_v1_map_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: post\n  operationId: search_v1_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/extract\n  method: post\n  operationId: extract_v1_extract_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/extract/{job_id}\n  method: get\n  operationId: extract_status_v1_extract__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/team/credit-usage\n  method: get\n  operationId: credit_usage_v1_team_credit_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/team/credit-usage/historical\n  method: get\n  operationId: credit_usage_historical_v1_team_credit_usage_historical_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ragfeed-de/agentic-access/ragfeed-de-agentic-access.yml
summary_line: 44 operations · 21 acting
tags:
- Web Scraping
- Ai Data
- EU Hosting
- Compliance
- Software-as-a-Service
---
