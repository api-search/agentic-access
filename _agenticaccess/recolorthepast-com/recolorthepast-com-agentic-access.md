---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 13
api_specs:
- filename: recolorthepast-com-ai-photo-help-api-openapi.yml
  format: yaml
  label: Recolor the Past Ai Photo Help API
  slug: recolorthepast-com-ai-photo-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-ai-photo-help-api-openapi.yml
- filename: recolorthepast-com-ai-photo-tools-api-openapi.yml
  format: yaml
  label: Recolor the Past Ai Photo Tools API
  slug: recolorthepast-com-ai-photo-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-ai-photo-tools-api-openapi.yml
- filename: recolorthepast-com-checkout-api-openapi.yml
  format: yaml
  label: Recolor the Past Checkout API
  slug: recolorthepast-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-checkout-api-openapi.yml
- filename: recolorthepast-com-features-api-openapi.yml
  format: yaml
  label: Recolor the Past Features API
  slug: recolorthepast-com-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-features-api-openapi.yml
- filename: recolorthepast-com-images-api-openapi.yml
  format: yaml
  label: Recolor the Past Images API
  slug: recolorthepast-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-images-api-openapi.yml
- filename: recolorthepast-com-jobs-api-openapi.yml
  format: yaml
  label: Recolor the Past Jobs API
  slug: recolorthepast-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-jobs-api-openapi.yml
- filename: recolorthepast-com-me-api-openapi.yml
  format: yaml
  label: Recolor the Past Me API
  slug: recolorthepast-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-me-api-openapi.yml
- filename: recolorthepast-com-packs-api-openapi.yml
  format: yaml
  label: Recolor the Past Packs API
  slug: recolorthepast-com-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-packs-api-openapi.yml
- filename: recolorthepast-com-subscription-api-openapi.yml
  format: yaml
  label: Recolor the Past Subscription API
  slug: recolorthepast-com-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-subscription-api-openapi.yml
consequence_counts:
  physical: 3
  read: 13
  safety-critical: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Recolor the Past Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/images/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/images/{id}/fullres
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/subscription/checkout
operation_count: 21
overview: 'Recolor the Past exposes 21 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 4 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Recolor the Past
provider_slug: recolorthepast-com
slug: recolorthepast-com-agentic-access
source_filename: recolorthepast-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/recolorthepast-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 13\n    acting: 8\n  by_consequence:\n    read: 13\n    write: 4\n    physical: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /ai-photo-help\n  method: get\n  operationId: recommendPhotoService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai-photo-tools\n  method: get\n  operationId: calculatePhotoArchiveValue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs\n  method: post\n  operationId: createJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - photos\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - photos\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/packs\n  method: get\n  operationId: getPacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/features\n  method: get\n  operationId: getEnabledFeatures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/processing-history\n  method: get\n  operationId: getProcessingHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - photos\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/purchases\n  method: get\n  operationId: getPurchases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - billing\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/me/invoices\n  method: get\n  operationId: getInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - billing\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/albums/{id}\n  method: put\n  operationId: renameAlbum\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - photos\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/images\n  method: get\n  operationId: listImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - photos\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/images/{id}/download-url\n  method: get\n  operationId: getDownloadUrl\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - photos\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/images/{id}/fullres\n  method: post\n  operationId: upgradeToFullResolution\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - photos\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/images/{id}/delete\n  method: post\n  operationId: deleteImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - photos\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/images/{id}/reprocess\n  method:\
  \ post\n  operationId: reprocessPhoto\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - photos\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/images/{id}/cancel\n  method: post\n  operationId: cancelPhoto\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - photos\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/checkout\n  method: post\n  operationId: createCreditCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - billing\n    audience: null\n    token:\n  \
  \    max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/subscription/checkout\n  method: post\n  operationId: createProCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - billing\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/subscription/portal\n  method: post\n  operationId: getBillingPortal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - billing\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/recolorthepast-com/agentic-access/recolorthepast-com-agentic-access.yml
summary_line: 21 operations · 8 acting · 1 human-in-the-loop
tags:
- Online Photo Service
- AI Image Editing
---
