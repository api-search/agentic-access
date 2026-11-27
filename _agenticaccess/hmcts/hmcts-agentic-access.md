---
acting_count: 35
action_class_counts:
  acting: 35
  connected: 43
api_specs:
- filename: hmcts-admin-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Admin API
  slug: hmcts-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-admin-api-openapi.yml
- filename: hmcts-application-codes-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Application Codes API
  slug: hmcts-application-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-application-codes-api-openapi.yml
- filename: hmcts-application-list-entries-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Application List Entries API
  slug: hmcts-application-list-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-application-list-entries-api-openapi.yml
- filename: hmcts-application-list-entry-results-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Application List Entry Results API
  slug: hmcts-application-list-entry-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-application-list-entry-results-api-openapi.yml
- filename: hmcts-application-lists-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Application Lists API
  slug: hmcts-application-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-application-lists-api-openapi.yml
- filename: hmcts-caseworkers-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Caseworkers API
  slug: hmcts-caseworkers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-caseworkers-api-openapi.yml
- filename: hmcts-court-locations-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Court Locations API
  slug: hmcts-court-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-court-locations-api-openapi.yml
- filename: hmcts-criminal-justice-areas-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Criminal Justice Areas API
  slug: hmcts-criminal-justice-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-criminal-justice-areas-api-openapi.yml
- filename: hmcts-data-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Data API
  slug: hmcts-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-data-api-openapi.yml
- filename: hmcts-display-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Display API
  slug: hmcts-display-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-display-api-openapi.yml
- filename: hmcts-internal-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Internal API
  slug: hmcts-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-internal-api-openapi.yml
- filename: hmcts-jobs-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Jobs API
  slug: hmcts-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-jobs-api-openapi.yml
- filename: hmcts-notification-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Notification API
  slug: hmcts-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-notification-api-openapi.yml
- filename: hmcts-reports-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Reports API
  slug: hmcts-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-reports-api-openapi.yml
- filename: hmcts-result-codes-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Result Codes API
  slug: hmcts-result-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-result-codes-api-openapi.yml
- filename: hmcts-root-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Root API
  slug: hmcts-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-root-api-openapi.yml
- filename: hmcts-standard-applicants-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Standard Applicants API
  slug: hmcts-standard-applicants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-standard-applicants-api-openapi.yml
- filename: hmcts-subscription-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Subscription API
  slug: hmcts-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-subscription-api-openapi.yml
- filename: hmcts-validation-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Validation API
  slug: hmcts-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-validation-api-openapi.yml
- filename: hmcts-validation-rules-api-openapi.yml
  format: yaml
  label: HM Courts & Tribunals Service Validation Rules API
  slug: hmcts-validation-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmcts/openapi/hmcts-validation-rules-api-openapi.yml
consequence_counts:
  read: 43
  safety-critical: 2
  write: 33
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: HM Courts & Tribunals Service Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /admin/jobs/{jobType}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/validation/rules/{ruleId}
operation_count: 78
overview: 'HM Courts & Tribunals Service exposes 78 API operations that an AI agent could call, of which 35 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 43 read, 33 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HM Courts & Tribunals Service
provider_slug: hmcts
slug: hmcts-agentic-access
source_filename: hmcts-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/hmcts-admin-api-openapi.yml, openapi/hmcts-application-codes-api-openapi.yml,\n  openapi/hmcts-application-list-entries-api-openapi.yml, openapi/hmcts-application-list-entry-results-api-openapi.yml,\n  openapi/hmcts-application-lists-api-openapi.yml, openapi/hmcts-caseworkers-api-openapi.yml,\n  openapi/hmcts-court-locations-api-openapi.yml, openapi/hmcts-criminal-justice-areas-api-openapi.yml,\n  openapi/hmcts-data-api-openapi.yml, openapi/hmcts-display-api-openapi.yml, openapi/hmcts-internal-api-openapi.yml,\n  openapi/hmcts-jobs-api-openapi.yml, openapi/hmcts-notification-api-openapi.yml, openapi/hmcts-reports-api-openapi.yml,\n  openapi/hmcts-result-codes-api-openapi.yml, openapi/hmcts-root-api-openapi.yml, openapi/hmcts-standard-applicants-api-openapi.yml,\n  openapi/hmcts-subscription-api-openapi.yml, openapi/hmcts-validation-api-openapi.yml, openapi/hmcts-validation-rules-api-openapi.yml\ndescription: Recommended\
  \ x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 78\n  by_action_class:\n    connected: 43\n    acting: 35\n  by_consequence:\n    read: 43\n    safety-critical: 2\n    write: 33\n  human_in_the_loop_required: 2\noperations:\n- path: /admin/jobs/{jobType}\n  method: get\n  operationId: getJobStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/jobs/{jobType}\n  method: put\n  operationId: enableDisableDatabaseJobByName\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n- path: /admin/jobs/{jobType}/retention-policy\n  method: get\n  operationId: getDatabaseJobRetentionPeriodByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/jobs/{jobType}/retention-policy\n  method: put\n  operationId: updateDatabaseJobRetentionPeriodByName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/csds/trigger\n  method: post\n  operationId: triggerCsdsIngress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-codes\n  method: get\n  operationId: getApplicationCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-codes/{code}\n  method: get\n  operationId: getApplicationCodeByCodeAndDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-list-entries\n  method: get\n  operationId: getEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-list-entries/bulk-action-preview\n  method: post\n  operationId: bulkActionPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-lists/{listId}/entries\n  method: get\n  operationId: getApplicationListEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-lists/{listId}/entries\n  method: post\n  operationId: createApplicationListEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-lists/{listId}/entries/bulk-action-preview\n  method: post\n  operationId: applicationListEntryBulkActionPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-lists/{listId}/entries/officials\n  method: post\n  operationId: replaceApplicationListEntryOfficials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-lists/{listId}/entries/fees\n  method: put\n  operationId: bulkUpdateApplicationListEntryFees\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-lists/{listId}/entries/{entryId}\n\
  \  method: delete\n  operationId: deleteApplicationListEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-lists/{listId}/entries/{entryId}\n  method: get\n  operationId: getApplicationListEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-lists/{listId}/entries/{entryId}\n  method: put\n  operationId: updateApplicationListEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-lists/{listId}/entries/bulk-import\n\
  \  method: post\n  operationId: bulkUploadApplicationListEntries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-lists/entries/bulk-import/{jobId}\n  method: get\n  operationId: getBulkResultApplicationListEntriesByJobId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-lists/{listId}/entries/move\n  method: post\n  operationId: moveApplicationListEntries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /application-lists/{listId}/entries/closed/{entryId}\n  method: get\n  operationId: getApplicationListEntryFromClosedList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-lists/{listId}/entries/closed/{entryId}\n  method: put\n  operationId: updateClosedApplicationListEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-lists/{listId}/entries/results\n  method: post\n  operationId: bulkResultApplicationListEntries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-lists/entries/results\n  method: delete\n  operationId: bulkDeleteResultEntries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-lists/entries/results\n  method: post\n  operationId: bulkResultEntries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-lists/{listId}/entries/{entryId}/results\n  method: get\n  operationId: getApplicationListEntryResults\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-lists/{listId}/entries/{entryId}/results\n  method: post\n  operationId: createApplicationListEntryResult\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-lists/{listId}/entries/{entryId}/results/{resultId}\n  method: put\n  operationId: updateApplicationListEntryResult\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-lists\n  method: get\n  operationId: getApplicationLists\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-lists\n  method: post\n  operationId: createApplicationList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-lists/print\n  method: post\n  operationId: printApplicationLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-lists/{listId}\n  method: delete\n  operationId: deleteApplicationList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-lists/{listId}\n  method: get\n  operationId: getApplicationList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-lists/{listId}\n  method: put\n  operationId: updateApplicationList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /caseworkers/{uid}/profile\n  method: get\n  operationId: getCaseworkersByUidProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /caseworkers/{uid}/jurisdictions/{jid}/case-types/{ctid}/inputs\n\
  \  method: get\n  operationId: getCaseworkersByUidJurisdictionsByJidCaseTypesByCtidInputs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /caseworkers/{uid}/cases\n  method: get\n  operationId: getCaseworkersByUidCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /caseworkers/{uid}/cases/{cid}\n  method: get\n  operationId: getCaseworkersByUidCasesByCid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /caseworkers/{uid}/cases/{cid}/event-triggers/{etid}\n  method: get\n  operationId: getCaseworkersByUidCasesByCidEventTriggersByEtid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /court-locations\n  method: get\n  operationId: getCourtLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /court-locations/{code}\n  method: get\n  operationId: getCourtLocationByCodeAndDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /criminal-justice-areas\n  method: get\n  operationId: getCriminalJusticeAreas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /criminal-justice-areas/{code}\n  method: get\n  operationId: getCriminalJusticeAreaByCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/case-type/{id}\n  method: get\n  operationId:\
  \ getDataCaseTypeById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/jurisdictions/{jurisdiction_id}/case-type\n  method: get\n  operationId: getDataJurisdictionsByJurisdictionIdCaseType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/jurisdictions/{jurisdiction_id}/case-type\n  method: post\n  operationId: postDataJurisdictionsByJurisdictionIdCaseType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /display/tab-structure/{id}\n  method: get\n  operationId: getDisplayTabStructureById\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /display/work-basket-definition/{id}\n  method: get\n  operationId: getDisplayWorkBasketDefinitionById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /display/search-input-definition/{id}\n  method: get\n  operationId: getDisplaySearchInputDefinitionById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /display/search-result-definition/{id}\n  method: get\n  operationId: getDisplaySearchResultDefinitionById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notifications\n  method: post\n  operationId: createNotification\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{jobId}\n  method: get\n  operationId: getJobStatusById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /client-subscriptions/{clientSubscriptionId}/documents/{documentId}\n  method: get\n  operationId: getDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/activity-audit/jobs\n  method: post\n  operationId: createActivityAuditReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/fees/jobs\n  method: post\n  operationId: createFeesReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/list-maintenance/jobs\n  method: post\n  operationId: createListMaintenanceReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/search-warrants/jobs\n  method: post\n  operationId: createSearchWarrantsReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/workload/jobs\n  method: post\n  operationId: createWorkloadReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/duration/jobs\n  method: post\n  operationId: createDurationReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/private-prosecutors-index/jobs\n  method: post\n  operationId: createPrivateProsecutorsIndexReport\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/jobs/{jobId}/download\n  method: get\n  operationId: downloadReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /result-codes\n  method: get\n  operationId: getResultCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /result-codes/{code}\n  method: get\n  operationId: getResultCodeByCodeAndDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId:\
  \ getRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /standard-applicants\n  method: get\n  operationId: getStandardApplicants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /standard-applicants/reports/print\n  method: get\n  operationId: printStandardApplicants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /standard-applicants/{code}\n  method: get\n  operationId: getStandardApplicantByCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /standard-applicants/export\n  method: get\n  operationId: standardApplicantsExport\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /event-types\n  method: get\n  operationId: GetEventTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /client-subscriptions\n  method: post\n  operationId: createClientSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /client-subscriptions/{clientSubscriptionId}\n  method: get\n  operationId: getClientSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /client-subscriptions/{clientSubscriptionId}\n  method:\
  \ put\n  operationId: updateClientSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /client-subscriptions/{clientSubscriptionId}\n  method: delete\n  operationId: deleteClientSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /client-subscriptions/{clientSubscriptionId}/secret/rotate\n  method: post\n  operationId: rotateClientSubscriptionSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/validation/validate\n  method: post\n  operationId: validateDraftResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/validation/rules\n  method: get\n  operationId: listValidationRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/validation/rules/{ruleId}\n  method: get\n  operationId: getValidationRuleById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/validation/rules/{ruleId}\n  method: patch\n  operationId: updateValidationRule\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hmcts/agentic-access/hmcts-agentic-access.yml
summary_line: 78 operations · 35 acting · 2 human-in-the-loop
tags:
- Company
- Government
- Courts
- Justice
- Public Sector
- United Kingdom
---
