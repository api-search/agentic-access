---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 25
api_specs:
- filename: warmmusic-net-agreements-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Agreements API
  slug: warmmusic-net-agreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-agreements-api-openapi.yml
- filename: warmmusic-net-analytics-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Analytics API
  slug: warmmusic-net-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-analytics-api-openapi.yml
- filename: warmmusic-net-auth-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Auth API
  slug: warmmusic-net-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-auth-api-openapi.yml
- filename: warmmusic-net-charts-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Charts API
  slug: warmmusic-net-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-charts-api-openapi.yml
- filename: warmmusic-net-events-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Events API
  slug: warmmusic-net-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-events-api-openapi.yml
- filename: warmmusic-net-monitors-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Monitors API
  slug: warmmusic-net-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-monitors-api-openapi.yml
- filename: warmmusic-net-plays-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Plays API
  slug: warmmusic-net-plays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-plays-api-openapi.yml
- filename: warmmusic-net-radio-stations-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Radio Stations API
  slug: warmmusic-net-radio-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-radio-stations-api-openapi.yml
- filename: warmmusic-net-reports-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Reports API
  slug: warmmusic-net-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-reports-api-openapi.yml
- filename: warmmusic-net-songs-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Songs API
  slug: warmmusic-net-songs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-songs-api-openapi.yml
- filename: warmmusic-net-webhooks-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Webhooks API
  slug: warmmusic-net-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 25
  safety-critical: 2
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: WARM (World Airplay Radio Monitor) Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/monitors/remove
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/monitors/remove-multiple
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/webhook-subscriptions/{id}/deliveries/{eventId}/redeliver
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/webhook-subscriptions/{id}/test
operation_count: 39
overview: 'WARM (World Airplay Radio Monitor) exposes 39 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 10 write, 2 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WARM (World Airplay Radio Monitor)
provider_slug: warmmusic-net
slug: warmmusic-net-agentic-access
source_filename: warmmusic-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/warmmusic-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    connected: 25\n    acting: 14\n  by_consequence:\n    read: 25\n    write: 10\n    safety-critical: 2\n    physical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/plays\n  method: get\n  operationId: PlaysController_getPaginatedPlays$\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/plays/grouped\n  method: get\n  operationId: PlaysController_getPlaysGrouped$\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/plays-grouped-by-radiostations\n  method: get\n  operationId: AnalyticsController_downloadReportGroupedByRadiostationsAsync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/weekly-index\n  method: get\n  operationId: AnalyticsController_getWeeklyIndexAsync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/charts/top\n  method: get\n  operationId: AnalyticsController_getChartTopAsync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/charts/stations\n  method: get\n  operationId: AnalyticsController_getChartStationsAsync\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/radio-stations\n  method: get\n  operationId: RadioStationsController_getPaginatedRadioStations$\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/radio-stations/facets\n  method: get\n  operationId: RadioStationsController_getRadioStationFacets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/songs/search\n  method: get\n  operationId: SongsController_getPaginatedSongs$\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/songs/metadata\n  method: get\n  operationId: SongsController_getSongMetadataByMonitorId\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/songs/update-metadata\n  method: patch\n  operationId: SongsController_updateSongMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reports/csv\n  method: get\n  operationId: ReportsController_downloadCsvReport$\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/csv/link\n  method: get\n  operationId: ReportsController_createCsvLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/reports/csv/download\n  method: get\n  operationId: ReportsController_downloadCsvReportViaLink$\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monitors/monitorid\n  method: get\n  operationId: MonitorController_getMonitorIdByReleaseIdAsync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monitors/archive-search\n  method: get\n  operationId: MonitorController_getArchiveSearchStatusesAsync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monitors/{monitorId}/archive-search\n  method: get\n  operationId: MonitorController_getArchiveSearchStatusAsync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monitors/inactive\n  method: get\n  operationId: MonitorController_getAllInActiveMonitorsByResourceGroupIdAsync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monitors\n  method: get\n  operationId: MonitorController_getMonitorByResourceGroupIdAsync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monitors\n  method: post\n  operationId: MonitorController_createMonitorFromAcrCatalogAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/monitors/upload/{agreementId}\n\
  \  method: post\n  operationId: MonitorController_uploadSongAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/monitors/upload-and-assign/{agreementId}\n  method: post\n  operationId: MonitorController_uploadAndAssignSongAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/monitors/remove\n  method: post\n  operationId: MonitorController_removeMonitorAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/monitors/remove-multiple\n  method: post\n  operationId: MonitorController_removeMultipleMonitorsAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/agreements/by-user\n  method: get\n  operationId: AgreementsPublicController_getAgreementsByUserAsync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agreements/monitors\n  method: get\n  operationId: AgreementsPublicController_listMonitoredSongsAsync\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agreements/renew-monitor\n  method: post\n  operationId: AgreementsPublicController_renewMonitorAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook-subscriptions\n  method: post\n  operationId: WebhookSubscriptionsPublicController_createAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook-subscriptions\n  method: get\n  operationId: WebhookSubscriptionsPublicController_listAsync\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhook-subscriptions/{id}\n  method: get\n  operationId: WebhookSubscriptionsPublicController_getAsync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhook-subscriptions/{id}\n  method: patch\n  operationId: WebhookSubscriptionsPublicController_updateAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook-subscriptions/{id}\n  method: delete\n  operationId: WebhookSubscriptionsPublicController_deleteAsync\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook-subscriptions/{id}/rotate-secret\n  method: post\n  operationId: WebhookSubscriptionsPublicController_rotateAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook-subscriptions/{id}/test\n  method: post\n  operationId: WebhookSubscriptionsPublicController_testAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook-subscriptions/{id}/deliveries\n  method: get\n  operationId: WebhookSubscriptionsPublicController_deliveriesAsync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhook-subscriptions/{id}/deliveries/{eventId}/redeliver\n  method: post\n  operationId: WebhookSubscriptionsPublicController_redeliverAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/events\n  method: get\n  operationId: EventsPublicController_listAsync\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/{eventId}\n  method: get\n  operationId: EventsPublicController_eventAsync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/exchange\n  method: post\n  operationId: PwExchangeTokenController_exchangePwForToken$\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/warmmusic-net/agentic-access/warmmusic-net-agentic-access.yml
summary_line: 39 operations · 14 acting · 2 human-in-the-loop
tags:
- Music
- Radio
- Analytics
- Monitoring
- Media
---
