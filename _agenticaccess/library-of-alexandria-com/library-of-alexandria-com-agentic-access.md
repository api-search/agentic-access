---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 18
api_specs:
- filename: library-of-alexandria-com-catalogue-api-openapi.yml
  format: yaml
  label: Library of Alexandria Catalogue API
  slug: library-of-alexandria-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/library-of-alexandria-com/openapi/library-of-alexandria-com-catalogue-api-openapi.yml
- filename: library-of-alexandria-com-free-shelf-api-openapi.yml
  format: yaml
  label: Library of Alexandria Free Shelf API
  slug: library-of-alexandria-com-free-shelf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/library-of-alexandria-com/openapi/library-of-alexandria-com-free-shelf-api-openapi.yml
- filename: library-of-alexandria-com-other-api-openapi.yml
  format: yaml
  label: Library of Alexandria Other API
  slug: library-of-alexandria-com-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/library-of-alexandria-com/openapi/library-of-alexandria-com-other-api-openapi.yml
- filename: library-of-alexandria-com-print-api-openapi.yml
  format: yaml
  label: Library of Alexandria Print API
  slug: library-of-alexandria-com-print-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/library-of-alexandria-com/openapi/library-of-alexandria-com-print-api-openapi.yml
- filename: library-of-alexandria-com-publisher-api-openapi.yml
  format: yaml
  label: Library of Alexandria Publisher API
  slug: library-of-alexandria-com-publisher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/library-of-alexandria-com/openapi/library-of-alexandria-com-publisher-api-openapi.yml
consequence_counts:
  physical: 1
  read: 18
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Library of Alexandria Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/create_custom_print_order
operation_count: 28
overview: 'Library of Alexandria exposes 28 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Library of Alexandria
provider_slug: library-of-alexandria-com
slug: library-of-alexandria-com-agentic-access
source_filename: library-of-alexandria-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/library-of-alexandria-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 18\n    acting: 10\n  by_consequence:\n    read: 18\n    write: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/search_books\n  method: post\n  operationId: search_books\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/get_book\n  method: post\n  operationId: get_book\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/get_summary\n\
  \  method: post\n  operationId: get_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/get_sample\n  method: post\n  operationId: get_sample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/list_free_shelf\n  method: post\n  operationId: list_free_shelf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/read_free_chapter\n  method: post\n  operationId: read_free_chapter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/get_print_options\n\
  \  method: post\n  operationId: get_print_options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/get_publisher_info\n  method: post\n  operationId: get_publisher_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/browse_collection\n  method: post\n  operationId: browse_collection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/get_book_facts\n  method: post\n  operationId: get_book_facts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/get_themes\n  method: post\n  operationId: get_themes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/get_chapter_summary\n  method: post\n  operationId: get_chapter_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/find_quote_source\n  method: post\n  operationId: find_quote_source\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/explain_phrase\n  method: post\n  operationId: explain_phrase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/recommend_classics\n  method: post\n  operationId: recommend_classics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote_custom_print\n  method: post\n  operationId: quote_custom_print\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/get_cover_upload_link\n  method: post\n  operationId: get_cover_upload_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/create_custom_print_order\n  method: post\n  operationId: create_custom_print_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/get_order_status\n  method: post\n  operationId: get_order_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/start_free\n  method: post\n  operationId: start_free\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/create_gift\n  method: post\n  operationId: create_gift\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/get_my_plan\n  method: post\n  operationId: get_my_plan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/list_my_library\n  method: post\n  operationId: list_my_library\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/get_book_outline\n  method: post\n  operationId: get_book_outline\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search_in_book\n  method: post\n  operationId: search_in_book\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/get_passage\n  method: post\n  operationId: get_passage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/get_listen_link\n  method: post\n  operationId: get_listen_link\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/open_in_reader\n  method: post\n  operationId: open_in_reader\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/library-of-alexandria-com/agentic-access/library-of-alexandria-com-agentic-access.yml
summary_line: 28 operations · 10 acting
tags:
- Library
- Books
- Summary
- Print
- Open Data
---
