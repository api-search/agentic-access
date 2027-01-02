---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 19
api_specs:
- filename: lenseo-io-account-api-openapi.yml
  format: yaml
  label: LenSEO Account API
  slug: lenseo-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-account-api-openapi.yml
- filename: lenseo-io-locations-api-openapi.yml
  format: yaml
  label: LenSEO Locations API
  slug: lenseo-io-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-locations-api-openapi.yml
- filename: lenseo-io-plan-api-openapi.yml
  format: yaml
  label: LenSEO Plan API
  slug: lenseo-io-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-plan-api-openapi.yml
- filename: lenseo-io-reports-api-openapi.yml
  format: yaml
  label: LenSEO Reports API
  slug: lenseo-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-reports-api-openapi.yml
- filename: lenseo-io-scans-api-openapi.yml
  format: yaml
  label: LenSEO Scans API
  slug: lenseo-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-scans-api-openapi.yml
- filename: lenseo-io-webhooks-api-openapi.yml
  format: yaml
  label: LenSEO Webhooks API
  slug: lenseo-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-webhooks-api-openapi.yml
consequence_counts:
  read: 19
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LenSEO Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'LenSEO exposes 23 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LenSEO
provider_slug: lenseo-io
slug: lenseo-io-agentic-access
source_filename: lenseo-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/lenseo-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 19\n    acting: 4\n  by_consequence:\n    read: 19\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/v1/me\n  method: get\n  operationId: me_api_public_v1_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/businesses\n  method: get\n  operationId: businesses_api_public_v1_businesses_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/public/v1/locations\n  method: get\n  operationId: locations_api_public_v1_locations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/locations/{location_id}\n  method: get\n  operationId: location_api_public_v1_locations__location_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/locations/{location_id}/scans\n  method: get\n  operationId: scan_history_api_public_v1_locations__location_id__scans_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/locations/{location_id}/scans\n  method: post\n  operationId: start_scan_api_public_v1_locations__location_id__scans_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/locations/{location_id}/scans/latest\n  method: get\n  operationId: latest_scan_api_public_v1_locations__location_id__scans_latest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/locations/{location_id}/scan-price\n  method: get\n  operationId: scan_price_api_public_v1_locations__location_id__scan_price_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/scans\n  method: get\n  operationId: recent_scans_api_public_v1_scans_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/scans/{scan_id}\n  method: get\n  operationId: scan_api_public_v1_scans__scan_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/scans/{scan_id}/map\n  method: get\n  operationId: scan_map_api_public_v1_scans__scan_id__map_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/scans/{scan_id}/competitors\n  method: get\n  operationId: scan_competitors_api_public_v1_scans__scan_id__competitors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/locations/{location_id}/plan\n  method: get\n  operationId: plan_api_public_v1_locations__location_id__plan_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/locations/{location_id}/ai-visibility\n  method: get\n  operationId: ai_visibility_api_public_v1_locations__location_id__ai_visibility_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/locations/{location_id}/reports\n  method: get\n  operationId: reports_api_public_v1_locations__location_id__reports_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/locations/{location_id}/reports\n  method: post\n  operationId: make_report_api_public_v1_locations__location_id__reports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/reports\n  method: get\n  operationId: recent_reports_api_public_v1_reports_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/reports/{report_id}\n  method: get\n  operationId: report_api_public_v1_reports__report_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/files/reports/{token}\n  method: get\n  operationId: report_pdf_api_public_v1_files_reports__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/locations/{location_id}/share-links\n\
  \  method: get\n  operationId: share_links_api_public_v1_locations__location_id__share_links_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/webhooks\n  method: get\n  operationId: webhooks_api_public_v1_webhooks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/webhooks\n  method: post\n  operationId: subscribe_api_public_v1_webhooks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/webhooks/{subscription_id}\n  method: delete\n  operationId: unsubscribe_api_public_v1_webhooks__subscription_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/lenseo-io/agentic-access/lenseo-io-agentic-access.yml
summary_line: 23 operations · 4 acting
tags:
- Company
- Local SEO
- Google Maps
- Rank Tracking
- SEO
- AI Visibility
- Marketing
- MCP
---
