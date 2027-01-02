---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 45
api_specs:
- filename: mapscale-io-addresses-api-openapi.yml
  format: yaml
  label: MapScale Addresses API
  slug: mapscale-io-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-addresses-api-openapi.yml
- filename: mapscale-io-analysis-api-openapi.yml
  format: yaml
  label: MapScale Analysis API
  slug: mapscale-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-analysis-api-openapi.yml
- filename: mapscale-io-assets-api-openapi.yml
  format: yaml
  label: MapScale Assets API
  slug: mapscale-io-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-assets-api-openapi.yml
- filename: mapscale-io-assistant-api-openapi.yml
  format: yaml
  label: MapScale Assistant API
  slug: mapscale-io-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-assistant-api-openapi.yml
- filename: mapscale-io-catalog-api-openapi.yml
  format: yaml
  label: MapScale Catalog API
  slug: mapscale-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-catalog-api-openapi.yml
- filename: mapscale-io-datasets-api-openapi.yml
  format: yaml
  label: MapScale Datasets API
  slug: mapscale-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-datasets-api-openapi.yml
- filename: mapscale-io-environmental-api-openapi.yml
  format: yaml
  label: MapScale Environmental API
  slug: mapscale-io-environmental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-environmental-api-openapi.yml
- filename: mapscale-io-fonts-api-openapi.yml
  format: yaml
  label: MapScale Fonts API
  slug: mapscale-io-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-fonts-api-openapi.yml
- filename: mapscale-io-geocode-api-openapi.yml
  format: yaml
  label: MapScale Geocode API
  slug: mapscale-io-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-geocode-api-openapi.yml
- filename: mapscale-io-growth-api-openapi.yml
  format: yaml
  label: MapScale Growth API
  slug: mapscale-io-growth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-growth-api-openapi.yml
- filename: mapscale-io-health-api-openapi.yml
  format: yaml
  label: MapScale Health API
  slug: mapscale-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-health-api-openapi.yml
- filename: mapscale-io-newsroom-api-openapi.yml
  format: yaml
  label: MapScale Newsroom API
  slug: mapscale-io-newsroom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-newsroom-api-openapi.yml
- filename: mapscale-io-places-api-openapi.yml
  format: yaml
  label: MapScale Places API
  slug: mapscale-io-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-places-api-openapi.yml
- filename: mapscale-io-public-atlas-api-openapi.yml
  format: yaml
  label: MapScale Public Atlas API
  slug: mapscale-io-public-atlas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-public-atlas-api-openapi.yml
- filename: mapscale-io-routing-api-openapi.yml
  format: yaml
  label: MapScale Routing API
  slug: mapscale-io-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-routing-api-openapi.yml
- filename: mapscale-io-saved-styles-api-openapi.yml
  format: yaml
  label: MapScale Saved Styles API
  slug: mapscale-io-saved-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-saved-styles-api-openapi.yml
- filename: mapscale-io-sprites-api-openapi.yml
  format: yaml
  label: MapScale Sprites API
  slug: mapscale-io-sprites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-sprites-api-openapi.yml
- filename: mapscale-io-static-api-openapi.yml
  format: yaml
  label: MapScale Static API
  slug: mapscale-io-static-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-static-api-openapi.yml
- filename: mapscale-io-styles-api-openapi.yml
  format: yaml
  label: MapScale Styles API
  slug: mapscale-io-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-styles-api-openapi.yml
- filename: mapscale-io-tiles-api-openapi.yml
  format: yaml
  label: MapScale Tiles API
  slug: mapscale-io-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-tiles-api-openapi.yml
consequence_counts:
  read: 45
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MapScale Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 71
overview: 'MapScale exposes 71 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 45 read and 26 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MapScale
provider_slug: mapscale-io
slug: mapscale-io-agentic-access
source_filename: mapscale-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/mapscale-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 71\n  by_action_class:\n    connected: 45\n    acting: 26\n  by_consequence:\n    read: 45\n    write: 26\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/health\n  method: get\n  operationId: system.health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: system.status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/atlas/catalog\n  method:\
  \ get\n  operationId: atlas.catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/atlas/provinces/metrics\n  method: get\n  operationId: atlas.provinceMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/atlas/traffic-incidents\n  method: get\n  operationId: atlas.trafficIncidents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/atlas/snapshot\n  method: get\n  operationId: atlas.snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/atlas/layers/{layerId}\n  method: get\n  operationId: atlas.layer\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/atlas/intelligence\n  method: get\n  operationId: atlas.intelligence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/atlas/cameras\n  method: get\n  operationId: atlas.cameras\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/atlas/cameras/{cameraId}/snapshot\n  method: get\n  operationId: atlas.cameraSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/atlas/egat/cameras/{damId}/{position}/snapshot\n  method: get\n  operationId: atlas.egatCameraSnapshot\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/atlas/air-quality/history\n  method: get\n  operationId: atlas.airQualityHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/atlas/projects/{projectId}/site\n  method: get\n  operationId: atlas.projectSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/atlas/bus-stops/{stopId}\n  method: get\n  operationId: atlas.busStopDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/atlas/forecast\n  method: get\n  operationId: atlas.forecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contact\n  method: post\n  operationId: growth.contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contact/{leadId}/status\n  method: get\n  operationId: growth.contactDeliveryStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contact/leads\n  method: get\n  operationId: growth.contactLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crm/accounts\n  method: get\n  operationId: growth.crmAccounts\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trial-key\n  method: post\n  operationId: growth.trialKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analytics/pageview\n  method: post\n  operationId: growth.pageview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/3d/client-errors\n  method: post\n  operationId: growth.clientErrors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/public/newsroom/maps\n  method: post\n  operationId: newsroom.createMap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/public/newsroom/maps/{id}\n  method: get\n  operationId: newsroom.getMap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/route\n  method: get\n  operationId: routing.routeGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/route\n  method:\
  \ post\n  operationId: routing.routePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/matrix\n  method: post\n  operationId: routing.matrix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/isochrone\n  method: get\n  operationId: routing.isochrone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/environmental/admin-area-metrics/batch\n  method: post\n  operationId: environmental.adminAreaMetricsBatch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/environmental/waterways\n  method: get\n  operationId: environmental.waterways\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/environmental/flood/exposure/classify\n  method: post\n  operationId: environmental.classifyFloodExposure\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/environmental/terrain/elevation/batch\n  method: post\n  operationId: environmental.elevationBatch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/environmental/sources\n  method: get\n  operationId: environmental.sourceInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geocode\n  method: get\n  operationId: geocoding.geocode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reverse\n  method: get\n  operationId: geocoding.reverse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/autocomplete\n  method: get\n  operationId:\
  \ geocoding.autocomplete\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/place/{id}\n  method: get\n  operationId: geocoding.place\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin-areas/reverse\n  method: get\n  operationId: geocoding.adminAreasReverse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/addresses/parse\n  method: post\n  operationId: addresses.parse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/addresses/parse/batch\n\
  \  method: post\n  operationId: addresses.parseBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/places/search\n  method: get\n  operationId: places.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/places/nearby\n  method: get\n  operationId: places.nearby\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/places/by-slug/{slug}\n  method: get\n  operationId: places.bySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/places/selections\n  method: post\n  operationId: placeSelections.recordSelection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/records\n  method: post\n  operationId: assetRecords.assetRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /styles/v1/{styleId}\n  method: get\n  operationId: assets.style\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fonts/v1/{fontstack}/{rangeFile}\n  method:\
  \ get\n  operationId: assets.font\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sprites/v1/{styleId}/{filename}\n  method: get\n  operationId: assets.sprite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tiles/v1/{tileset}/{z}/{x}/{yFile}\n  method: get\n  operationId: assets.tile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tiles/v1/terrain/{z}/{x}/{yFile}\n  method: get\n  operationId: assets.terrainTile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tiles/v1/terrain.json\n  method: get\n  operationId: assets.terrainTileJson\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/static/{lonLatZoom}/{sizeFile}\n  method: get\n  operationId: assets.staticMap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets\n  method: post\n  operationId: datasets.createDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datasets\n  method: get\n  operationId: datasets.listDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{id}\n  method: get\n  operationId: datasets.getDataset\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{id}\n  method: patch\n  operationId: datasets.updateDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datasets/{id}\n  method: delete\n  operationId: datasets.deleteDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datasets/{id}/preview\n  method: get\n  operationId: datasets.getDatasetPreview\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/styles\n  method: post\n  operationId: saved-styles.createStyle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/styles\n  method: get\n  operationId: saved-styles.listStyles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/styles/{id}\n  method: get\n  operationId: saved-styles.getStyle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/styles/{id}\n  method: patch\n  operationId: saved-styles.updateStyle\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/styles/{id}\n  method: delete\n  operationId: saved-styles.deleteStyle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/catalog\n  method: get\n  operationId: catalog.listCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/{layerId}\n  method: get\n  operationId: catalog.getCatalogLayer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analysis/buffer\n  method: post\n  operationId: analysis.analysisBuffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analysis/aggregate\n  method: post\n  operationId: analysis.analysisAggregate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analysis/nearest\n  method: post\n  operationId: analysis.analysisNearest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analysis/intersect\n  method: post\n  operationId: analysis.analysisIntersect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assistant/plan\n  method: post\n  operationId: assistant.assistantPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assistant/demo-plan\n  method: post\n  operationId: assistantDemo.assistantDemoPlan\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/mapscale-io/agentic-access/mapscale-io-agentic-access.yml
summary_line: 71 operations · 26 acting
tags:
- Company
- Maps
- Geocoding
- Routing
- Geospatial
- Thailand
- Location Data
- Vector Tiles
- MCP
---
