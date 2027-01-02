---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 25
api_specs:
- filename: leap-create-meters-api-openapi.yml
  format: yaml
  label: Leap create meters API
  slug: leap-create-meters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-create-meters-api-openapi.yml
- filename: leap-group-dispatches-api-openapi.yml
  format: yaml
  label: Leap Group Dispatches API
  slug: leap-group-dispatches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-group-dispatches-api-openapi.yml
- filename: leap-meter-details-api-openapi.yml
  format: yaml
  label: Leap Meter Details API
  slug: leap-meter-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-meter-details-api-openapi.yml
- filename: leap-meter-dispatches-api-openapi.yml
  format: yaml
  label: Leap Meter Dispatches API
  slug: leap-meter-dispatches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-meter-dispatches-api-openapi.yml
- filename: leap-meter-enrollment-api-openapi.yml
  format: yaml
  label: Leap meter enrollment API
  slug: leap-meter-enrollment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-meter-enrollment-api-openapi.yml
- filename: leap-nominations-api-openapi.yml
  format: yaml
  label: Leap Nominations API
  slug: leap-nominations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-nominations-api-openapi.yml
- filename: leap-performance-api-openapi.yml
  format: yaml
  label: Leap Performance API
  slug: leap-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-performance-api-openapi.yml
- filename: leap-provisional-assets-api-openapi.yml
  format: yaml
  label: Leap provisional assets API
  slug: leap-provisional-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-provisional-assets-api-openapi.yml
- filename: leap-revenue-api-openapi.yml
  format: yaml
  label: Leap Revenue API
  slug: leap-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-revenue-api-openapi.yml
- filename: leap-webhooks-api-openapi.yml
  format: yaml
  label: Leap Webhooks API
  slug: leap-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-webhooks-api-openapi.yml
- filename: leap-interval-data-upload-api-openapi.yml
  format: yaml
  label: Leap Interval Data Upload API
  slug: leap-interval-data-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-interval-data-upload-api-openapi.yml
consequence_counts:
  read: 25
  safety-critical: 7
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 7
kind: agentic-access
layout: agentic-access
method: generated
name: Leap Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /dispatch/group/webhook
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /dispatch/group/webhook
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dispatch/group/webhook/integration_test
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dispatch/meter/communication_test
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /dispatch/meter/webhook
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /dispatch/meter/webhook
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dispatch/meter/webhook/integration_test
operation_count: 48
overview: 'Leap exposes 48 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 16 write, and 7 safety-critical.


  7 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Leap
provider_slug: leap
slug: leap-agentic-access
source_filename: leap-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/leap-create-meters-api-openapi.yml, openapi/leap-group-dispatches-api-openapi.yml,\n  openapi/leap-interval-data-upload-api-openapi.yml, openapi/leap-meter-details-api-openapi.yml,\n  openapi/leap-meter-dispatches-api-openapi.yml, openapi/leap-meter-enrollment-api-openapi.yml,\n  openapi/leap-nominations-api-openapi.yml, openapi/leap-performance-api-openapi.yml, openapi/leap-provisional-assets-api-openapi.yml,\n  openapi/leap-revenue-api-openapi.yml, openapi/leap-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 48\n  by_action_class:\n    connected: 25\n    acting: 23\n  by_consequence:\n    read: 25\n    write: 16\n    safety-critical: 7\n  human_in_the_loop_required:\
  \ 7\noperations:\n- path: /v1.1/jobs/meters\n  method: get\n  operationId: listMeterBatchJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.1/jobs/meters\n  method: post\n  operationId: createMeterBatchJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.1/jobs/meter-job-filters\n  method: get\n  operationId: listMeterBatchJobsFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.1/jobs/meters/{job_id}\n  method: get\n  operationId: getMeterBatchJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.1/meters\n  method: post\n  operationId: createSingleMeter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dispatch/group/search\n  method: post\n  operationId: searchGroupDispatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dispatch/group/webhook\n  method: delete\n  operationId: deleteGroupDispatchWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n    \
  \  human-in-the-loop: required\n    audit: required\n- path: /dispatch/group/webhook\n  method: get\n  operationId: getGroupDispatchWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dispatch/group/webhook\n  method: put\n  operationId: createOrUpdateGroupDispatchWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dispatch/group/webhook/integration_test\n  method: post\n  operationId: triggerTestGroupDispatchNotification\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n  \
  \    purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1.1/jobs/interval-data-uploads\n  method: get\n  operationId: listIntervalDataUploads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.1/jobs/interval-data-uploads/{job_id}\n  method: get\n  operationId: listIntervalDataUploadErrors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.1/jobs/interval-data-uploads/presigned-url/{job_id}\n  method: get\n  operationId: intervalDataPresignedUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.1/jobs/interval-data-uploads/file-preview/{job_id}\n  method: get\n  operationId: intervalDataFilePreview\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.1/missing-interval-data/search\n  method: post\n  operationId: searchMissingIntervalData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.1/interval-data\n  method: post\n  operationId: uploadIntervalData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/meters/{meter_id}\n  method: get\n  operationId: getMeterDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/meters/search\n\
  \  method: post\n  operationId: searchMeterDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dispatch/meter/search\n  method: post\n  operationId: searchMeterDispatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dispatch/meter/communication_test\n  method: post\n  operationId: triggerCommunicationTestMeterDispatch\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dispatch/meter/webhook\n  method: delete\n  operationId: deleteMeterDispatchWebhook\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dispatch/meter/webhook\n  method: get\n  operationId: getMeterDispatchWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dispatch/meter/webhook\n  method: put\n  operationId: createOrUpdateMeterDispatchWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dispatch/meter/webhook/integration_test\n  method: post\n  operationId: triggerTestMeterDispatchNotification\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/meters/{meter_id}/enrollments\n  method: get\n  operationId: getMeterEnrollment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/meters/enrollments/search\n  method: post\n  operationId: searchMeterEnrollments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/meters/{meter_id}/nominations/suggestions\n  method: get\n  operationId: getMeterNominationSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/meters/{meter_id}/nominations/suggestions\n  method: post\n  operationId: postMeterNominationSuggestions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/meters/{meter_id}/nominations/suggestions/{nomination_suggestion_id}\n  method: delete\n  operationId: deleteMeterNominationSuggestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/meters/nominations/suggestions\n  method: post\n  operationId: postNominationSuggestions\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/meters/nominations/suggestions/search\n  method: post\n  operationId: searchNominationSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/meters/nominations/search\n  method: post\n  operationId: searchNominations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.1/performance/diagnosis/monthly/unresponsive/meters\n  method: post\n  operationId: postMonthlyUnresponsiveMetersPerformance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.1/provisional-assets\n  method: get\n  operationId: listProvisionalAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.1/provisional-assets-filters\n  method: get\n  operationId: listProvisionalAssetsFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.1/revenue/periodic/aggregation/customer/search\n  method: post\n  operationId: postCustomerSearchPeriodicAggregationSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1.1/revenue/periodic/aggregation/load-type/search\n  method: post\n  operationId: postLoadTypeSearchPeriodicAggregationSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.1/revenue/periodic/aggregation/market-group/search\n  method: post\n  operationId: postMarketGroupSearchPeriodicAggregationSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.1/revenue/periodic/aggregation/meter/search\n  method: post\n  operationId: postMeterSearchPeriodicAggregationSearch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.1/revenue/periodic/aggregation/utility/search\n  method: post\n  operationId: postUtilitySearchPeriodicAggregationSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.1/revenue/periodic/reports\n  method: get\n  operationId: getPeriodicReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.1/revenue/periodic/versions\n  method: get\n  operationId: getPeriodicReportVersions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.1/revenue/yearly/{year}\n  method: get\n  operationId: getYearlyOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.1/webhooks/{webhook_id}\n  method: delete\n  operationId:\
  \ deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.1/webhooks/{webhook_id}\n  method: put\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.1/webhooks/{webhook_id}/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n"
source_yaml_url: https://artifacts.apis.io/leap/agentic-access/leap-agentic-access.yml
summary_line: 48 operations · 23 acting · 7 human-in-the-loop
tags:
- Company
- Energy
- Electricity
- Virtual Power Plant
- Demand Response
- Distributed Energy Resources
- Grid Services
- Energy Markets
- Battery Storage
- EV Charging
- Smart Buildings
- Metering
- Webhook
- Climate Tech
---
