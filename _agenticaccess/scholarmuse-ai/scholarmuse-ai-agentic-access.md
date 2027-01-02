---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 27
api_specs:
- filename: scholarmuse-ai-astro-api-openapi.yml
  format: yaml
  label: ScholarMuse Astro API
  slug: scholarmuse-ai-astro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholarmuse-ai/openapi/scholarmuse-ai-astro-api-openapi.yml
- filename: scholarmuse-ai-chem-api-openapi.yml
  format: yaml
  label: ScholarMuse Chem API
  slug: scholarmuse-ai-chem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholarmuse-ai/openapi/scholarmuse-ai-chem-api-openapi.yml
- filename: scholarmuse-ai-earth-api-openapi.yml
  format: yaml
  label: ScholarMuse Earth API
  slug: scholarmuse-ai-earth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholarmuse-ai/openapi/scholarmuse-ai-earth-api-openapi.yml
- filename: scholarmuse-ai-general-api-openapi.yml
  format: yaml
  label: ScholarMuse General API
  slug: scholarmuse-ai-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholarmuse-ai/openapi/scholarmuse-ai-general-api-openapi.yml
- filename: scholarmuse-ai-humanities-api-openapi.yml
  format: yaml
  label: ScholarMuse Humanities API
  slug: scholarmuse-ai-humanities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholarmuse-ai/openapi/scholarmuse-ai-humanities-api-openapi.yml
- filename: scholarmuse-ai-life-api-openapi.yml
  format: yaml
  label: ScholarMuse Life API
  slug: scholarmuse-ai-life-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholarmuse-ai/openapi/scholarmuse-ai-life-api-openapi.yml
consequence_counts:
  read: 27
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ScholarMuse Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 32
overview: 'ScholarMuse exposes 32 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ScholarMuse
provider_slug: scholarmuse-ai
slug: scholarmuse-ai-agentic-access
source_filename: scholarmuse-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/scholarmuse-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 27\n    acting: 5\n  by_consequence:\n    read: 27\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/get_balance\n  method: post\n  operationId: get_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/list_capabilities\n  method: post\n  operationId: list_capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/create_figure\n\
  \  method: post\n  operationId: create_figure\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/edit_figure\n  method: post\n  operationId: edit_figure\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/get_figure\n  method: post\n  operationId: get_figure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search_papers\n  method: post\n  operationId: search_papers\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/get_paper\n  method: post\n  operationId: get_paper\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lookup_gene_protein\n  method: post\n  operationId: lookup_gene_protein\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/get_structure\n  method: post\n  operationId: get_structure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search_clinical_trials\n  method: post\n  operationId: search_clinical_trials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/lookup_drug\n  method: post\n  operationId: lookup_drug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search_expression_data\n  method: post\n  operationId: search_expression_data\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lookup_compound\n  method: post\n  operationId: lookup_compound\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lookup_material\n  method: post\n  operationId: lookup_material\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search_grants\n  method: post\n  operationId:\
  \ search_grants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search_datasets\n  method: post\n  operationId: search_datasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/find_series\n  method: post\n  operationId: find_series\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/get_series\n  method: post\n  operationId: get_series\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify_references\n  method: post\n  operationId: verify_references\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/check_retractions\n  method: post\n  operationId: check_retractions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/journal_info\n  method: post\n  operationId: journal_info\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/get_weather_history\n  method: post\n  operationId: get_weather_history\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search_earthquakes\n  method: post\n  operationId: search_earthquakes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/get_water_data\n  method: post\n  operationId: get_water_data\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search_species_occurrence\n  method: post\n  operationId: search_species_occurrence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/get_air_quality\n  method: post\n  operationId: get_air_quality\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lookup_astro_object\n  method: post\n  operationId: lookup_astro_object\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search_exoplanets\n  method: post\n  operationId: search_exoplanets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/query_gaia\n  method: post\n  operationId: query_gaia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search_archives\n  method: post\n  operationId: search_archives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lookup_integer_sequence\n\
  \  method: post\n  operationId: lookup_integer_sequence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/balance\n  method: get\n  operationId: get_balance_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/scholarmuse-ai/agentic-access/scholarmuse-ai-agentic-access.yml
summary_line: 32 operations · 5 acting
tags:
- Academic
- Artificial Intelligence
- Research
- Tools
- Citations
---
