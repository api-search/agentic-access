---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 15
api_specs:
- filename: beyourcover-com-account-api-openapi.yml
  format: yaml
  label: BeYourCover Account API
  slug: beyourcover-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyourcover-com/openapi/beyourcover-com-account-api-openapi.yml
- filename: beyourcover-com-books-api-openapi.yml
  format: yaml
  label: BeYourCover Books API
  slug: beyourcover-com-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyourcover-com/openapi/beyourcover-com-books-api-openapi.yml
- filename: beyourcover-com-clients-api-openapi.yml
  format: yaml
  label: BeYourCover Clients API
  slug: beyourcover-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyourcover-com/openapi/beyourcover-com-clients-api-openapi.yml
- filename: beyourcover-com-covers-api-openapi.yml
  format: yaml
  label: BeYourCover Covers API
  slug: beyourcover-com-covers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyourcover-com/openapi/beyourcover-com-covers-api-openapi.yml
- filename: beyourcover-com-jobs-api-openapi.yml
  format: yaml
  label: BeYourCover Jobs API
  slug: beyourcover-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyourcover-com/openapi/beyourcover-com-jobs-api-openapi.yml
- filename: beyourcover-com-service-api-openapi.yml
  format: yaml
  label: BeYourCover Service API
  slug: beyourcover-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyourcover-com/openapi/beyourcover-com-service-api-openapi.yml
- filename: beyourcover-com-templates-api-openapi.yml
  format: yaml
  label: BeYourCover Templates API
  slug: beyourcover-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyourcover-com/openapi/beyourcover-com-templates-api-openapi.yml
- filename: beyourcover-com-wraps-api-openapi.yml
  format: yaml
  label: BeYourCover Wraps API
  slug: beyourcover-com-wraps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyourcover-com/openapi/beyourcover-com-wraps-api-openapi.yml
consequence_counts:
  read: 15
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: BeYourCover Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 34
overview: 'BeYourCover exposes 34 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 19 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BeYourCover
provider_slug: beyourcover-com
slug: beyourcover-com-agentic-access
source_filename: beyourcover-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/beyourcover-com-account-api-openapi.yml, openapi/beyourcover-com-books-api-openapi.yml,\n  openapi/beyourcover-com-clients-api-openapi.yml, openapi/beyourcover-com-covers-api-openapi.yml,\n  openapi/beyourcover-com-jobs-api-openapi.yml, openapi/beyourcover-com-service-api-openapi.yml,\n  openapi/beyourcover-com-templates-api-openapi.yml, openapi/beyourcover-com-wraps-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 15\n    acting: 19\n  by_consequence:\n    read: 15\n    write: 19\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/capabilities\n  method: get\n  operationId: getCapabilities\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/books\n  method: post\n  operationId: createBook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/books\n  method: get\n  operationId: listBooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/books/{bookId}\n  method: patch\n  operationId: updateBook\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/books/{bookId}/motifs\n  method: get\n  operationId: listBookMotifs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients\n  method: get\n  operationId: listClients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients\n  method: post\n  operationId: createClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/books/{bookId}/client\n  method: put\n  operationId: assignBookToClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/covers/generate\n  method: post\n  operationId: generateCovers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/covers/{coverId}\n  method: get\n  operationId: getCover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/covers/{coverId}\n\
  \  method: patch\n  operationId: setCoverVisibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/covers/{coverId}/variations\n  method: post\n  operationId: createVariations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/covers/{coverId}/edit-image\n  method: post\n  operationId: editCoverImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/covers/{coverId}/replace-person\n  method: post\n  operationId: replaceCoverPerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/covers/{coverId}/upscale\n  method: post\n  operationId: upscaleCover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/covers/{coverId}/exports\n  method: post\n  operationId: exportCover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/covers/{coverId}/audiobook-cover\n  method: post\n  operationId: createAudiobookCover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/uploads\n  method: post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/covers/generate-reference\n  method: post\n  operationId: generateCoverFromReference\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/covers/import\n  method: post\n  operationId: importCover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/covers/{coverId}/remove-text\n  method: post\n  operationId: removeCoverText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/covers/{coverId}/assets/{assetType}/download\n  method: get\n  operationId: downloadCoverAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/books/{bookId}/covers\n  method: get\n  operationId: listBookCovers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/{jobId}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs\n  method: get\n  operationId: listJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/wraps\n  method: post\n  operationId: createWrap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/wraps\n  method: get\n  operationId: listWraps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/wraps/calculate\n  method: get\n  operationId: calculateWrapDimensions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/wraps/{wrapId}\n  method: get\n  operationId: getWrap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/wraps/{wrapId}/render\n  method: post\n  operationId: renderWrap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/wraps/{wrapId}/extend-front\n  method: post\n  operationId: extendWrapFront\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/beyourcover-com/agentic-access/beyourcover-com-agentic-access.yml
summary_line: 34 operations · 19 acting
tags:
- Company
- Artificial Intelligence
- Book Cover
- Design
- Publishing
---
