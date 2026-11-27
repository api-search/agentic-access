---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 17
api_specs:
- filename: htmlcsstoimage-templates-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Templates API
  slug: htmlcsstoimage-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/htmlcsstoimage/openapi/htmlcsstoimage-templates-api-openapi.yml
- filename: htmlcsstoimage-api-keys-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image API Keys API
  slug: htmlcsstoimage-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/htmlcsstoimage/openapi/htmlcsstoimage-api-keys-api-openapi.yml
- filename: htmlcsstoimage-feedback-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Feedback API
  slug: htmlcsstoimage-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/htmlcsstoimage/openapi/htmlcsstoimage-feedback-api-openapi.yml
- filename: htmlcsstoimage-images-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Images API
  slug: htmlcsstoimage-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/htmlcsstoimage/openapi/htmlcsstoimage-images-api-openapi.yml
- filename: htmlcsstoimage-og-configs-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image OG Configs API
  slug: htmlcsstoimage-og-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/htmlcsstoimage/openapi/htmlcsstoimage-og-configs-api-openapi.yml
- filename: htmlcsstoimage-proxies-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Proxies API
  slug: htmlcsstoimage-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/htmlcsstoimage/openapi/htmlcsstoimage-proxies-api-openapi.yml
- filename: htmlcsstoimage-storage-destinations-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Storage Destinations API
  slug: htmlcsstoimage-storage-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/htmlcsstoimage/openapi/htmlcsstoimage-storage-destinations-api-openapi.yml
- filename: htmlcsstoimage-usage-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Usage API
  slug: htmlcsstoimage-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/htmlcsstoimage/openapi/htmlcsstoimage-usage-api-openapi.yml
consequence_counts:
  read: 17
  write: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HTML/CSS to Image Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 40
overview: 'HTML/CSS to Image exposes 40 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 23 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HTML/CSS to Image
provider_slug: htmlcsstoimage
slug: htmlcsstoimage-agentic-access
source_filename: htmlcsstoimage-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/htmlcsstoimage-api-keys-api-openapi.yml, openapi/htmlcsstoimage-feedback-api-openapi.yml,\n  openapi/htmlcsstoimage-images-api-openapi.yml, openapi/htmlcsstoimage-og-configs-api-openapi.yml,\n  openapi/htmlcsstoimage-proxies-api-openapi.yml, openapi/htmlcsstoimage-storage-destinations-api-openapi.yml,\n  openapi/htmlcsstoimage-templates-api-openapi.yml, openapi/htmlcsstoimage-usage-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    acting: 23\n    connected: 17\n  by_consequence:\n    write: 23\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/api-keys\n  method: post\n  operationId: create-api-key\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys\n  method: get\n  operationId: list-api-keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys/{id}\n  method: post\n  operationId: update-api-key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys/{id}\n  method: get\n  operationId: get-api-key\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys/{id}\n  method: delete\n  operationId: delete-api-key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feedback\n  method: post\n  operationId: submit-feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image\n  method: post\n  operationId: create-image\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/{id}\n  method: get\n  operationId: render-image\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/image/{id}\n  method: delete\n  operationId: delete-image\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/{id}.{format}\n  method: get\n  operationId: render-image-format\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/image/batch\n  method: post\n  operationId: create-image-batch\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/batch\n  method: delete\n  operationId: delete-image-batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/batch/templated\n  method: post\n  operationId: create-templated-image-batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/create-and-render/{api_id}/{token}/{format}\n\
  \  method: get\n  operationId: create-and-render\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/images\n  method: get\n  operationId: list-images\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/images/{id}\n  method: get\n  operationId: get-image-metadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/store/{id}\n  method: put\n  operationId: store-image\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/store/{id}.{format}\n\
  \  method: put\n  operationId: store-image-format\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/og-configs\n  method: post\n  operationId: create-og-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/og-configs\n  method: get\n  operationId: list-og-configs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/og-configs/{id}\n  method: post\n  operationId: update-og-config\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/og-configs/{id}\n  method: get\n  operationId: get-og-config\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/og-configs/{id}\n  method: delete\n  operationId: delete-og-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/proxies\n  method: post\n  operationId: create-proxy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/proxies\n  method: get\n  operationId: list-proxies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/proxies/{id}\n  method: post\n  operationId: update-proxy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/proxies/{id}\n  method: get\n  operationId: get-proxy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/proxies/{id}\n  method: delete\n  operationId: delete-proxy\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/storage-destinations\n  method: post\n  operationId: create-storage-destination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/storage-destinations\n  method: get\n  operationId: list-storage-destinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/storage-destinations/{id}\n  method: post\n  operationId: update-storage-destination\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/storage-destinations/{id}\n  method: get\n  operationId: get-storage-destination\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/storage-destinations/{id}\n  method: delete\n  operationId: delete-storage-destination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/storage-destinations/aws-external-id\n  method: get\n  operationId: get-aws-storage-external-id\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/template\n  method: post\n  operationId: create-template\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/template\n  method: get\n  operationId: list-templates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/template/{id}\n  method: post\n  operationId: create-template-version\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/template/{id}\n  method: get\n  operationId: list-template-versions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/template/{id}\n  method: delete\n  operationId: remove-template\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: get-usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/htmlcsstoimage/agentic-access/htmlcsstoimage-agentic-access.yml
summary_line: 40 operations · 23 acting
tags:
- Image Generation
- HTML to Image
- CSS to Image
- Rendering
- Screenshots
- Templates
---
