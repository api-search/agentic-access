---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 22
api_specs:
- filename: rainbrand-account-api-openapi.yml
  format: yaml
  label: Rainbrand Account API
  slug: rainbrand-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-account-api-openapi.yml
- filename: rainbrand-brands-api-openapi.yml
  format: yaml
  label: Rainbrand Brands API
  slug: rainbrand-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-brands-api-openapi.yml
- filename: rainbrand-images-api-openapi.yml
  format: yaml
  label: Rainbrand Images API
  slug: rainbrand-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-images-api-openapi.yml
- filename: rainbrand-audio-api-openapi.yml
  format: yaml
  label: Rainbrand Audio API
  slug: rainbrand-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-audio-api-openapi.yml
- filename: rainbrand-briefs-api-openapi.yml
  format: yaml
  label: Rainbrand Briefs API
  slug: rainbrand-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-briefs-api-openapi.yml
- filename: rainbrand-feedback-api-openapi.yml
  format: yaml
  label: Rainbrand Feedback API
  slug: rainbrand-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-feedback-api-openapi.yml
- filename: rainbrand-generations-api-openapi.yml
  format: yaml
  label: Rainbrand Generations API
  slug: rainbrand-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-generations-api-openapi.yml
- filename: rainbrand-library-api-openapi.yml
  format: yaml
  label: Rainbrand Library API
  slug: rainbrand-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-library-api-openapi.yml
- filename: rainbrand-models-api-openapi.yml
  format: yaml
  label: Rainbrand Models API
  slug: rainbrand-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-models-api-openapi.yml
- filename: rainbrand-reviews-api-openapi.yml
  format: yaml
  label: Rainbrand Reviews API
  slug: rainbrand-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-reviews-api-openapi.yml
- filename: rainbrand-uploads-api-openapi.yml
  format: yaml
  label: Rainbrand Uploads API
  slug: rainbrand-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-uploads-api-openapi.yml
- filename: rainbrand-videos-api-openapi.yml
  format: yaml
  label: Rainbrand Videos API
  slug: rainbrand-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-videos-api-openapi.yml
consequence_counts:
  read: 22
  write: 31
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Rainbrand Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 53
overview: 'Rainbrand exposes 53 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 31 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rainbrand
provider_slug: rainbrand
slug: rainbrand-agentic-access
source_filename: rainbrand-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/rainbrand-account-api-openapi.yml, openapi/rainbrand-audio-api-openapi.yml,\n  openapi/rainbrand-brands-api-openapi.yml, openapi/rainbrand-briefs-api-openapi.yml, openapi/rainbrand-feedback-api-openapi.yml,\n  openapi/rainbrand-generations-api-openapi.yml, openapi/rainbrand-images-api-openapi.yml, openapi/rainbrand-library-api-openapi.yml,\n  openapi/rainbrand-models-api-openapi.yml, openapi/rainbrand-reviews-api-openapi.yml, openapi/rainbrand-uploads-api-openapi.yml,\n  openapi/rainbrand-videos-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 53\n  by_action_class:\n    connected: 22\n    acting: 31\n  by_consequence:\n    read: 22\n    write: 31\n  human_in_the_loop_required:\
  \ 0\noperations:\n- path: /account\n  method: get\n  operationId: account.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits\n  method: get\n  operationId: credits.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces\n  method: get\n  operationId: workspaces.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audio\n  method: get\n  operationId: audio.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audio/{id}\n  method: get\n  operationId: audio.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /audio/{id}\n  method: delete\n  operationId: audio.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands\n  method: get\n  operationId: brands.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands\n  method: post\n  operationId: brands.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{id}\n  method: get\n  operationId: brands.get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{id}\n  method: delete\n  operationId: brands.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{id}/logo\n  method: put\n  operationId: brands.updateLogo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{id}/logo/file\n  method: put\n  operationId: brands.uploadLogoFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{id}/logo/file/signed/{token}\n  method: put\n  operationId: brands.uploadLogoFileSigned\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{id}/skill\n  method: get\n  operationId: brands.inspect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{id}/exports\n  method: post\n  operationId: brands.createExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{id}/exports/{skillId}\n  method: get\n  operationId: brands.getExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{id}/edits\n  method: post\n  operationId: brands.edit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{id}/font-assets\n  method: post\n  operationId: brands.uploadFontAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{id}/edits/{editId}\n  method: get\n  operationId: brands.getEdit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{id}/edits/{editId}/files\n  method: get\n  operationId: brands.getEditFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{id}/edits/{editId}/interactions/{interactionId}/responses\n  method: post\n  operationId: brands.continueEdit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{id}/edits/{editId}/apply\n\
  \  method: post\n  operationId: brands.applyEdit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{id}/edits/{editId}/discard\n  method: post\n  operationId: brands.discardEdit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /briefs\n  method: post\n  operationId: briefs.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /briefs/{id}\n  method: get\n  operationId: briefs.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback\n  method: post\n  operationId: feedback.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generations\n  method: post\n  operationId: generations.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generations\n  method: get\n  operationId: generations.list\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /generations/{id}\n  method: get\n  operationId: generations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images\n  method: get\n  operationId: images.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images\n  method: delete\n  operationId: images.deleteMany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images/{id}\n  method: get\n  operationId: images.get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images/{id}\n  method: delete\n  operationId: images.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images/generations\n  method: post\n  operationId: images.generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images/{id}/edit\n  method: post\n  operationId: images.edit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images/{id}/resize\n  method: post\n  operationId: images.resize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images/{id}/remove-background\n  method: post\n  operationId: images.removeBackground\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images/{id}/vectorize\n  method: post\n  operationId: images.vectorize\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images/uploads\n  method: post\n  operationId: images.upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images/uploads/file\n  method: post\n  operationId: images.uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images/uploads/file/signed/{token}\n\
  \  method: post\n  operationId: images.uploadFileSigned\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images/search\n  method: post\n  operationId: images.search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{id}/library\n  method: post\n  operationId: library.add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /brands/{id}/library\n  method: get\n  operationId: library.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{id}/library/{mediaId}\n  method: delete\n  operationId: library.remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /models\n  method: get\n  operationId: models.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/{provider}/{model}\n  method: get\n  operationId: models.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /reviews\n  method: post\n  operationId: reviews.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reviews/{id}\n  method: get\n  operationId: reviews.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /uploads\n  method: post\n  operationId: uploads.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos\n  method: get\n  operationId: videos.list\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{id}\n  method: get\n  operationId: videos.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{id}\n  method: delete\n  operationId: videos.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rainbrand/agentic-access/rainbrand-agentic-access.yml
summary_line: 53 operations · 31 acting
tags:
- Company
- Brand Management
- Image Generation
- Artificial Intelligence
- Agents
- MCP
- Marketing
- Creative
---
