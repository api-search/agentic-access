---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 50
api_specs:
- filename: loyal-health-analytics-api-openapi.yml
  format: yaml
  label: Loyal Health Analytics API
  slug: loyal-health-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-analytics-api-openapi.yml
- filename: loyal-health-archived-conversations-api-openapi.yml
  format: yaml
  label: Loyal Health Archived Conversations API
  slug: loyal-health-archived-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-archived-conversations-api-openapi.yml
- filename: loyal-health-client-search-api-openapi.yml
  format: yaml
  label: Loyal Health Client  Search API
  slug: loyal-health-client-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-client-search-api-openapi.yml
- filename: loyal-health-comments-api-openapi.yml
  format: yaml
  label: Loyal Health Comments API
  slug: loyal-health-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-comments-api-openapi.yml
- filename: loyal-health-custom-field-definition-api-openapi.yml
  format: yaml
  label: Loyal Health Custom Field Definition API
  slug: loyal-health-custom-field-definition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-custom-field-definition-api-openapi.yml
- filename: loyal-health-entity-search-api-openapi.yml
  format: yaml
  label: Loyal Health Entity  Search API
  slug: loyal-health-entity-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-entity-search-api-openapi.yml
- filename: loyal-health-form-fills-api-openapi.yml
  format: yaml
  label: Loyal Health Form Fills API
  slug: loyal-health-form-fills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-form-fills-api-openapi.yml
- filename: loyal-health-location-api-openapi.yml
  format: yaml
  label: Loyal Health Location API
  slug: loyal-health-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-location-api-openapi.yml
- filename: loyal-health-locations-api-openapi.yml
  format: yaml
  label: Loyal Health Locations API
  slug: loyal-health-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-locations-api-openapi.yml
- filename: loyal-health-patient-surveys-api-openapi.yml
  format: yaml
  label: Loyal Health Patient Surveys API
  slug: loyal-health-patient-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-patient-surveys-api-openapi.yml
- filename: loyal-health-provider-api-openapi.yml
  format: yaml
  label: Loyal Health Provider API
  slug: loyal-health-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-provider-api-openapi.yml
- filename: loyal-health-providers-api-openapi.yml
  format: yaml
  label: Loyal Health Providers API
  slug: loyal-health-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-providers-api-openapi.yml
- filename: loyal-health-queues-api-openapi.yml
  format: yaml
  label: Loyal Health Queues API
  slug: loyal-health-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-queues-api-openapi.yml
- filename: loyal-health-rollups-api-openapi.yml
  format: yaml
  label: Loyal Health Rollups API
  slug: loyal-health-rollups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-rollups-api-openapi.yml
- filename: loyal-health-warmup-api-openapi.yml
  format: yaml
  label: Loyal Health Warmup API
  slug: loyal-health-warmup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-warmup-api-openapi.yml
consequence_counts:
  read: 50
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Loyal Health Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 53
overview: 'Loyal Health exposes 53 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 50 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Loyal Health
provider_slug: loyal-health
slug: loyal-health-agentic-access
source_filename: loyal-health-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: generated\nsource: openapi/loyal-health-connect-api-openapi.yml, openapi/loyal-health-empower-client-api-openapi.yml,\n  openapi/loyal-health-guide-api-openapi.yml, openapi/loyal-health-search-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 53\n  by_action_class:\n    connected: 50\n    acting: 3\n  by_consequence:\n    read: 50\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/healthcheck\n  method: get\n  operationId: HealthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{clientId}/locations/by-customfieldvalue\n  method: get\n  operationId: GetAllLocationsBySourceId\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{clientId}/providers/by-customfieldvalue\n  method: get\n  operationId: GetProviderByCustomFieldValue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{clientId}/{marketEntityId}/custom-field-definition/by-entity-id/{entityId}\n  method: get\n  operationId: GetCustomFieldDefinitionByEntityId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{clientId}/{marketEntityId}/custom-field-definitions\n  method: get\n  operationId: GetAllCustomFieldDefinitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{clientId}/{marketEntityId}/custom-field-definitions/filters\n\
  \  method: get\n  operationId: GetAllCustomFieldDefinitionsFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{clientId}/{marketEntityId}/location/by-entity-id/{entityId}\n  method: get\n  operationId: GetLocationByEntityIdByMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{clientId}/{marketEntityId}/location/taxonomy/by-entity-id/{entityId}\n  method: get\n  operationId: GetLocationTaxonomyByEntityId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{clientId}/{marketEntityId}/locations\n  method: get\n  operationId: GetAllLocationsByMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v2/{clientId}/{marketEntityId}/provider/by-entity-id/{entityId}\n  method: get\n  operationId: GetProviderByEntityIdByMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{clientId}/{marketEntityId}/provider/by-npi/{Npi}\n  method: get\n  operationId: GetProviderByNpiByMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{clientId}/{marketEntityId}/{entityType}/custom-data/by-entity-id/{entityId}\n  method: get\n  operationId: GetCustomFieldDataByEntityTypeByEntityId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comments/process-comment-sentiment\n  method: post\n  operationId: ProcessCommentSentiment\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /locations/totals\n  method: post\n  operationId: GetLocationTotalsByLocationIds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /locations/{clientLocationId}/totals\n  method: get\n  operationId: GetLocationTotalsByLocationId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /patient-surveys/preview\n  method: get\n  operationId: GetSurveyPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /patient-surveys/save\n\
  \  method: post\n  operationId: SaveSurvey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /patient-surveys/save-preview\n  method: get\n  operationId: GetSurveySavePreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /patient-surveys/start\n  method: get\n  operationId: StartSurvey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/appeals\n  method: get\n  operationId: GetAppealsMetaData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /providers/appeals/csv\n  method: get\n  operationId: GetAppealsMetaDataCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/aspects/filters\n  method: get\n  operationId: GetAspectCategoryFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/totals\n  method: get\n  operationId: GetTotalsStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{npi}/aspects/surveys-by-npi\n  method: get\n  operationId: GetAspectSurveysByNpi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{npi}/schema-by-npi\n  method: get\n  operationId:\
  \ GetSchemaByNpi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{npi}/subtotals-by-npi\n  method: get\n  operationId: GetSubTotalsByNpi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{npi}/surveys-by-npi\n  method: get\n  operationId: GetSurveysByNpi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{npi}/surveys-with-sentiment-analysis-by-npi\n  method: post\n  operationId: GetSurveysWithAnalysisByNpi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{npi}/totals-by-npi\n  method: get\n  operationId: GetTotalsByNpi\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{providerId}/appeals-comments\n  method: get\n  operationId: GetAppealsComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{providerId}/aspects/surveys\n  method: get\n  operationId: GetAspectSurveysByProviderId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{providerId}/schema\n  method: get\n  operationId: GetSchemaByProviderId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{providerId}/subtotals\n  method: get\n  operationId: GetSubTotalsByProviderId\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{providerId}/surveys\n  method: get\n  operationId: GetSurveysByProviderId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{providerId}/surveys-with-sentiment-analysis\n  method: post\n  operationId: GetSurveysWithAnalysisByProviderId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{providerId}/totals\n  method: get\n  operationId: GetTotalsByProviderId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rollups\n  method: get\n  operationId: GetAllRollups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rollups/{groupId}\n  method: get\n  operationId: GetRollupById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rollups/{groupId}/reviews\n  method: get\n  operationId: GetRollupWithPagedComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /warmup\n  method: get\n  operationId: Warmup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{clientId}/{marketId}/archivedconversations/by-agent\n  method: get\n  operationId: ArchivedConversationsByAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/{clientId}/{marketId}/archivedconversations/by-queue\n  method: get\n  operationId: ArchivedConversationsByQueue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{clientId}/{marketId}/formfills/descriptions/all\n  method: get\n  operationId: GetAllFormFillDescriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{clientId}/{marketId}/formfills/review/{formFillId}\n  method: post\n  operationId: MarkAsReviewed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/{marketId}/formfills/unreviewed/{descriptionId}\n\
  \  method: get\n  operationId: GetUnreviewedFormFillsByDescriptionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{clientId}/{marketId}/queue/{queueId}\n  method: get\n  operationId: GetQueueById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{clientId}/{marketId}/queues\n  method: get\n  operationId: GetAllQueues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/{clientId}/{marketId}/analytics/conversation-history/by-agent\n  method: get\n  operationId: GetConversationHistoryByAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/{clientId}/{marketId}/analytics/conversation-history/by-queue\n\
  \  method: get\n  operationId: GetConversationHistoryByQueue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{clientId}/{marketId}/queues/{queueId}/cannedResponses\n  method: get\n  operationId: GetQueueCannedResponses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{clientId}/{marketEntityId}/{profileId}/search/all\n  method: get\n  operationId: GetSearchAllWithProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{clientId}/{marketEntityId}/{profileId}/search/filteroptions\n  method: get\n  operationId: GetAllFiltersWithProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /{clientId}/{marketEntityId}/{profileId}/sitemap\n  method: get\n  operationId: GenerateSitemapByMarketId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/loyal-health/agentic-access/loyal-health-agentic-access.yml
summary_line: 53 operations · 3 acting
tags:
- Healthcare
- Patient Engagement
- Digital Platform
- Data Management
- Scheduling
---
