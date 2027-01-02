---
acting_count: 0
action_class_counts:
  connected: 25
api_specs:
- filename: google-play-console-anomalies-api-openapi.yml
  format: yaml
  label: Google Play Console Developer Reporting Play Console Anomalies API
  slug: google-play-console-anomalies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-play-console/openapi/google-play-console-anomalies-api-openapi.yml
- filename: google-play-console-apps-api-openapi.yml
  format: yaml
  label: Google Play Console Developer Reporting Play Console Apps API
  slug: google-play-console-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-play-console/openapi/google-play-console-apps-api-openapi.yml
- filename: google-play-console-vitals-api-openapi.yml
  format: yaml
  label: Google Play Console Developer Reporting Play Console Vitals API
  slug: google-play-console-vitals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-play-console/openapi/google-play-console-vitals-api-openapi.yml
consequence_counts:
  read: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Play Console Developer Reporting Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 25
overview: 'Google Play Console Developer Reporting exposes 25 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Play Console Developer Reporting
provider_slug: google-play-console
slug: google-play-console-agentic-access
source_filename: google-play-console-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/google-play-console-anomalies-api-openapi.yml, openapi/google-play-console-apps-api-openapi.yml,\n  openapi/google-play-console-vitals-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 25\n  by_consequence:\n    read: 25\n  human_in_the_loop_required: 0\noperations:\n- path: /v1beta1/apps/{appsId}/anomalies\n  method: get\n  operationId: playdeveloperreporting.anomalies.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}:fetchReleaseFilterOptions\n\
  \  method: get\n  operationId: playdeveloperreporting.apps.fetchReleaseFilterOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps:search\n  method: get\n  operationId: playdeveloperreporting.apps.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/stuckBackgroundWakelockRateMetricSet\n  method: get\n  operationId: playdeveloperreporting.vitals.stuckbackgroundwakelockrate.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1beta1/apps/{appsId}/stuckBackgroundWakelockRateMetricSet:query\n  method: post\n  operationId: playdeveloperreporting.vitals.stuckbackgroundwakelockrate.query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/crashRateMetricSet\n  method: get\n  operationId: playdeveloperreporting.vitals.crashrate.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/crashRateMetricSet:query\n  method: post\n  operationId: playdeveloperreporting.vitals.crashrate.query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/excessiveWakeupRateMetricSet\n  method: get\n  operationId: playdeveloperreporting.vitals.excessivewakeuprate.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/excessiveWakeupRateMetricSet:query\n  method: post\n  operationId: playdeveloperreporting.vitals.excessivewakeuprate.query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/bitmapMemoryUsageMetricSet\n  method: get\n  operationId: playdeveloperreporting.vitals.bitmapmemoryusage.get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/bitmapMemoryUsageMetricSet:query\n  method: post\n  operationId: playdeveloperreporting.vitals.bitmapmemoryusage.query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/anonRssAndSwapMemoryUsageMetricSet\n  method: get\n  operationId: playdeveloperreporting.vitals.anonrssandswapmemoryusage.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/anonRssAndSwapMemoryUsageMetricSet:query\n  method: post\n  operationId:\
  \ playdeveloperreporting.vitals.anonrssandswapmemoryusage.query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/lmkRateMetricSet:query\n  method: post\n  operationId: playdeveloperreporting.vitals.lmkrate.query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/lmkRateMetricSet\n  method: get\n  operationId: playdeveloperreporting.vitals.lmkrate.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/slowRenderingRateMetricSet:query\n\
  \  method: post\n  operationId: playdeveloperreporting.vitals.slowrenderingrate.query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/slowRenderingRateMetricSet\n  method: get\n  operationId: playdeveloperreporting.vitals.slowrenderingrate.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/slowStartRateMetricSet\n  method: get\n  operationId: playdeveloperreporting.vitals.slowstartrate.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/slowStartRateMetricSet:query\n  method: post\n  operationId: playdeveloperreporting.vitals.slowstartrate.query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/anrRateMetricSet\n  method: get\n  operationId: playdeveloperreporting.vitals.anrrate.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/anrRateMetricSet:query\n  method: post\n  operationId: playdeveloperreporting.vitals.anrrate.query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/errorCountMetricSet:query\n  method: post\n  operationId: playdeveloperreporting.vitals.errors.counts.query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/errorCountMetricSet\n  method: get\n  operationId: playdeveloperreporting.vitals.errors.counts.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/errorReports:search\n  method: get\n  operationId: playdeveloperreporting.vitals.errors.reports.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n\
  \    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/apps/{appsId}/errorIssues:search\n  method: get\n  operationId: playdeveloperreporting.vitals.errors.issues.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/playdeveloperreporting\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/google-play-console/agentic-access/google-play-console-agentic-access.yml
summary_line: 25 operations
tags:
- Analytics
- Android
- Application
- Google Play Console
- Quality
- Reporting
---
