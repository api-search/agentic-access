---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 5
api_specs:
- filename: pixly-app-account-api-openapi.yml
  format: yaml
  label: Pixly Account API
  slug: pixly-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixly-app/openapi/pixly-app-account-api-openapi.yml
- filename: pixly-app-jobs-api-openapi.yml
  format: yaml
  label: Pixly Jobs API
  slug: pixly-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixly-app/openapi/pixly-app-jobs-api-openapi.yml
- filename: pixly-app-tools-api-openapi.yml
  format: yaml
  label: Pixly Tools API
  slug: pixly-app-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixly-app/openapi/pixly-app-tools-api-openapi.yml
- filename: pixly-app-uploads-api-openapi.yml
  format: yaml
  label: Pixly Uploads API
  slug: pixly-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixly-app/openapi/pixly-app-uploads-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  safety-critical: 1
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Pixly Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/tools/reset_season
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/checkout
operation_count: 31
overview: 'Pixly exposes 31 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 24 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pixly
provider_slug: pixly-app
slug: pixly-app-agentic-access
source_filename: pixly-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pixly-app-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 5\n    acting: 26\n  by_consequence:\n    read: 5\n    write: 24\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/tools\n  method: get\n  operationId: list_tools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - tools\n- path: /api/v1/tools/virtual_staging\n  method: post\n  operationId: virtual_staging\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/edit_staged_photo\n  method: post\n  operationId: edit_staged_photo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/cinematic_motion\n  method: post\n  operationId: cinematic_motion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/photo_to_video\n\
  \  method: post\n  operationId: photo_to_video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/before_after_reel\n  method: post\n  operationId: before_after_reel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/flythrough_video\n  method: post\n  operationId: flythrough_video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/before_after_image\n  method: post\n  operationId: before_after_image\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/watermark_photos\n  method: post\n  operationId: watermark_photos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/blur_faces_plates\n  method: post\n  operationId: blur_faces_plates\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/straighten_photo\n  method: post\n  operationId: straighten_photo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/draw_floor_plan\n  method: post\n  operationId: draw_floor_plan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/enhance_photo\n  method: post\n  operationId: enhance_photo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/declutter_photo\n  method: post\n  operationId: declutter_photo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/remove_furniture\n  method: post\n  operationId: remove_furniture\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/day_to_night\n  method: post\n  operationId: day_to_night\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/replace_sky\n  method: post\n  operationId: replace_sky\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n\
  - path: /api/v1/tools/replace_lawn\n  method: post\n  operationId: replace_lawn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/restyle_room\n  method: post\n  operationId: restyle_room\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/reset_season\n  method: post\n  operationId: reset_season\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n\
  \      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/makeover_exterior\n  method: post\n  operationId: makeover_exterior\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/render_floor_plan\n  method: post\n  operationId: render_floor_plan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/touch_up_exterior\n\
  \  method: post\n  operationId: touch_up_exterior\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/upscale_hd\n  method: post\n  operationId: upscale_hd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/tools/plot_sign\n  method: post\n  operationId: plot_sign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/jobs/{id}\n  method: get\n  operationId: get_job\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - tools\n- path: /api/v1/jobs\n  method: get\n  operationId: list_jobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - tools\n- path: /api/v1/library\n  method: get\n  operationId: list_library\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - tools\n- path: /api/v1/account\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n    scope:\n    - tools\n- path: /api/v1/checkout\n  method: post\n  operationId: get_checkout_link\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n- path: /api/v1/uploads\n  method: post\n  operationId: create_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tools\n"
source_yaml_url: https://artifacts.apis.io/pixly-app/agentic-access/pixly-app-agentic-access.yml
summary_line: 31 operations · 26 acting · 1 human-in-the-loop
tags:
- Virtual Staging
- Real Estate
- AI Design
- Floor Plan Software
- Video Tours
- Property Lines
- Real Estate Marketing
---
