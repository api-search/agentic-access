---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 44
api_specs:
- filename: geometricsystems-io-canopy-crop-satellite-intelligence-api-openapi.yml
  format: yaml
  label: GeoMetric Systems Canopy, Crop & Satellite Intelligence API
  slug: geometricsystems-io-canopy-crop-satellite-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geometricsystems-io/openapi/geometricsystems-io-canopy-crop-satellite-intelligence-api-openapi.yml
- filename: geometricsystems-io-cryosphere-winter-risk-api-openapi.yml
  format: yaml
  label: GeoMetric Systems Cryosphere & Winter Risk API
  slug: geometricsystems-io-cryosphere-winter-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geometricsystems-io/openapi/geometricsystems-io-cryosphere-winter-risk-api-openapi.yml
- filename: geometricsystems-io-environmental-hazards-parametric-risk-api-openapi.yml
  format: yaml
  label: GeoMetric Systems Environmental Hazards & Parametric Risk API
  slug: geometricsystems-io-environmental-hazards-parametric-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geometricsystems-io/openapi/geometricsystems-io-environmental-hazards-parametric-risk-api-openapi.yml
- filename: geometricsystems-io-field-operations-dispatch-api-openapi.yml
  format: yaml
  label: GeoMetric Systems Field Operations & Dispatch API
  slug: geometricsystems-io-field-operations-dispatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geometricsystems-io/openapi/geometricsystems-io-field-operations-dispatch-api-openapi.yml
- filename: geometricsystems-io-precision-microclimate-terrain-api-openapi.yml
  format: yaml
  label: GeoMetric Systems Precision Microclimate & Terrain API
  slug: geometricsystems-io-precision-microclimate-terrain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geometricsystems-io/openapi/geometricsystems-io-precision-microclimate-terrain-api-openapi.yml
- filename: geometricsystems-io-site-intelligence-3d-lidar-structures-compliance-api-openapi.yml
  format: yaml
  label: GeoMetric Systems Site Intelligence (3D LiDAR, Structures & Compliance) API
  slug: geometricsystems-io-site-intelligence-3d-lidar-structures-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geometricsystems-io/openapi/geometricsystems-io-site-intelligence-3d-lidar-structures-compliance-api-openapi.yml
- filename: geometricsystems-io-soil-hydrology-api-openapi.yml
  format: yaml
  label: GeoMetric Systems Soil & Hydrology API
  slug: geometricsystems-io-soil-hydrology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geometricsystems-io/openapi/geometricsystems-io-soil-hydrology-api-openapi.yml
- filename: geometricsystems-io-system-account-api-openapi.yml
  format: yaml
  label: GeoMetric Systems System & Account API
  slug: geometricsystems-io-system-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geometricsystems-io/openapi/geometricsystems-io-system-account-api-openapi.yml
consequence_counts:
  read: 44
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GeoMetric Systems Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 45
overview: 'GeoMetric Systems exposes 45 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 44 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GeoMetric Systems
provider_slug: geometricsystems-io
slug: geometricsystems-io-agentic-access
source_filename: geometricsystems-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/geometricsystems-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 44\n    acting: 1\n  by_consequence:\n    read: 44\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/usage\n  method: get\n  operationId: getAccountUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/trafficability\n\
  \  method: post\n  operationId: getTrafficability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/spray-window\n  method: post\n  operationId: getSprayWindow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/harvest-window\n  method: post\n  operationId: getHarvestWindow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/site/structures-3d\n  method: post\n  operationId: getSiteStructures3D\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/site/buildability\n  method: post\n  operationId: getSiteBuildability\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/site/defensible-space\n  method: post\n  operationId: getSiteDefensibleSpace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/site/shadow-horizon\n  method: post\n  operationId: getSiteShadowHorizon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/site/wetland-compliance\n  method: post\n  operationId: getSiteWetlandCompliance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/site/wind-exposure\n  method: post\n  operationId: getSiteWindExposure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/site/micro-watershed\n  method: post\n  operationId: getSiteMicroWatershed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/site/landing-zone\n  method: post\n  operationId: getSiteLandingZone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/soil/hydraulics\n  method: post\n  operationId: getSoilHydraulics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/soil/moisture-profile\n  method: post\n  operationId: getSoilMoistureProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hydrology/water-balance\n\
  \  method: post\n  operationId: getWaterBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hydrology/precip-snow-archive\n  method: post\n  operationId: getPrecipSnowArchive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hydrology/streamflow-forecast\n  method: post\n  operationId: getStreamflowForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geology/mineral-lithology\n  method: post\n  operationId: getGeologyMineralLithology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/water/quality-recurrence\n  method: post\n  operationId: getWaterQualityRecurrence\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geology/ground-motion\n  method: post\n  operationId: getGroundMotion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geology/mining-prospect\n  method: post\n  operationId: getMiningProspect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cryosphere/snow-melt\n  method: post\n  operationId: getSnowMelt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cryosphere/frost-inversion\n  method: post\n  operationId: getFrostInversion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cryosphere/surface-water-ice-history\n  method: post\n  operationId: getSurfaceWaterIceHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/canopy/vigor\n  method: post\n  operationId: getCanopyVigor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/canopy/thermal-stress\n  method: post\n  operationId: getThermalStress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crop/landcover\n  method: post\n  operationId: getCropLandcover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/canopy/spectral-indices\n  method: post\n  operationId: getSpectralIndices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crop/eudr-deforestation\n  method: post\n  operationId: getEudrDeforestation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/canopy/radar-biomass-change\n  method: post\n  operationId: getRadarBiomassChange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/carbon/forest-biomass\n  method: post\n  operationId: getForestBiomass\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/land/built-impervious\n  method: post\n  operationId:\
  \ getBuiltImpervious\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/risk/verify-event\n  method: post\n  operationId: verifyEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/risk/alerts\n  method: post\n  operationId: getRiskAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/risk/flood-zone\n  method: post\n  operationId: getFloodZone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/risk/hail-history\n  method: post\n\
  \  operationId: getHailHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/risk/tornado-history\n  method: post\n  operationId: getTornadoHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/risk/wildfire-burn-history\n  method: post\n  operationId: getWildfireBurnHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/risk/earthquake-history\n  method: post\n  operationId: getEarthquakeHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/risk/lightning-history\n  method: post\n  operationId: getLightningHistory\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/microclimate/current\n  method: post\n  operationId: getCurrentMicroclimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/microclimate/forecast\n  method: post\n  operationId: getMicroclimateForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/terrain/profile\n  method: post\n  operationId: getTerrainProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/microclimate/air-quality\n  method: post\n  operationId: getAirQuality\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/geometricsystems-io/agentic-access/geometricsystems-io-agentic-access.yml
summary_line: 45 operations · 1 acting
tags:
- Company
- Geospatial
- Climate
- Weather
- Hydrology
- Agriculture
- Parametric Insurance
- Wildfire
- LiDAR
- MCP
---
