---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 26
api_specs:
- filename: pictify-io-batch-api-openapi.yml
  format: yaml
  label: pictify-io Batch API
  slug: pictify-io-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictify-io/openapi/pictify-io-batch-api-openapi.yml
- filename: pictify-io-bindings-api-openapi.yml
  format: yaml
  label: pictify-io Bindings API
  slug: pictify-io-bindings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictify-io/openapi/pictify-io-bindings-api-openapi.yml
- filename: pictify-io-gifs-api-openapi.yml
  format: yaml
  label: pictify-io GIFs API
  slug: pictify-io-gifs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictify-io/openapi/pictify-io-gifs-api-openapi.yml
- filename: pictify-io-images-api-openapi.yml
  format: yaml
  label: pictify-io Images API
  slug: pictify-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictify-io/openapi/pictify-io-images-api-openapi.yml
- filename: pictify-io-pdfs-api-openapi.yml
  format: yaml
  label: pictify-io PDFs API
  slug: pictify-io-pdfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictify-io/openapi/pictify-io-pdfs-api-openapi.yml
- filename: pictify-io-templates-api-openapi.yml
  format: yaml
  label: pictify-io Templates API
  slug: pictify-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictify-io/openapi/pictify-io-templates-api-openapi.yml
- filename: pictify-io-webhooks-api-openapi.yml
  format: yaml
  label: pictify-io Webhooks API
  slug: pictify-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictify-io/openapi/pictify-io-webhooks-api-openapi.yml
- filename: pictify-io-gif-api-openapi.yml
  format: yaml
  label: pictify-io Gif API
  slug: pictify-io-gif-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictify-io/openapi/pictify-io-gif-api-openapi.yml
- filename: pictify-io-image-api-openapi.yml
  format: yaml
  label: pictify-io Image API
  slug: pictify-io-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictify-io/openapi/pictify-io-image-api-openapi.yml
- filename: pictify-io-pdf-api-openapi.yml
  format: yaml
  label: pictify-io PDF API
  slug: pictify-io-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictify-io/openapi/pictify-io-pdf-api-openapi.yml
- filename: pictify-io-r-api-openapi.yml
  format: yaml
  label: pictify-io R API
  slug: pictify-io-r-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictify-io/openapi/pictify-io-r-api-openapi.yml
- filename: pictify-io-video-api-openapi.yml
  format: yaml
  label: pictify-io Video API
  slug: pictify-io-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictify-io/openapi/pictify-io-video-api-openapi.yml
- filename: pictify-io-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: pictify-io Webhook Subscriptions API
  slug: pictify-io-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictify-io/openapi/pictify-io-webhook-subscriptions-api-openapi.yml
consequence_counts:
  read: 26
  write: 32
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: pictify-io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 58
overview: 'pictify-io exposes 58 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read and 32 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: pictify-io
provider_slug: pictify-io
slug: pictify-io-agentic-access
source_filename: pictify-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/pictify-io-batch-api-openapi.yml, openapi/pictify-io-bindings-api-openapi.yml,\n  openapi/pictify-io-gif-api-openapi.yml, openapi/pictify-io-gifs-api-openapi.yml, openapi/pictify-io-image-api-openapi.yml,\n  openapi/pictify-io-images-api-openapi.yml, openapi/pictify-io-pdf-api-openapi.yml, openapi/pictify-io-pdfs-api-openapi.yml,\n  openapi/pictify-io-r-api-openapi.yml, openapi/pictify-io-templates-api-openapi.yml, openapi/pictify-io-video-api-openapi.yml,\n  openapi/pictify-io-webhook-subscriptions-api-openapi.yml, openapi/pictify-io-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 58\n  by_action_class:\n    acting: 32\n    connected: 26\n  by_consequence:\n\
  \    write: 32\n    read: 26\n  human_in_the_loop_required: 0\noperations:\n- path: /templates/{uid}/batch-render\n  method: post\n  operationId: batchRenderTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/batch/{batchId}/results\n  method: get\n  operationId: getBatchResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/batch/{batchId}/cancel\n  method: post\n  operationId: cancelBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /bindings\n  method: get\n  operationId: listBindings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bindings\n  method: post\n  operationId: createBinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bindings/{uid}\n  method: get\n  operationId: getBinding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bindings/{uid}\n  method: put\n  operationId: updateBinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bindings/{uid}\n  method: delete\n  operationId: deleteBinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gif\n  method: get\n  operationId: get_gif\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gif\n  method: post\n  operationId: post_gif\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /gif/capture\n  method: post\n  operationId: post_gif_capture\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gif/{uid}\n  method: get\n  operationId: get_gif_uid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gif\n  method: post\n  operationId: createGif\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gif\n  method: get\n  operationId: listGifs\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gif/capture\n  method: post\n  operationId: captureGif\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gif/{uid}\n  method: get\n  operationId: getGif\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /image\n  method: get\n  operationId: get_image\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /image\n  method: post\n  operationId: post_image\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /image/canvas\n  method: post\n  operationId: post_image_canvas\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /image/{uid}\n  method: get\n  operationId: get_image_uid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /image\n  method: post\n  operationId: createImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /image\n  method: get\n  operationId: listImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /image/{uid}\n  method: get\n  operationId: getImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /image/canvas\n  method: post\n  operationId: createCanvasImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pdf/multi-page\n  method: get\n  operationId: get_pdf_multi_page\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pdf/multi-page\n  method: post\n  operationId: post_pdf_multi_page\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pdf/presets\n  method: get\n  operationId: get_pdf_presets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pdf/render\n  method: get\n  operationId: get_pdf_render\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pdf/render\n  method: post\n  operationId: post_pdf_render\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pdf/render\n  method: post\n  operationId: renderPdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pdf/multi-page\n  method: post\n  operationId: renderMultiPagePdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pdf/presets\n  method: get\n  operationId: getPdfPresets\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /r/{templateUid}.{format}\n  method: get\n  operationId: get_r_templateUid_format\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates\n  method: post\n  operationId: createTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{uid}\n  method: get\n  operationId: getTemplate\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{uid}\n  method: put\n  operationId: updateTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{uid}\n  method: delete\n  operationId: deleteTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{uid}/render\n  method: post\n  operationId: renderTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{uid}/render\n  method: get\n  operationId: get_templates_uid_render\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{uid}/variables\n  method: get\n  operationId: getTemplateVariables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/batch/{batchid}/cancel\n  method: post\n  operationId: post_templates_batch_batchid_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /templates/expression/test\n  method: post\n  operationId: post_templates_expression_test\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{uid}/batch-render\n  method: get\n  operationId: get_templates_uid_batch_render\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /video/templates\n  method: get\n  operationId: get_video_templates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /video/templates/generate\n  method: post\n  operationId: post_video_templates_generate\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /video/templates/{templateuid}/preview\n  method: post\n  operationId: post_video_templates_templateuid_preview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /video/templates/{templateuid}/render\n  method: post\n  operationId: post_video_templates_templateuid_render\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /video/templates/{templateuid}/variables\n  method: get\n  operationId: get_video_templates_templateuid_variables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-subscriptions\n  method: get\n  operationId: get_webhook_subscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-subscriptions\n  method: post\n  operationId: post_webhook_subscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-subscriptions/{uid}\n  method: delete\n  operationId: delete_webhook_subscriptions_uid\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-subscriptions\n  method: get\n  operationId: listWebhookSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-subscriptions\n  method: post\n  operationId: createWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-subscriptions/{uid}\n  method: get\n  operationId: getWebhookSubscription\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-subscriptions/{uid}\n  method: put\n  operationId: updateWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-subscriptions/{uid}\n  method: delete\n  operationId: deleteWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/pictify\n  method: post\n  operationId: post_webhooks_pictify\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pictify-io/agentic-access/pictify-io-agentic-access.yml
summary_line: 58 operations · 32 acting
tags:
- Company
- Media
- Templating
- Automation
---
