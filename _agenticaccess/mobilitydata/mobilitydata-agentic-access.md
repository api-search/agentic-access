---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 25
api_specs:
- filename: mobilitydata-config-api-openapi.yml
  format: yaml
  label: MobilityData Config API
  slug: mobilitydata-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilitydata/openapi/mobilitydata-config-api-openapi.yml
- filename: mobilitydata-early-access-api-openapi.yml
  format: yaml
  label: MobilityData Early Access API
  slug: mobilitydata-early-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilitydata/openapi/mobilitydata-early-access-api-openapi.yml
- filename: mobilitydata-licenses-api-openapi.yml
  format: yaml
  label: MobilityData Licenses API
  slug: mobilitydata-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilitydata/openapi/mobilitydata-licenses-api-openapi.yml
- filename: mobilitydata-notifications-api-openapi.yml
  format: yaml
  label: MobilityData Notifications API
  slug: mobilitydata-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilitydata/openapi/mobilitydata-notifications-api-openapi.yml
- filename: mobilitydata-operations-api-openapi.yml
  format: yaml
  label: MobilityData Operations API
  slug: mobilitydata-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilitydata/openapi/mobilitydata-operations-api-openapi.yml
- filename: mobilitydata-parquet-api-openapi.yml
  format: yaml
  label: MobilityData Parquet API
  slug: mobilitydata-parquet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilitydata/openapi/mobilitydata-parquet-api-openapi.yml
- filename: mobilitydata-users-api-openapi.yml
  format: yaml
  label: MobilityData Users API
  slug: mobilitydata-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilitydata/openapi/mobilitydata-users-api-openapi.yml
consequence_counts:
  read: 25
  safety-critical: 3
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: MobilityData Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/operations/feeds/{id}/config/{namespace}/{key}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/operations/feeds/{id}/config/{namespace}/{key}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/operations/notifications/dispatch
operation_count: 47
overview: 'MobilityData exposes 47 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 19 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MobilityData
provider_slug: mobilitydata
slug: mobilitydata-agentic-access
source_filename: mobilitydata-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/operationsapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 47\n  by_action_class:\n    connected: 25\n    acting: 22\n  by_consequence:\n    read: 25\n    write: 19\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /v1/operations/feeds\n  method: get\n  operationId: getFeeds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/feeds/gtfs\n  method: post\n  operationId: createGtfsFeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/feeds/gtfs\n  method: put\n  operationId: updateGtfsFeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/gtfs_feeds/{id}\n  method: get\n  operationId: getGtfsFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/gtfs_feeds/{id}/availability\n  method: get\n  operationId: getGtfsFeedAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/gtfs_feeds/{id}/download_debug\n\
  \  method: post\n  operationId: debugGtfsFeedDownload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/gtfs_feeds/{id}/download_headers\n  method: get\n  operationId: getGtfsFeedDownloadHeaders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/gtfs_rt_feeds/{id}\n  method: get\n  operationId: getGtfsRtFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/feeds/gtfs_rt\n  method: post\n  operationId: createGtfsRtFeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/feeds/gtfs_rt\n  method: put\n  operationId: updateGtfsRtFeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/licenses\n  method: get\n  operationId: getLicenses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/licenses:match\n  method: post\n  operationId: getMatchingLicenses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/operations/licenses:propagate_match\n  method: post\n  operationId: propagateMatchLicense\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/licenses/{id}\n  method: get\n  operationId: getLicense\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/users\n  method: get\n  operationId: getOperationsUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/users/{user_id}\n  method: get\n  operationId: getOperationsUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/users/{user_id}/feature-flags\n  method: put\n  operationId: putUserFeatureFlags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/feature-flags\n  method: get\n  operationId: listFeatureFlags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/feature-flags\n  method: post\n  operationId: createFeatureFlag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/feature-flags/{id}\n  method: put\n  operationId: updateFeatureFlag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/feature-flags/{id}\n  method: delete\n  operationId: deleteFeatureFlag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/early-access-programs\n  method: get\n  operationId: listEarlyAccessPrograms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/operations/early-access-programs\n  method: post\n  operationId: createEarlyAccessProgram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/early-access-programs/{id}\n  method: get\n  operationId: getEarlyAccessProgram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/early-access-programs/{id}\n  method: put\n  operationId: updateEarlyAccessProgram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/early-access-programs/{id}\n  method: delete\n  operationId: deleteEarlyAccessProgram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/early-access-programs/{id}/invited-emails\n  method: post\n  operationId: importEarlyAccessInvitedEmails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/early-access-programs/{id}/invited-emails\n  method: delete\n  operationId: removeEarlyAccessInvitedEmails\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/early-access-programs/{id}/invited-emails:upload\n  method: post\n  operationId: uploadEarlyAccessInvitedEmailsCsv\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/early-access-programs/{id}/report\n  method: get\n  operationId: getEarlyAccessProgramReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/gtfs_feeds/{id}/execution_attempts\n  method:\
  \ get\n  operationId: getGtfsFeedExecutionAttempts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/gtfs_feeds/{id}/parquet\n  method: get\n  operationId: getGtfsFeedParquet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/gtfs_feeds/{id}/parquet\n  method: post\n  operationId: generateGtfsFeedParquet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/gtfs_datasets/{id}/parquet\n  method: get\n  operationId: getGtfsDatasetParquet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/gtfs_datasets/{id}/parquet\n  method: post\n  operationId: generateGtfsDatasetParquet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/notifications/events\n  method: get\n  operationId: listNotificationEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/notifications/events/{id}\n  method: get\n  operationId: getNotificationEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/notifications/events:test\n\
  \  method: post\n  operationId: createTestNotificationEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/notifications/dispatch\n  method: post\n  operationId: startNotificationDispatch\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/operations/notifications/dispatch/{run_id}\n  method: get\n  operationId: getNotificationDispatchRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/operations/notifications/logs\n  method: get\n  operationId: listNotificationLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/users/{user_id}/subscriptions\n  method: get\n  operationId: getOperationsUserSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/users/{user_id}/brevo-sync\n  method: get\n  operationId: getOperationsUserBrevoSync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/config/keys\n  method: get\n  operationId: listConfigKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/operations/feeds/{id}/config\n  method: get\n  operationId: getFeedConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/feeds/{id}/config/{namespace}/{key}\n  method: put\n  operationId: setFeedConfigValue\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/operations/feeds/{id}/config/{namespace}/{key}\n  method: delete\n  operationId: deleteFeedConfigValue\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/mobilitydata/agentic-access/mobilitydata-agentic-access.yml
summary_line: 47 operations · 22 acting · 3 human-in-the-loop
tags:
- Mobility
- Data Standards
- Open Source
- Non-Profit
- Transportation
---
