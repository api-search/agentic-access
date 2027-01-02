---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 13
api_specs:
- filename: propertypixel-app-account-api-openapi.yml
  format: yaml
  label: PropertyPixel Account API
  slug: propertypixel-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-account-api-openapi.yml
- filename: propertypixel-app-downloads-api-openapi.yml
  format: yaml
  label: PropertyPixel Downloads API
  slug: propertypixel-app-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-downloads-api-openapi.yml
- filename: propertypixel-app-edit-options-api-openapi.yml
  format: yaml
  label: PropertyPixel Edit options API
  slug: propertypixel-app-edit-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-edit-options-api-openapi.yml
- filename: propertypixel-app-editing-api-openapi.yml
  format: yaml
  label: PropertyPixel Editing API
  slug: propertypixel-app-editing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-editing-api-openapi.yml
- filename: propertypixel-app-jobs-api-openapi.yml
  format: yaml
  label: PropertyPixel Jobs API
  slug: propertypixel-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-jobs-api-openapi.yml
- filename: propertypixel-app-listing-videos-api-openapi.yml
  format: yaml
  label: PropertyPixel Listing videos API
  slug: propertypixel-app-listing-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-listing-videos-api-openapi.yml
- filename: propertypixel-app-photos-api-openapi.yml
  format: yaml
  label: PropertyPixel Photos API
  slug: propertypixel-app-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-photos-api-openapi.yml
- filename: propertypixel-app-projects-api-openapi.yml
  format: yaml
  label: PropertyPixel Projects API
  slug: propertypixel-app-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-projects-api-openapi.yml
- filename: propertypixel-app-quotes-api-openapi.yml
  format: yaml
  label: PropertyPixel Quotes API
  slug: propertypixel-app-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-quotes-api-openapi.yml
- filename: propertypixel-app-recommendations-api-openapi.yml
  format: yaml
  label: PropertyPixel Recommendations API
  slug: propertypixel-app-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-recommendations-api-openapi.yml
- filename: propertypixel-app-uploads-api-openapi.yml
  format: yaml
  label: PropertyPixel Uploads API
  slug: propertypixel-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-uploads-api-openapi.yml
consequence_counts:
  read: 13
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PropertyPixel Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'PropertyPixel exposes 29 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 16 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PropertyPixel
provider_slug: propertypixel-app
slug: propertypixel-app-agentic-access
source_filename: propertypixel-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/propertypixel-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 13\n    acting: 16\n  by_consequence:\n    read: 13\n    write: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /account\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: get\n  operationId: list_projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: post\n  operationId:\
  \ create_project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{id}\n  method: get\n  operationId: get_project\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{id}\n  method: delete\n  operationId: delete_project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{id}/results\n  method: get\n  operationId: show_results\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/photos\n  method: post\n  operationId: add_photos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/photos/delete\n  method: post\n  operationId: delete_photos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads\n  method: post\n  operationId: create_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/{id}/complete\n  method: post\n  operationId: complete_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/upload-links\n  method: post\n  operationId: create_upload_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /edit-options\n  method: get\n  operationId: list_edit_options\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhancements\n  method: post\n  operationId: enhance_photos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stagings\n  method: post\n  operationId: stage_photos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recommendations\n  method: post\n  operationId: get_recommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /recommendations/apply\n  method: post\n  operationId: apply_recommendations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs\n  method: get\n  operationId: get_job_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{id}\n  method: get\n  operationId: get_job\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{id}/pick\n  method: patch\n  operationId: pick_results\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /downloads\n  method: post\n  operationId: get_download_link\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /downloads/{id}\n  method: get\n  operationId: get_download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listing-video-options\n  method: get\n  operationId: list_listing_video_options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listing-videos\n  method: get\n  operationId: list_listing_videos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /listing-videos\n  method: post\n  operationId: create_listing_video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listing-videos/{id}\n  method: get\n  operationId: get_listing_video\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listing-videos/{id}/edits\n  method: post\n  operationId: edit_listing_video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listing-videos/{id}/ai-video\n\
  \  method: post\n  operationId: generate_listing_video_ai\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listing-videos/{id}/exports\n  method: post\n  operationId: export_listing_video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quotes\n  method: post\n  operationId: create_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/propertypixel-app/agentic-access/propertypixel-app-agentic-access.yml
summary_line: 29 operations · 16 acting
tags:
- Real Estate
- Artificial Intelligence
- Photo Editing
- Virtual Staging
- Marketing
---
