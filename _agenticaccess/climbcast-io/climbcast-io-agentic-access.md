---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 32
api_specs:
- filename: climbcast-io-admin-api-openapi.yml
  format: yaml
  label: ClimbCast Admin API
  slug: climbcast-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-admin-api-openapi.yml
- filename: climbcast-io-agent-api-openapi.yml
  format: yaml
  label: ClimbCast Agent API
  slug: climbcast-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-agent-api-openapi.yml
- filename: climbcast-io-areas-api-openapi.yml
  format: yaml
  label: ClimbCast Areas API
  slug: climbcast-io-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-areas-api-openapi.yml
- filename: climbcast-io-conditions-api-openapi.yml
  format: yaml
  label: ClimbCast Conditions API
  slug: climbcast-io-conditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-conditions-api-openapi.yml
- filename: climbcast-io-flags-api-openapi.yml
  format: yaml
  label: ClimbCast Flags API
  slug: climbcast-io-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-flags-api-openapi.yml
- filename: climbcast-io-health-api-openapi.yml
  format: yaml
  label: ClimbCast Health API
  slug: climbcast-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-health-api-openapi.yml
- filename: climbcast-io-me-api-openapi.yml
  format: yaml
  label: ClimbCast Me API
  slug: climbcast-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-me-api-openapi.yml
- filename: climbcast-io-mountains-api-openapi.yml
  format: yaml
  label: ClimbCast Mountains API
  slug: climbcast-io-mountains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-mountains-api-openapi.yml
- filename: climbcast-io-parties-api-openapi.yml
  format: yaml
  label: ClimbCast Parties API
  slug: climbcast-io-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-parties-api-openapi.yml
- filename: climbcast-io-snotel-api-openapi.yml
  format: yaml
  label: ClimbCast Snotel API
  slug: climbcast-io-snotel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-snotel-api-openapi.yml
- filename: climbcast-io-sync-api-openapi.yml
  format: yaml
  label: ClimbCast Sync API
  slug: climbcast-io-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-sync-api-openapi.yml
- filename: climbcast-io-weather-api-openapi.yml
  format: yaml
  label: ClimbCast Weather API
  slug: climbcast-io-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-weather-api-openapi.yml
consequence_counts:
  physical: 1
  read: 32
  safety-critical: 1
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: ClimbCast Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /parties/{partyId}/invites/{invitationId}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /parties/{partyId}/transfer-ownership
operation_count: 56
overview: 'ClimbCast exposes 56 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read, 22 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ClimbCast
provider_slug: climbcast-io
slug: climbcast-io-agentic-access
source_filename: climbcast-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/climbcast-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 56\n  by_action_class:\n    connected: 32\n    acting: 24\n  by_consequence:\n    read: 32\n    write: 22\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /healthz\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mountains\n  method: get\n  operationId: getMountains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /mountains/{slug}\n  method: get\n  operationId: getMountain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mountains/{slug}/routes/{routeId}/track\n  method: get\n  operationId: getRouteTrack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /weather/forecast\n  method: post\n  operationId: getForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /weather/forecast/custom\n  method: post\n  operationId: getCustomForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /weather/resolve-coordinates\n  method: post\n  operationId: resolveCoordinates\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /weather/forecast/batch\n  method: post\n  operationId: batchForecast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /weather/forecast/batch/objectives\n  method: get\n  operationId: getBatchObjectives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /areas\n  method: get\n  operationId: getAreas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /areas/{slug}/forecast\n  method: get\n  operationId: getAreaForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /weather/summary/{mountainSlug}\n  method: get\n  operationId: getMountainWeatherSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sync/trigger\n  method: post\n  operationId: triggerSync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sync/jobs/{id}\n  method: get\n  operationId: getSyncJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /snotel\n  method: get\n  operationId: getSnotelData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /snotel/stations\n  method: get\n  operationId: getSnotelStations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/objectives\n  method: get\n  operationId: getAdminObjectives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/objectives/{id}/status\n  method: patch\n  operationId: updateObjectiveStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/objectives/{id}\n  method: get\n  operationId: getAdminObjective\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/objectives/{id}\n  method: patch\n  operationId: editObjective\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/objectives/bulk-status\n  method: post\n  operationId: bulkUpdateStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /admin/review-stats\n  method: get\n  operationId: getReviewStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/favorites\n  method: get\n  operationId: listMyFavorites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/favorites\n  method: post\n  operationId: createMyFavorite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/favorites\n  method: delete\n  operationId: deleteMyFavoriteByNaturalKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/favorites/{id}\n  method: delete\n  operationId: deleteMyFavoriteById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flags\n  method: get\n  operationId: getFeatureFlags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parties/me\n  method: get\n  operationId: getMyParties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parties\n  method: post\n \
  \ operationId: createParty\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parties/invites/accept\n  method: post\n  operationId: acceptPartyInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parties/invites/{token}/preview\n  method: get\n  operationId: getPartyInvitePreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parties/invites/decline\n  method: post\n  operationId: declinePartyInvite\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parties/{partyId}\n  method: get\n  operationId: getPartyById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parties/{partyId}\n  method: patch\n  operationId: updatePartyById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parties/{partyId}\n  method: delete\n  operationId: deletePartyById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parties/{partyId}/members/{targetUserId}/role\n  method: post\n  operationId: setPartyMemberRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parties/{partyId}/members/{targetUserId}\n  method: delete\n  operationId: removePartyMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parties/{partyId}/members/me\n  method: delete\n\
  \  operationId: leaveParty\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parties/{partyId}/transfer-ownership\n  method: post\n  operationId: transferPartyOwnership\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parties/{partyId}/claim-ownership\n  method: post\n  operationId: claimPartyOwnership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parties/{partyId}/invites\n  method: post\n  operationId: createPartyInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parties/{partyId}/invites/pending\n  method: get\n  operationId: listPartyPendingInvites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parties/{partyId}/invites/{invitationId}/revoke\n  method: post\n  operationId: revokePartyInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange:\
  \ true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /parties/{partyId}/trips\n  method: get\n  operationId: listPartyTrips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parties/{partyId}/trips\n  method: post\n  operationId: createPartyTrip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parties/{partyId}/trips/{tripId}\n  method: get\n  operationId: getPartyTripById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parties/{partyId}/trips/{tripId}\n\
  \  method: patch\n  operationId: updatePartyTripById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parties/{partyId}/trips/{tripId}\n  method: delete\n  operationId: deletePartyTripById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parties/{partyId}/audit-log\n  method: get\n  operationId: listPartyAuditLogEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conditions-reports/{regionId}\n  method: get\n\
  \  operationId: getConditionsReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forecast-accuracy/{regionId}\n  method: get\n  operationId: getForecastAccuracy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conditions/{slug}.json\n  method: get\n  operationId: getAgentConditionsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conditions/{slug}.md\n  method: get\n  operationId: getAgentConditionsMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conditions/{slug}/{routeId}.json\n  method: get\n  operationId: getAgentRouteConditionsJson\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conditions/{slug}/{routeId}.md\n  method: get\n  operationId: getAgentRouteConditionsMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nps/alerts/{slug}\n  method: get\n  operationId: getNpsAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/climbcast-io/agentic-access/climbcast-io-agentic-access.yml
summary_line: 56 operations · 24 acting · 1 human-in-the-loop
tags:
- Company
- Weather
- Outdoor Recreation
- Mountaineering
- Avalanche
- Forecasting
- MCP
- Trip Planning
---
