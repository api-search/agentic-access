---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 10
api_specs:
- filename: papergarden-ai-books-api-openapi.yml
  format: yaml
  label: Papergarden Books API
  slug: papergarden-ai-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-books-api-openapi.yml
- filename: papergarden-ai-credits-api-openapi.yml
  format: yaml
  label: Papergarden Credits API
  slug: papergarden-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-credits-api-openapi.yml
- filename: papergarden-ai-feedback-api-openapi.yml
  format: yaml
  label: Papergarden Feedback API
  slug: papergarden-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-feedback-api-openapi.yml
- filename: papergarden-ai-guide-api-openapi.yml
  format: yaml
  label: Papergarden Guide API
  slug: papergarden-ai-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-guide-api-openapi.yml
- filename: papergarden-ai-image-jobs-api-openapi.yml
  format: yaml
  label: Papergarden Image Jobs API
  slug: papergarden-ai-image-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-image-jobs-api-openapi.yml
- filename: papergarden-ai-images-api-openapi.yml
  format: yaml
  label: Papergarden Images API
  slug: papergarden-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-images-api-openapi.yml
- filename: papergarden-ai-orders-api-openapi.yml
  format: yaml
  label: Papergarden Orders API
  slug: papergarden-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-orders-api-openapi.yml
- filename: papergarden-ai-shared-api-openapi.yml
  format: yaml
  label: Papergarden Shared API
  slug: papergarden-ai-shared-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-shared-api-openapi.yml
consequence_counts:
  physical: 3
  read: 10
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Papergarden Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /feedback
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /orders/{orderId}
operation_count: 33
overview: 'Papergarden exposes 33 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 20 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Papergarden
provider_slug: papergarden-ai
slug: papergarden-ai-agentic-access
source_filename: papergarden-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: generated\nsource: openapi/papergarden-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 10\n    acting: 23\n  by_consequence:\n    read: 10\n    write: 20\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /guide\n  method: get\n  operationId: get_guide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books\n  method: post\n  operationId: create_book\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books\n  method: get\n  operationId: list_books\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/{bookId}/show\n  method: get\n  operationId: show_book\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/{bookId}\n  method: get\n  operationId: get_book\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shared/{shareToken}\n  method: get\n  operationId: view_book\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/{bookId}/edits/set_book\n  method: post\n  operationId:\
  \ set_book\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/{bookId}/edits/add_pages\n  method: post\n  operationId: add_pages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/{bookId}/edits/delete_pages\n  method: post\n  operationId: delete_pages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /books/{bookId}/edits/move_page\n  method: post\n  operationId: move_page\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/{bookId}/edits/duplicate_page\n  method: post\n  operationId: duplicate_page\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/{bookId}/edits/set_page\n  method: post\n  operationId: set_page\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/{bookId}/edits/add_layers\n  method: post\n  operationId: add_layers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/{bookId}/edits/add_scenes\n  method: post\n  operationId: add_scenes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/{bookId}/edits/update_layers\n  method: post\n  operationId: update_layers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/{bookId}/edits/delete_layers\n  method: post\n  operationId: delete_layers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/{bookId}/edits/move_layer\n  method: post\n  operationId: move_layer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/{bookId}/edits/copy_layer\n  method: post\n  operationId: copy_layer\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/{bookId}/versions\n  method: get\n  operationId: list_versions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/{bookId}/edits/restore_version\n  method: post\n  operationId: restore_version\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/{bookId}/edits\n  method: post\n  operationId: edit_book\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/{bookId}/assets\n  method: post\n  operationId: add_image\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/{bookId}/image-jobs\n  method: post\n  operationId: generate_image\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /image-jobs/check\n  method: post\n  operationId: get_image_job\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /image-jobs/{jobId}/cancel\n  method: post\n  operationId: cancel_image_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credits\n  method: get\n  operationId: get_credits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/{bookId}/uploads\n  method: post\n  operationId: create_upload_url\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/{bookId}/renders\n  method: post\n  operationId: render\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: post\n  operationId: create_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: get\n  operationId: get_orders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /orders/{orderId}\n  method: patch\n  operationId: update_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images\n  method: get\n  operationId: list_images\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback\n  method: post\n  operationId: send_feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/papergarden-ai/agentic-access/papergarden-ai-agentic-access.yml
summary_line: 33 operations · 23 acting
tags:
- Company
- Artificial Intelligence
- Children
- Storytelling
- Printing
---
