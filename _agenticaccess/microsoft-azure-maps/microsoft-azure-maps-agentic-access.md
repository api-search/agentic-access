---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 52
api_specs:
- filename: microsoft-azure-maps-search-api-openapi.yml
  format: yaml
  label: Azure Maps Search API
  slug: microsoft-azure-maps-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-search-api-openapi.yml
- filename: microsoft-azure-maps-geocode-api-openapi.yml
  format: yaml
  label: Azure Maps Geocode API
  slug: microsoft-azure-maps-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-geocode-api-openapi.yml
- filename: microsoft-azure-maps-geocode-autocomplete-api-openapi.yml
  format: yaml
  label: Azure Maps Geocode:autocomplete API
  slug: microsoft-azure-maps-geocode-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-geocode-autocomplete-api-openapi.yml
- filename: microsoft-azure-maps-geocode-batch-api-openapi.yml
  format: yaml
  label: Azure Maps Geocode:batch API
  slug: microsoft-azure-maps-geocode-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-geocode-batch-api-openapi.yml
- filename: microsoft-azure-maps-geolocation-api-openapi.yml
  format: yaml
  label: Azure Maps Geolocation API
  slug: microsoft-azure-maps-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-geolocation-api-openapi.yml
- filename: microsoft-azure-maps-map-api-openapi.yml
  format: yaml
  label: Azure Maps Map API
  slug: microsoft-azure-maps-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-map-api-openapi.yml
- filename: microsoft-azure-maps-reversegeocode-api-openapi.yml
  format: yaml
  label: Azure Maps Reverse Geocode API
  slug: microsoft-azure-maps-reversegeocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-reversegeocode-api-openapi.yml
- filename: microsoft-azure-maps-reversegeocode-batch-api-openapi.yml
  format: yaml
  label: Azure Maps Reverse Geocode:batch API
  slug: microsoft-azure-maps-reversegeocode-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-reversegeocode-batch-api-openapi.yml
- filename: microsoft-azure-maps-route-api-openapi.yml
  format: yaml
  label: Azure Maps Route API
  slug: microsoft-azure-maps-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-route-api-openapi.yml
- filename: microsoft-azure-maps-timezone-api-openapi.yml
  format: yaml
  label: Azure Maps Timezone API
  slug: microsoft-azure-maps-timezone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-timezone-api-openapi.yml
- filename: microsoft-azure-maps-traffic-api-openapi.yml
  format: yaml
  label: Azure Maps Traffic API
  slug: microsoft-azure-maps-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-traffic-api-openapi.yml
- filename: microsoft-azure-maps-weather-api-openapi.yml
  format: yaml
  label: Azure Maps Weather API
  slug: microsoft-azure-maps-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-weather-api-openapi.yml
- filename: microsoft-azure-maps-accounts-api-openapi.yml
  format: yaml
  label: Azure Maps Accounts API
  slug: microsoft-azure-maps-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-accounts-api-openapi.yml
- filename: microsoft-azure-maps-creators-api-openapi.yml
  format: yaml
  label: Azure Maps Creators API
  slug: microsoft-azure-maps-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-creators-api-openapi.yml
- filename: microsoft-azure-maps-operations-api-openapi.yml
  format: yaml
  label: Azure Maps Operations API
  slug: microsoft-azure-maps-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-operations-api-openapi.yml
consequence_counts:
  physical: 1
  read: 52
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Azure Maps Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /route/directions:batch
operation_count: 69
overview: 'Azure Maps exposes 69 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 52 read, 16 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Azure Maps
provider_slug: microsoft-azure-maps
slug: microsoft-azure-maps-agentic-access
source_filename: microsoft-azure-maps-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/microsoft-azure-maps-accounts-api-openapi.yml, openapi/microsoft-azure-maps-creators-api-openapi.yml,\n  openapi/microsoft-azure-maps-geocode-api-openapi.yml, openapi/microsoft-azure-maps-geocode-autocomplete-api-openapi.yml,\n  openapi/microsoft-azure-maps-geocode-batch-api-openapi.yml, openapi/microsoft-azure-maps-geocoding-api-openapi.yml,\n  openapi/microsoft-azure-maps-geolocation-api-openapi.yml, openapi/microsoft-azure-maps-map-api-openapi.yml,\n  openapi/microsoft-azure-maps-operations-api-openapi.yml, openapi/microsoft-azure-maps-reversegeocode-api-openapi.yml,\n  openapi/microsoft-azure-maps-reversegeocode-batch-api-openapi.yml, openapi/microsoft-azure-maps-route-api-openapi.yml,\n  openapi/microsoft-azure-maps-search-api-openapi.yml, openapi/microsoft-azure-maps-timezone-api-openapi.yml,\n  openapi/microsoft-azure-maps-traffic-api-openapi.yml, openapi/microsoft-azure-maps-weather-api-openapi.yml\ndescription:\
  \ Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 69\n  by_action_class:\n    acting: 17\n    connected: 52\n  by_consequence:\n    write: 16\n    read: 52\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Maps/accounts/{accountName}\n  method: put\n  operationId: Accounts_CreateOrUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Maps/accounts/{accountName}\n\
  \  method: patch\n  operationId: Accounts_Update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Maps/accounts/{accountName}\n  method: delete\n  operationId: Accounts_Delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Maps/accounts/{accountName}\n  method: get\n  operationId:\
  \ Accounts_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Maps/accounts\n  method: get\n  operationId: Accounts_ListByResourceGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/providers/Microsoft.Maps/accounts\n  method: get\n  operationId: Accounts_ListBySubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Maps/accounts/{accountName}/listSas\n\
  \  method: post\n  operationId: Accounts_ListSas\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Maps/accounts/{accountName}/listKeys\n  method: post\n  operationId: Accounts_ListKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Maps/accounts/{accountName}/regenerateKey\n\
  \  method: post\n  operationId: Accounts_RegenerateKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Maps/accounts/{accountName}/creators\n  method: get\n  operationId: Creators_ListByAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Maps/accounts/{accountName}/creators/{creatorName}\n  method: put\n  operationId: Creators_CreateOrUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Maps/accounts/{accountName}/creators/{creatorName}\n  method: patch\n  operationId: Creators_Update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Maps/accounts/{accountName}/creators/{creatorName}\n  method: delete\n  operationId: Creators_Delete\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Maps/accounts/{accountName}/creators/{creatorName}\n  method: get\n  operationId: Creators_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /geocode\n  method: get\n  operationId: Search_GetGeocoding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /geocode:autocomplete\n  method: get\n  operationId: Search_GetGeocodeAutocomplete\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /geocode:batch\n  method: post\n  operationId: Search_GetGeocodingBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /search/address/{format}\n  method: get\n  operationId: searchAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /search/address/reverse/{format}\n  method: get\n  operationId: reverseGeocode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    -\
  \ user_impersonation\n- path: /geolocation/ip/{format}\n  method: get\n  operationId: Geolocation_GetIPToLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /map/attribution\n  method: get\n  operationId: Render_GetMapAttribution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /map/copyright/bounding/{format}\n  method: get\n  operationId: Render_GetCopyrightFromBoundingBox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /map/copyright/caption/{format}\n  method: get\n  operationId: Render_GetCopyrightCaption\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /map/copyright/tile/{format}\n  method: get\n  operationId: Render_GetCopyrightForTile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /map/copyright/world/{format}\n  method: get\n  operationId: Render_GetCopyrightForWorld\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /map/statetile\n  method: get\n  operationId: Render_GetMapStateTile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /map/static\n  method: get\n  operationId: Render_GetMapStaticImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /map/tile\n  method: get\n  operationId: Render_GetMapTile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /map/tileset\n  method: get\n  operationId: Render_GetMapTileset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /providers/Microsoft.Maps/operations\n  method: get\n  operationId: Maps_ListOperations\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/providers/Microsoft.Maps/operations\n  method: get\n  operationId: Maps_ListSubscriptionOperations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /reverseGeocode\n  method: get\n  operationId: Search_GetReverseGeocoding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /reverseGeocode:batch\n  method: post\n  operationId: Search_GetReverseGeocodingBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /route/directions\n  method: post\n  operationId: Route_PostRouteDirections\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /route/directions:batch\n  method: post\n  operationId: Route_PostRouteDirectionsBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - https://atlas.microsoft.com/.default\n- path:\
  \ /route/matrix\n  method: post\n  operationId: Route_PostRouteMatrix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /route/matrix:async\n  method: post\n  operationId: Route_PostRouteMatrixAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /route/operations/{id}\n  method: get\n  operationId: Route_GetRouteOperationsStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /route/operations/{id}/result\n  method: get\n  operationId: Route_GetRouteOperationsResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /route/range\n  method: post\n  operationId: Route_PostRouteRange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /route/range:batch\n  method: post\n  operationId: Route_PostRouteRangeBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /route/snapToRoads\n  method: post\n  operationId: Route_PostSnapToRoads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /route/snapToRoads:batch\n  method: post\n  operationId: Route_PostSnapToRoadsBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /search/polygon\n  method: get\n  operationId: Search_GetPolygon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /timezone/byCoordinates/{format}\n  method: get\n  operationId: Timezone_GetTimezoneByCoordinates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /timezone/byId/{format}\n  method: get\n  operationId: Timezone_GetTimezoneByID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /timezone/enumIana/{format}\n  method:\
  \ get\n  operationId: Timezone_GetTimezoneEnumIANA\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /timezone/enumWindows/{format}\n  method: get\n  operationId: Timezone_GetTimezoneEnumWindows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /timezone/ianaVersion/{format}\n  method: get\n  operationId: Timezone_GetTimezoneIANAVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /timezone/windowsToIana/{format}\n  method: get\n  operationId: Timezone_GetTimezoneWindowsToIANA\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /traffic/incident\n  method: get\n  operationId: Traffic_GetTrafficIncident\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /weather/airQuality/current/{format}\n  method: get\n  operationId: Weather_GetCurrentAirQuality\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /weather/airQuality/forecasts/daily/{format}\n  method: get\n  operationId: Weather_GetAirQualityDailyForecasts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /weather/airQuality/forecasts/hourly/{format}\n  method: get\n  operationId: Weather_GetAirQualityHourlyForecasts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /weather/currentConditions/{format}\n  method: get\n  operationId: Weather_GetCurrentConditions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /weather/forecast/daily/{format}\n  method: get\n  operationId: Weather_GetDailyForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n\
  - path: /weather/forecast/hourly/{format}\n  method: get\n  operationId: Weather_GetHourlyForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /weather/forecast/minute/{format}\n  method: get\n  operationId: Weather_GetMinuteForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /weather/forecast/quarterDay/{format}\n  method: get\n  operationId: Weather_GetQuarterDayForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /weather/historical/actuals/daily/{format}\n  method: get\n  operationId: Weather_GetDailyHistoricalActuals\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /weather/historical/normals/daily/{format}\n  method: get\n  operationId: Weather_GetDailyHistoricalNormals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /weather/historical/records/daily/{format}\n  method: get\n  operationId: Weather_GetDailyHistoricalRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /weather/indices/daily/{format}\n  method: get\n  operationId: Weather_GetDailyIndices\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /weather/route/{format}\n  method: get\n  operationId: Weather_GetWeatherAlongRoute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /weather/severe/alerts/{format}\n  method: get\n  operationId: Weather_GetSevereWeatherAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /weather/tropical/storms/{format}\n  method: get\n  operationId: Weather_GetTropicalStormSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n\
  \    - https://atlas.microsoft.com/.default\n- path: /weather/tropical/storms/active/{format}\n  method: get\n  operationId: Weather_GetTropicalStormActive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /weather/tropical/storms/forecasts/{format}\n  method: get\n  operationId: Weather_GetTropicalStormForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n- path: /weather/tropical/storms/locations/{format}\n  method: get\n  operationId: Weather_GetTropicalStormLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - https://atlas.microsoft.com/.default\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-maps/agentic-access/microsoft-azure-maps-agentic-access.yml
summary_line: 69 operations · 17 acting
tags:
- Geocoding
- Geospatial
- Location
- Maps
- Mobility
- Routing
- Traffic
- Weather
---
