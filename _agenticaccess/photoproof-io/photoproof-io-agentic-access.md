---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 14
api_specs:
- filename: photoproof-io-devices-api-openapi.yml
  format: yaml
  label: photoproof.io Devices API
  slug: photoproof-io-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-devices-api-openapi.yml
- filename: photoproof-io-events-api-openapi.yml
  format: yaml
  label: photoproof.io Events API
  slug: photoproof-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-events-api-openapi.yml
- filename: photoproof-io-galleries-api-openapi.yml
  format: yaml
  label: photoproof.io Galleries API
  slug: photoproof-io-galleries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-galleries-api-openapi.yml
- filename: photoproof-io-health-api-openapi.yml
  format: yaml
  label: photoproof.io Health API
  slug: photoproof-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-health-api-openapi.yml
- filename: photoproof-io-hooks-api-openapi.yml
  format: yaml
  label: photoproof.io Hooks API
  slug: photoproof-io-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-hooks-api-openapi.yml
- filename: photoproof-io-license-api-openapi.yml
  format: yaml
  label: photoproof.io License API
  slug: photoproof-io-license-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-license-api-openapi.yml
- filename: photoproof-io-me-api-openapi.yml
  format: yaml
  label: photoproof.io Me API
  slug: photoproof-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-me-api-openapi.yml
- filename: photoproof-io-pages-api-openapi.yml
  format: yaml
  label: photoproof.io Pages API
  slug: photoproof-io-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-pages-api-openapi.yml
- filename: photoproof-io-plans-api-openapi.yml
  format: yaml
  label: photoproof.io Plans API
  slug: photoproof-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-plans-api-openapi.yml
- filename: photoproof-io-search-api-openapi.yml
  format: yaml
  label: photoproof.io Search API
  slug: photoproof-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-search-api-openapi.yml
- filename: photoproof-io-updates-api-openapi.yml
  format: yaml
  label: photoproof.io Updates API
  slug: photoproof-io-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-updates-api-openapi.yml
consequence_counts:
  read: 14
  safety-critical: 1
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: photoproof.io Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/devices/{id}
operation_count: 28
overview: 'photoproof.io exposes 28 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 13 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: photoproof.io
provider_slug: photoproof-io
slug: photoproof-io-agentic-access
source_filename: photoproof-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/photoproof-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 14\n    acting: 14\n  by_consequence:\n    read: 14\n    write: 13\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/plans\n  method: get\n  operationId: getPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pages\n  method: get\n  operationId: listPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n\
  \  method: get\n  operationId: searchSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/galleries\n  method: get\n  operationId: listMyGalleries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/galleries\n  method: post\n  operationId: createGallery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/galleries/{id}\n  method:\
  \ get\n  operationId: getMyGallery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/galleries/{id}/photos\n  method: get\n  operationId: listMyPhotos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/galleries/{id}/photos\n  method: post\n  operationId: uploadPhoto\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/galleries/{id}/photos/{photoId}\n  method: put\n  operationId: replacePhoto\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/galleries/{id}/photos/{photoId}\n  method: delete\n  operationId: deletePhoto\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/galleries/{id}/uploads\n  method: post\n  operationId: initUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/galleries/{id}/uploads/complete\n  method: post\n  operationId: completeUpload\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/galleries/{id}/uploads/batch\n  method: post\n  operationId: initBatchUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/galleries/{id}/uploads/batch/complete\n  method: post\n  operationId: completeBatchUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/devices\n  method: get\n  operationId: listDevices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/devices\n  method: post\n  operationId: registerDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/devices/{id}\n  method: delete\n  operationId: revokeDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/license/activate\n  method: post\n \
  \ operationId: activateLicense\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/license/validate\n  method: post\n  operationId: validateLicense\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/license/deactivate\n  method: post\n  operationId: deactivateLicense\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/updates/{product}\n  method: get\n  operationId: productUpdate\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/galleries/{id}/selections\n  method: get\n  operationId: getMySelections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hooks\n  method: get\n  operationId: listHooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hooks\n  method: post\n  operationId: subscribeHook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/hooks/{id}\n  method: delete\n  operationId: unsubscribeHook\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/events\n  method: get\n  operationId: recentEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/photoproof-io/agentic-access/photoproof-io-agentic-access.yml
summary_line: 28 operations · 14 acting · 1 human-in-the-loop
tags:
- Company
- Photography
- Photo Proofing
- Client Galleries
- MCP
- OAuth
- Webhook
- Software-as-a-Service
---
