---
acting_count: 0
action_class_counts:
  connected: 18
api_specs:
- filename: paperlantern-ai-fastapi-api-openapi.yml
  format: yaml
  label: Paper Lantern Fast API
  slug: paperlantern-ai-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperlantern-ai/openapi/paperlantern-ai-fastapi-api-openapi.yml
- filename: paperlantern-ai-health-api-openapi.yml
  format: yaml
  label: Paper Lantern Health API
  slug: paperlantern-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperlantern-ai/openapi/paperlantern-ai-health-api-openapi.yml
- filename: paperlantern-ai-learning-api-openapi.yml
  format: yaml
  label: Paper Lantern Learning API
  slug: paperlantern-ai-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperlantern-ai/openapi/paperlantern-ai-learning-api-openapi.yml
- filename: paperlantern-ai-neurips-api-openapi.yml
  format: yaml
  label: Paper Lantern Neurips API
  slug: paperlantern-ai-neurips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperlantern-ai/openapi/paperlantern-ai-neurips-api-openapi.yml
- filename: paperlantern-ai-newsletters-api-openapi.yml
  format: yaml
  label: Paper Lantern Newsletters API
  slug: paperlantern-ai-newsletters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperlantern-ai/openapi/paperlantern-ai-newsletters-api-openapi.yml
- filename: paperlantern-ai-paper-search-api-openapi.yml
  format: yaml
  label: Paper Lantern Paper Search API
  slug: paperlantern-ai-paper-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperlantern-ai/openapi/paperlantern-ai-paper-search-api-openapi.yml
consequence_counts:
  read: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Paper Lantern Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Paper Lantern exposes 18 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Paper Lantern
provider_slug: paperlantern-ai
slug: paperlantern-ai-agentic-access
source_filename: paperlantern-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/paperlantern-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 18\n  by_consequence:\n    read: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /newsletters/list_newsletters\n  method: get\n  operationId: list_newsletters_newsletters_list_newsletters_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /newsletters/get_newsletter\n  method: get\n  operationId: get_newsletter_newsletters_get_newsletter_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /paper_search/\n  method: get\n  operationId: serve_query_paper_search__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paper_search/citations\n  method: get\n  operationId: serve_citations_paper_search_citations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paper_search/get_papers_from_hash_uids\n  method: get\n  operationId: process_get_papers_from_hash_uids_paper_search_get_papers_from_hash_uids_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paper_search/all_hash_uids\n  method: get\n  operationId: get_all_hash_uids_paper_search_all_hash_uids_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paper_search/pdf_paths\n  method: get\n  operationId: get_pdf_paths_paper_search_pdf_paths_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paper_search/grobid_paths\n  method: get\n  operationId: get_grobid_paths_paper_search_grobid_paths_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /learning/get_full_field_layout_outline\n  method: get\n  operationId: serve_full_field_layout_outline_learning_get_full_field_layout_outline_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /learning/get_field_layout\n  method: get\n  operationId: serve_field_layout_learning_get_field_layout_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /learning/get_courses\n  method: get\n  operationId: serve_courses_learning_get_courses_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /learning/get_course_structure\n  method: get\n  operationId: serve_course_structure_learning_get_course_structure_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /learning/get_lesson\n  method: get\n  operationId: serve_lesson_learning_get_lesson_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /learning/get_paper\n  method: get\n  operationId: serve_paper_learning_get_paper_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /neurips/get_poster_by_poster_session_num_and_poster_position\n  method: get\n  operationId: get_poster_by_poster_session_num_and_poster_position_neurips_get_poster_by_poster_session_num_and_poster_position_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /neurips/get_poster_by_uid\n  method: get\n  operationId: get_poster_by_uid_neurips_get_poster_by_uid_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n\
  \  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/paperlantern-ai/agentic-access/paperlantern-ai-agentic-access.yml
summary_line: 18 operations
tags:
- Company
---
