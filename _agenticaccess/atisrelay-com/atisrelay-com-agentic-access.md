---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 60
api_specs:
- filename: atisrelay-com-account-api-openapi.yml
  format: yaml
  label: ATIS Relay Account API
  slug: atisrelay-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-account-api-openapi.yml
- filename: atisrelay-com-aircraft-activity-api-openapi.yml
  format: yaml
  label: ATIS Relay Aircraft activity API
  slug: atisrelay-com-aircraft-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-aircraft-activity-api-openapi.yml
- filename: atisrelay-com-aircraft-registry-api-openapi.yml
  format: yaml
  label: ATIS Relay Aircraft registry API
  slug: atisrelay-com-aircraft-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-aircraft-registry-api-openapi.yml
- filename: atisrelay-com-airports-api-openapi.yml
  format: yaml
  label: ATIS Relay Airports API
  slug: atisrelay-com-airports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-airports-api-openapi.yml
- filename: atisrelay-com-app-api-openapi.yml
  format: yaml
  label: ATIS Relay App API
  slug: atisrelay-com-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-app-api-openapi.yml
- filename: atisrelay-com-atis-and-awos-api-openapi.yml
  format: yaml
  label: ATIS Relay ATIS and AWOS API
  slug: atisrelay-com-atis-and-awos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-atis-and-awos-api-openapi.yml
- filename: atisrelay-com-audio-api-openapi.yml
  format: yaml
  label: ATIS Relay Audio API
  slug: atisrelay-com-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-audio-api-openapi.yml
- filename: atisrelay-com-d-atis-api-openapi.yml
  format: yaml
  label: ATIS Relay D ATIS API
  slug: atisrelay-com-d-atis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-d-atis-api-openapi.yml
- filename: atisrelay-com-live-traffic-api-openapi.yml
  format: yaml
  label: ATIS Relay Live traffic API
  slug: atisrelay-com-live-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-live-traffic-api-openapi.yml
- filename: atisrelay-com-routes-api-openapi.yml
  format: yaml
  label: ATIS Relay Routes API
  slug: atisrelay-com-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-routes-api-openapi.yml
- filename: atisrelay-com-schedules-api-openapi.yml
  format: yaml
  label: ATIS Relay Schedules API
  slug: atisrelay-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-schedules-api-openapi.yml
- filename: atisrelay-com-waypoints-api-openapi.yml
  format: yaml
  label: ATIS Relay Waypoints API
  slug: atisrelay-com-waypoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-waypoints-api-openapi.yml
- filename: atisrelay-com-weather-api-openapi.yml
  format: yaml
  label: ATIS Relay Weather API
  slug: atisrelay-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-weather-api-openapi.yml
consequence_counts:
  read: 60
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ATIS Relay Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 66
overview: 'ATIS Relay exposes 66 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 60 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ATIS Relay
provider_slug: atisrelay-com
slug: atisrelay-com-agentic-access
source_filename: atisrelay-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/atisrelay-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 66\n  by_action_class:\n    connected: 60\n    acting: 6\n  by_consequence:\n    read: 60\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/atis\n  method: get\n  operationId: getDatis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datis/all\n  method: get\n  operationId: getDatisAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/atis_relay_airport\n  method: get\n\
  \  operationId: getAtisRelayAirport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/atis_relay_index\n  method: get\n  operationId: getAtisRelayIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/atis_relay_dial\n  method: get\n  operationId: getAtisRelayDial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/audio/{token}\n  method: get\n  operationId: getAudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/notams\n  method: get\n  operationId: getNotams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/advisories\n  method: get\n  operationId: getAdvisories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pireps\n  method: get\n  operationId: getPireps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/metar\n  method: get\n  operationId: getMetar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tcf\n  method: get\n  operationId: getTcf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/winds\n  method: get\n  operationId: getWinds\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/area_forecasts\n  method: get\n  operationId: getAreaForecasts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/forecast_discussions\n  method: get\n  operationId: getForecastDiscussions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/afd\n  method: get\n  operationId: getAfd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nas/anomalies\n  method: get\n  operationId: getNasAnomalies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nas/status\n  method: get\n\
  \  operationId: getNasStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nas/summary\n  method: get\n  operationId: getNasSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hurricanes\n  method: get\n  operationId: getHurricanes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/severe_weather\n  method: get\n  operationId: getSevereWeather\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tfrs\n  method: get\n  operationId: getTfrs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /api/mis\n  method: get\n  operationId: getMis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stations\n  method: get\n  operationId: getStations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/navaids\n  method: get\n  operationId: getNavaids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/fixes\n  method: get\n  operationId: getFixes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/waypoints/{ident}\n  method: get\n  operationId: getWaypoint\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/waypoints\n  method: get\n  operationId: searchWaypoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/features\n  method: get\n  operationId: getFeatures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/obstacles\n  method: get\n  operationId: getObstacles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traffic/flights\n  method: get\n  operationId: getTrafficFlights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traffic/flights/box\n  method: get\n \
  \ operationId: getTrafficFlightsBox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traffic/flights/gufi/{gufi}\n  method: get\n  operationId: getTrafficFlightByGufi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traffic/flights/{ident}\n  method: get\n  operationId: getTrafficFlightByIdent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traffic/airports/{airport}/arrivals\n  method: get\n  operationId: getTrafficAirportArrivals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traffic/airports/{airport}/departures\n  method: get\n  operationId: getTrafficAirportDepartures\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traffic/ground_stops\n  method: get\n  operationId: getTrafficGroundStops\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traffic/ground_delay_programs\n  method: get\n  operationId: getTrafficGroundDelayPrograms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traffic/restrictions\n  method: get\n  operationId: getTrafficRestrictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traffic/advisories\n  method: get\n  operationId: getTrafficAdvisories\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traffic/delays\n  method: get\n  operationId: getTrafficDelays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/schedules/flights/{ident}\n  method: get\n  operationId: getScheduleByFlight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/schedules/routes\n  method: get\n  operationId: getScheduleByRoute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/schedules/airports/{airport}\n  method: get\n  operationId: getScheduleByAirport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/activity/subscriptions\n  method: get\n  operationId: listActivitySubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/activity/subscriptions\n  method: post\n  operationId: createActivitySubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/activity/subscriptions/{id}\n  method: get\n  operationId: getActivitySubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/activity/subscriptions/{id}\n  method: patch\n  operationId: updateActivitySubscription\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/activity/subscriptions/{id}\n  method: delete\n  operationId: deleteActivitySubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/activity/events\n  method: get\n  operationId: getActivityEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/activity/webhook\n  method: patch\n  operationId: updateActivityWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/runways\n  method: get\n  operationId: getRunways\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/freqs\n  method: get\n  operationId: getFreqs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aircraft\n  method: get\n  operationId: getAircraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aircraft_types\n  method: get\n  operationId: getAircraftTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/airport_rmks\n  method: get\n  operationId: getAirportRemarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/airport\n  method: get\n  operationId: getAirport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/airports\n  method: get\n  operationId: searchAirports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/route\n  method: get\n  operationId: getRoute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/route\n  method: post\n  operationId: postRoute\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/route/suggest\n  method: get\n  operationId: getRouteSuggest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/taf\n  method: get\n  operationId: getTaf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chart_supplement\n  method: get\n  operationId: getChartSupplement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/awos\n  method: get\n  operationId: getAwos\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/security_wait_times\n  method: get\n  operationId: getSecurityWaitTimes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/delete_user\n  method: delete\n  operationId: deleteUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/recents\n  method: get\n  operationId: getRecentTranscripts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/atisrelay-com/agentic-access/atisrelay-com-agentic-access.yml
summary_line: 66 operations · 6 acting
tags:
- Aviation
- Weather
- Data
- ATIS
---
