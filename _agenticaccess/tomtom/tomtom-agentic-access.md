---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 34
api_specs:
- filename: tomtom-additional-data-api-openapi.yml
  format: yaml
  label: TomTom Additional Data API
  slug: tomtom-additional-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-additional-data-api-openapi.yml
- filename: tomtom-batch-routing-api-openapi.yml
  format: yaml
  label: TomTom Batch Routing API
  slug: tomtom-batch-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-batch-routing-api-openapi.yml
- filename: tomtom-copyrights-api-openapi.yml
  format: yaml
  label: TomTom Copyrights API
  slug: tomtom-copyrights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-copyrights-api-openapi.yml
- filename: tomtom-filters-api-openapi.yml
  format: yaml
  label: TomTom Filters API
  slug: tomtom-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-filters-api-openapi.yml
- filename: tomtom-geocoding-api-openapi.yml
  format: yaml
  label: TomTom Geocoding API
  slug: tomtom-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-geocoding-api-openapi.yml
- filename: tomtom-raster-api-openapi.yml
  format: yaml
  label: TomTom Raster API
  slug: tomtom-raster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-raster-api-openapi.yml
- filename: tomtom-reachable-range-api-openapi.yml
  format: yaml
  label: TomTom Reachable Range API
  slug: tomtom-reachable-range-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-reachable-range-api-openapi.yml
- filename: tomtom-reverse-geocoding-api-openapi.yml
  format: yaml
  label: TomTom Reverse Geocoding API
  slug: tomtom-reverse-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-reverse-geocoding-api-openapi.yml
- filename: tomtom-routing-api-openapi.yml
  format: yaml
  label: TomTom Routing API
  slug: tomtom-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-routing-api-openapi.yml
- filename: tomtom-search-api-openapi.yml
  format: yaml
  label: TomTom Search API
  slug: tomtom-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-search-api-openapi.yml
- filename: tomtom-traffic-flow-api-openapi.yml
  format: yaml
  label: TomTom Traffic Flow API
  slug: tomtom-traffic-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-traffic-flow-api-openapi.yml
- filename: tomtom-traffic-incidents-api-openapi.yml
  format: yaml
  label: TomTom Traffic Incidents API
  slug: tomtom-traffic-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-traffic-incidents-api-openapi.yml
- filename: tomtom-traffic-tiles-api-openapi.yml
  format: yaml
  label: TomTom Traffic Tiles API
  slug: tomtom-traffic-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-traffic-tiles-api-openapi.yml
- filename: tomtom-vector-api-openapi.yml
  format: yaml
  label: TomTom Vector API
  slug: tomtom-vector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-vector-api-openapi.yml
- filename: tomtom-wms-wmts-api-openapi.yml
  format: yaml
  label: TomTom WMS / WMTS API
  slug: tomtom-wms-wmts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-wms-wmts-api-openapi.yml
consequence_counts:
  read: 34
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TomTom Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 39
overview: 'TomTom exposes 39 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TomTom
provider_slug: tomtom
slug: tomtom-agentic-access
source_filename: tomtom-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/tomtom-additional-data-api-openapi.yml, openapi/tomtom-batch-routing-api-openapi.yml,\n  openapi/tomtom-copyrights-api-openapi.yml, openapi/tomtom-filters-api-openapi.yml, openapi/tomtom-geocoding-api-openapi.yml,\n  openapi/tomtom-raster-api-openapi.yml, openapi/tomtom-reachable-range-api-openapi.yml, openapi/tomtom-reverse-geocoding-api-openapi.yml,\n  openapi/tomtom-routing-api-openapi.yml, openapi/tomtom-search-api-openapi.yml, openapi/tomtom-traffic-flow-api-openapi.yml,\n  openapi/tomtom-traffic-incidents-api-openapi.yml, openapi/tomtom-traffic-tiles-api-openapi.yml,\n  openapi/tomtom-vector-api-openapi.yml, openapi/tomtom-wms-wmts-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n\
  \  operations: 39\n  by_action_class:\n    connected: 34\n    acting: 5\n  by_consequence:\n    read: 34\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /search/{versionNumber}/additionalData.{ext}\n  method: get\n  operationId: getSearchByVersionNumberAdditionalData{ext}\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routing/{versionNumber}/batch/{contentType}\n  method: post\n  operationId: submitBatchRouting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /map/{versionNumber}/copyrights.{format}\n  method: get\n  operationId: getMapByVersionNumberCopyrights{format}\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /map/{versionNumber}/copyrights/caption.{format}\n  method: get\n  operationId: getMapByVersionNumberCopyrightsCaption{format}\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /map/{versionNumber}/copyrights/{minLon}/{minLat}/{maxLon}/{maxLat}.{format}\n  method: get\n  operationId: getMapByVersionNumberCopyrightsByMinLonByMinLatByMaxLonByMaxLat}{format\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /map/{versionNumber}/copyrights/{zoom}/{X}/{Y}.{format}\n  method: get\n  operationId: getMapByVersionNumberCopyrightsByZoomByXByY}{format\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /search/{versionNumber}/geometryFilter.{ext}\n  method: get\n  operationId: getSearchByVersionNumberGeometryFilter{ext}\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/{versionNumber}/geometryFilter.{ext}\n  method: post\n  operationId: postSearchByVersionNumberGeometryFilter{ext}\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search/{versionNumber}/routedFilter/{position}/{heading}.{ext}\n  method: get\n  operationId: getSearchByVersionNumberRoutedFilterByPositionByHeading}{ext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/{versionNumber}/routedFilter/{position}/{heading}.{ext}\n\
  \  method: post\n  operationId: postSearchByVersionNumberRoutedFilterByPositionByHeading}{ext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search/{versionNumber}/geocode/{query}.{ext}\n  method: get\n  operationId: getSearchByVersionNumberGeocodeByQuery}{ext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/{versionNumber}/structuredGeocode.{ext}\n  method: get\n  operationId: getSearchByVersionNumberStructuredGeocode{ext}\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /map/{versionNumber}/staticimage\n  method: get\n  operationId:\
  \ getMapByVersionNumberStaticimage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /map/{versionNumber}/tile/{layer}/{style}/{zoom}/{X}/{Y}.{format}\n  method: get\n  operationId: getMapByVersionNumberTileByLayerByStyleByZoomByXByY}{format\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routing/{versionNumber}/calculateReachableRange/{origin}/{contentType}\n  method: get\n  operationId: calculateReachableRange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/{versionNumber}/reverseGeocode/crossStreet/{position}.{ext}\n  method: get\n  operationId: getSearchByVersionNumberReverseGeocodeCrossStreetByPosition}{ext\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/{versionNumber}/reverseGeocode/{position}.{ext}\n  method: get\n  operationId: getSearchByVersionNumberReverseGeocodeByPosition}{ext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routing/{versionNumber}/calculateRoute/{locations}/{contentType}\n  method: get\n  operationId: calculateRoute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routing/{versionNumber}/calculateRoute/{locations}/{contentType}\n  method: post\n  operationId: calculateRoutePost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/{versionNumber}/cS/{category}.{ext}\n  method: get\n\
  \  operationId: getSearchByVersionNumberCSByCategory}{ext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/{versionNumber}/categorySearch/{query}.{ext}\n  method: get\n  operationId: getSearchByVersionNumberCategorySearchByQuery}{ext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/{versionNumber}/geometrySearch/{query}.{ext}\n  method: get\n  operationId: getSearchByVersionNumberGeometrySearchByQuery}{ext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/{versionNumber}/geometrySearch/{query}.{ext}\n  method: post\n  operationId: postSearchByVersionNumberGeometrySearchByQuery}{ext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search/{versionNumber}/nearbySearch/.{ext}\n  method: get\n  operationId: getSearchByVersionNumberNearbySearch{ext}\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/{versionNumber}/poiSearch/{query}.{ext}\n  method: get\n  operationId: getSearchByVersionNumberPoiSearchByQuery}{ext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/{versionNumber}/routedSearch/{query}/{position}/{heading}.{ext}\n  method: get\n  operationId: getSearchByVersionNumberRoutedSearchByQueryByPositionByHeading}{ext\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/{versionNumber}/s/{query}.{ext}\n  method: get\n  operationId: getSearchByVersionNumberSByQuery}{ext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/{versionNumber}/search/{query}.{ext}\n  method: get\n  operationId: getSearchByVersionNumberSearchByQuery}{ext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/{versionNumber}/searchAlongRoute/{query}.{ext}\n  method: post\n  operationId: postSearchByVersionNumberSearchAlongRouteByQuery}{ext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /traffic/services/{versionNumber}/flowSegmentData/{style}/{zoom}/json\n  method: get\n  operationId: getFlowSegmentData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /traffic/services/{versionNumber}/incidentDetails\n  method: get\n  operationId: getIncidentDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /traffic/services/{versionNumber}/incidentViewport/{boundingBox}/{overview}/{copyright}/{zoom}/{format}\n  method: get\n  operationId: getIncidentViewport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /traffic/services/{versionNumber}/incidentTile/{style}/{zoom}/{x}/{y}.{format}\n  method: get\n  operationId:\
  \ getRasterIncidentTile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /traffic/map/{versionNumber}/tile/flow/{style}/{zoom}/{x}/{y}.{format}\n  method: get\n  operationId: getRasterFlowTile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /traffic/map/{versionNumber}/tile/flow/{zoom}/{x}/{y}.pbf\n  method: get\n  operationId: getVectorFlowTile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /map/{versionNumber}/tile/{layer}/{style}/{zoom}/{X}/{Y}.pbf\n  method: get\n  operationId: getMapByVersionNumberTileByLayerByStyleByZoomByX{Y}Pbf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /map/{versionNumber}/wms/\n  method: get\n  operationId: GetMap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /map/{versionNumber}/wms//\n  method: get\n  operationId: GetCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /map/{versionNumber}/wmts/{key}/{wmtsVersion}/WMTSCapabilities.xml\n  method: get\n  operationId: getMapByVersionNumberWmtsByKeyByWmtsVersionWMTSCapabilitiesXml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tomtom/agentic-access/tomtom-agentic-access.yml
summary_line: 39 operations · 5 acting
tags:
- Maps
- Traffic
- Transportation
- Navigation
- Location
- Geospatial
- Routing
- Geocoding
- Mobility
---
