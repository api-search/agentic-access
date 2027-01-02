---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 16
api_specs:
- filename: tradlinxinc-embedded-mapview-api-openapi.yml
  format: yaml
  label: Tradlinx Embedded MapView API
  slug: tradlinxinc-embedded-mapview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-embedded-mapview-api-openapi.yml
- filename: tradlinxinc-port-congestion-api-api-openapi.yml
  format: yaml
  label: Tradlinx Port Congestion API
  slug: tradlinxinc-port-congestion-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-port-congestion-api-api-openapi.yml
- filename: tradlinxinc-references-api-openapi.yml
  format: yaml
  label: Tradlinx References API
  slug: tradlinxinc-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-references-api-openapi.yml
- filename: tradlinxinc-shipment-tracking-apis-api-openapi.yml
  format: yaml
  label: Tradlinx Shipment Tracking APIs API
  slug: tradlinxinc-shipment-tracking-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-shipment-tracking-apis-api-openapi.yml
- filename: tradlinxinc-supply-chain-issue-monitoring-api-api-openapi.yml
  format: yaml
  label: Tradlinx Supply Chain Issue Monitoring API
  slug: tradlinxinc-supply-chain-issue-monitoring-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-supply-chain-issue-monitoring-api-api-openapi.yml
- filename: tradlinxinc-vessel-tracking-api-api-openapi.yml
  format: yaml
  label: Tradlinx Vessel Tracking API
  slug: tradlinxinc-vessel-tracking-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-vessel-tracking-api-api-openapi.yml
- filename: tradlinxinc-webhook-api-openapi.yml
  format: yaml
  label: Tradlinx Webhook API
  slug: tradlinxinc-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-webhook-api-openapi.yml
consequence_counts:
  physical: 11
  read: 16
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tradlinx Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /partner-mapview/api/shipment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /partners/track/v2/cargo-tracks/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /partners/track/v2/cargo-tracks/tracking
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /partners/track/v3/cargo-tracks/manual-tracking
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /partners/track/v3/cargo-tracks/manual-tracking
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /partners/track/v3/cargo-tracks/share-link/{track_mst_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /partners/track/v3/cargo-tracks/{cargo_track_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /partners/track/v3/container-tracks
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /partners/track/v3/container-tracks/{track_mst_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /partners/track/v3/container-tracks/{track_mst_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /partners/track/v3/container-tracks/{track_mst_id}/re-enroll
operation_count: 36
overview: 'Tradlinx exposes 36 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 9 write, and 11 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tradlinx
provider_slug: tradlinxinc
slug: tradlinxinc-agentic-access
source_filename: tradlinxinc-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/tradlinxinc-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    acting: 20\n    connected: 16\n  by_consequence:\n    physical: 11\n    read: 16\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /partners/track/v2/cargo-tracks/tracking\n  method: post\n  operationId: bLTrackingRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/track/v3/cargo-tracks/query\n\
  \  method: get\n  operationId: retrieveBLTrackingDataByDateRange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/track/v3/cargo-tracks/details\n  method: get\n  operationId: retrieveBLTrackingDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/track/v3/cargo-tracks/{cargo_track_id}\n  method: put\n  operationId: bLTrackingUpdateRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/track/v2/cargo-tracks/cancel\n  method: post\n  operationId: bLTrackingCancellationRequest\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/track/v3/cargo-tracks/manual-tracking\n  method: post\n  operationId: manualBLTrackingRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/track/v3/cargo-tracks/manual-tracking\n  method: put\n  operationId: manualBLTrackingUpdateRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/track/v3/container-tracks\n  method: post\n  operationId: containerNoTrackingRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/track/v3/container-tracks\n  method: get\n  operationId: retrieveContainerNoTrackingDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/track/v3/container-tracks/{track_mst_id}/re-enroll\n  method: post\n\
  \  operationId: containerNoTrackingReRegistrationRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/track/v3/container-tracks/{track_mst_id}\n  method: patch\n  operationId: containerNoTrackingUpdateRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/track/v3/container-tracks/{track_mst_id}\n  method: delete\n  operationId: containerNoTrackingCancellationRequest\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/track/v3/dnd-monitoring\n  method: get\n  operationId: retrieveDDMonitoring\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/track/v3/cargo-tracks/details/ai-eta\n  method: get\n  operationId: retrieveBLTrackingDetailsAiEta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/track/v3/container-tracks/details/ai-eta\n  method: get\n  operationId: retrieveContainerNoTrackingDetailsAiEta\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/track/v3/cargo-tracks/share-link/{track_mst_id}\n  method: post\n  operationId: createOrExtendShareLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/track/v3/cargo-tracks/share-link\n  method: get\n  operationId: getShareLinksBulk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/track/v3/webhook/events\n  method: get\n  operationId: retrieveWebhookEventList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /partners/track/v3/webhook/events/{event_id}/log\n  method: get\n  operationId: retrieveWebhookEventLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/track/v3/webhook/events/{event_id}\n  method: post\n  operationId: resendWebhookEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/track/v3/vessel-tracks/search\n  method: get\n  operationId: vesselSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/track/v3/vessel-tracks/enroll\n  method: post\n  operationId: vesselTrackingRequest\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/track/v3/vessel-tracks\n  method: post\n  operationId: vesselTrackingBulkRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/track/v3/vessel-tracks\n  method: get\n  operationId: retrieveVesselTrackingList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/track/v3/vessel-tracks/{vessel_track_id}\n  method: get\n  operationId: retrieveVesselTrackingDetails\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/track/v3/vessel-tracks/{vessel_track_id}\n  method: patch\n  operationId: vesselTrackingUpdateRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/track/v3/vessel-tracks/{vessel_track_id}\n  method: delete\n  operationId: vesselTrackingCancellationRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/track/v3/vessel-tracks/{vessel_track_id}/auto-renewal\n\
  \  method: post\n  operationId: vesselTrackingAutoRenewalUpdateRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/auth/authenticate\n  method: post\n  operationId: issueJsonWebToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner-mapview/api/shipment\n  method: post\n  operationId: bLTrackingLoadEmbeddedMapviewFormPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner-mapview/api/container\n  method: post\n  operationId: containerTrackingLoadEmbeddedMapviewFormPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner-mapview/api/vessel\n  method: post\n  operationId: vesselTrackingLoadEmbeddedMapviewFormPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/track/v3/port-congestion\n  method: get\n  operationId: retrievePortCongestion\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/track/v3/supply-chain/categories\n  method: get\n  operationId: retrieveSupplyChainIssueCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/track/v3/supply-chain/articles\n  method: get\n  operationId: retrieveSupplyChainIssueArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/track/v3/credits/usage\n  method: get\n  operationId: retrieveCreditUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tradlinxinc/agentic-access/tradlinxinc-agentic-access.yml
summary_line: 36 operations · 20 acting
tags:
- Company
- Logistics
- Supply Chain
- Shipment Tracking
- Container Tracking
- Vessel Tracking
- Ocean Freight
- Port Congestion
---
