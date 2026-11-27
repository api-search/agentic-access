---
acting_count: 44
action_class_counts:
  acting: 44
  connected: 25
api_specs:
- filename: bannerbear-images-api-openapi.yml
  format: yaml
  label: Bannerbear Images API
  slug: bannerbear-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannerbear/openapi/bannerbear-images-api-openapi.yml
- filename: bannerbear-account-api-openapi.yml
  format: yaml
  label: Bannerbear Account API
  slug: bannerbear-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannerbear/openapi/bannerbear-account-api-openapi.yml
- filename: bannerbear-animation-templates-api-openapi.yml
  format: yaml
  label: Bannerbear Animation Templates API
  slug: bannerbear-animation-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannerbear/openapi/bannerbear-animation-templates-api-openapi.yml
- filename: bannerbear-animations-api-openapi.yml
  format: yaml
  label: Bannerbear Animations API
  slug: bannerbear-animations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannerbear/openapi/bannerbear-animations-api-openapi.yml
- filename: bannerbear-assets-api-openapi.yml
  format: yaml
  label: Bannerbear Assets API
  slug: bannerbear-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannerbear/openapi/bannerbear-assets-api-openapi.yml
- filename: bannerbear-batches-api-openapi.yml
  format: yaml
  label: Bannerbear Batches API
  slug: bannerbear-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannerbear/openapi/bannerbear-batches-api-openapi.yml
- filename: bannerbear-image-templates-api-openapi.yml
  format: yaml
  label: Bannerbear Image Templates API
  slug: bannerbear-image-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannerbear/openapi/bannerbear-image-templates-api-openapi.yml
- filename: bannerbear-instant-urls-api-openapi.yml
  format: yaml
  label: Bannerbear Instant Urls API
  slug: bannerbear-instant-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannerbear/openapi/bannerbear-instant-urls-api-openapi.yml
- filename: bannerbear-publications-api-openapi.yml
  format: yaml
  label: Bannerbear Publications API
  slug: bannerbear-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannerbear/openapi/bannerbear-publications-api-openapi.yml
- filename: bannerbear-tool-jobs-api-openapi.yml
  format: yaml
  label: Bannerbear Tool Jobs API
  slug: bannerbear-tool-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannerbear/openapi/bannerbear-tool-jobs-api-openapi.yml
- filename: bannerbear-tools-api-openapi.yml
  format: yaml
  label: Bannerbear Tools API
  slug: bannerbear-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannerbear/openapi/bannerbear-tools-api-openapi.yml
- filename: bannerbear-webhooks-api-openapi.yml
  format: yaml
  label: Bannerbear Webhooks API
  slug: bannerbear-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannerbear/openapi/bannerbear-webhooks-api-openapi.yml
- filename: bannerbear-workflow-runs-api-openapi.yml
  format: yaml
  label: Bannerbear Workflow Runs API
  slug: bannerbear-workflow-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannerbear/openapi/bannerbear-workflow-runs-api-openapi.yml
- filename: bannerbear-workflows-api-openapi.yml
  format: yaml
  label: Bannerbear Workflows API
  slug: bannerbear-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannerbear/openapi/bannerbear-workflows-api-openapi.yml
consequence_counts:
  read: 25
  write: 44
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bannerbear Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 69
overview: 'Bannerbear exposes 69 API operations that an AI agent could call, of which 44 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read and 44 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bannerbear
provider_slug: bannerbear
slug: bannerbear-agentic-access
source_filename: bannerbear-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/bannerbear-account-api-openapi.yml, openapi/bannerbear-animation-templates-api-openapi.yml,\n  openapi/bannerbear-animations-api-openapi.yml, openapi/bannerbear-assets-api-openapi.yml,\n  openapi/bannerbear-batches-api-openapi.yml, openapi/bannerbear-image-templates-api-openapi.yml,\n  openapi/bannerbear-images-api-openapi.yml, openapi/bannerbear-instant-urls-api-openapi.yml,\n  openapi/bannerbear-publications-api-openapi.yml, openapi/bannerbear-tool-jobs-api-openapi.yml,\n  openapi/bannerbear-tools-api-openapi.yml, openapi/bannerbear-webhooks-api-openapi.yml, openapi/bannerbear-workflow-runs-api-openapi.yml,\n  openapi/bannerbear-workflows-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n\
  \  operations: 69\n  by_action_class:\n    connected: 25\n    acting: 44\n  by_consequence:\n    read: 25\n    write: 44\n  human_in_the_loop_required: 0\noperations:\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /animation_templates\n  method: get\n  operationId: getAnimationTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /animation_templates\n  method: post\n  operationId: postAnimationTemplates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /animation_templates/{uid}\n\
  \  method: get\n  operationId: getAnimationTemplatesByUid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /animation_templates/{uid}\n  method: patch\n  operationId: patchAnimationTemplatesByUid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /animation_templates/{uid}\n  method: delete\n  operationId: deleteAnimationTemplatesByUid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /animation_templates/{uid}/animate\n\
  \  method: post\n  operationId: postAnimationTemplatesByUidAnimate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /animations\n  method: get\n  operationId: getAnimations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /animations\n  method: post\n  operationId: postAnimations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /animations/{uid}\n  method: get\n  operationId: getAnimationsByUid\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets\n  method: get\n  operationId: getAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets\n  method: post\n  operationId: postAssets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets/{uid}\n  method: get\n  operationId: getAssetsByUid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets/check\n  method: post\n  operationId: postAssetsCheck\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batches\n  method: get\n  operationId: getBatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batches\n  method: post\n  operationId: postBatches\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batches/{uid}\n  method: get\n  operationId: getBatchesByUid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /image_templates\n  method: get\n  operationId: getImageTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /image_templates\n  method: post\n  operationId: postImageTemplates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /image_templates/{uid}\n  method: get\n  operationId: getImageTemplatesByUid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /image_templates/{uid}\n  method: patch\n  operationId: patchImageTemplatesByUid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /image_templates/{uid}\n  method: delete\n  operationId: deleteImageTemplatesByUid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images\n  method: get\n  operationId: getImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images\n  method: post\n  operationId: postImages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images/{uid}\n  method: get\n  operationId: getImagesByUid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instant_urls\n  method: get\n  operationId: getInstantUrls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instant_urls\n  method: post\n  operationId: postInstantUrls\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instant_urls/{uid}\n  method: get\n  operationId: getInstantUrlsByUid\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instant_urls/{uid}\n  method: patch\n  operationId: patchInstantUrlsByUid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instant_urls/{uid}\n  method: delete\n  operationId: deleteInstantUrlsByUid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /publications\n  method: get\n  operationId: getPublications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /publications/{uid}\n  method: get\n  operationId: getPublicationsByUid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /publications/{uid}/install\n  method: post\n  operationId: postPublicationsByUidInstall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tool_jobs\n  method: get\n  operationId: getToolJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tool_jobs/{uid}\n  method: get\n  operationId: getToolJobsByUid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/remove_bg\n  method: post\n  operationId: postToolsRemoveBg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/generate_ai_image\n  method: post\n  operationId: postToolsGenerateAiImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/generate_ai_video\n  method: post\n  operationId: postToolsGenerateAiVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/video_thumbnails\n  method: post\n  operationId: postToolsVideoThumbnails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/subtitle_video\n  method: post\n  operationId: postToolsSubtitleVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/generate_voiceover\n  method: post\n  operationId: postToolsGenerateVoiceover\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_pdf\n  method: post\n  operationId: postToolsCreatePdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/flatten_pdf\n  method: post\n  operationId: postToolsFlattenPdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/pdf_to_image\n  method: post\n  operationId:\
  \ postToolsPdfToImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/trim_video\n  method: post\n  operationId: postToolsTrimVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/concat_videos\n  method: post\n  operationId: postToolsConcatVideos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /tools/resize_video\n  method: post\n  operationId: postToolsResizeVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/crop_video\n  method: post\n  operationId: postToolsCropVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/overlay_video\n  method: post\n  operationId: postToolsOverlayVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/overlay_image\n  method: post\n  operationId: postToolsOverlayImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/add_audio\n  method: post\n  operationId: postToolsAddAudio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/add_cover_art\n  method: post\n  operationId: postToolsAddCoverArt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_video_slideshow\n  method: post\n  operationId: postToolsCreateVideoSlideshow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/apply_color_filter\n  method: post\n  operationId: postToolsApplyColorFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/soften_video\n  method: post\n  operationId: postToolsSoftenVideo\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/create_gif_preview\n  method: post\n  operationId: postToolsCreateGifPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  operationId: getWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: postWebhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{uid}\n  method: get\n  operationId: getWebhooksByUid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{uid}\n  method: patch\n  operationId: patchWebhooksByUid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{uid}\n  method: delete\n  operationId: deleteWebhooksByUid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflow_runs\n  method: get\n  operationId: getWorkflowRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflow_runs\n  method: post\n  operationId: postWorkflowRuns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflow_runs/{uid}\n  method: get\n  operationId: getWorkflowRunsByUid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows\n  method: get\n  operationId: getWorkflows\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows\n  method: post\n  operationId: postWorkflows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/{uid}\n  method: patch\n  operationId: patchWorkflowsByUid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/{uid}\n  method: delete\n  operationId: deleteWorkflowsByUid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/{uid}\n  method: get\n  operationId: getWorkflowsByUid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bannerbear/agentic-access/bannerbear-agentic-access.yml
summary_line: 69 operations · 44 acting
tags:
- Image Generation
- Video Generation
- Templates
- Media
- Automation
---
