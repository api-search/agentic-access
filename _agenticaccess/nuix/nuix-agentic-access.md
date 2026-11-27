---
acting_count: 128
action_class_counts:
  acting: 128
  connected: 113
api_specs:
- filename: nuix-case-api-openapi.yml
  format: yaml
  label: Nuix Case API
  slug: nuix-case-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-case-api-openapi.yml
- filename: nuix-collection-and-survey-api-openapi.yml
  format: yaml
  label: Nuix Collection and Survey API
  slug: nuix-collection-and-survey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-collection-and-survey-api-openapi.yml
- filename: nuix-collection-configuration-api-openapi.yml
  format: yaml
  label: Nuix Collection Configuration API
  slug: nuix-collection-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-collection-configuration-api-openapi.yml
- filename: nuix-computer-api-openapi.yml
  format: yaml
  label: Nuix Computer API
  slug: nuix-computer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-computer-api-openapi.yml
- filename: nuix-computer-configuration-api-openapi.yml
  format: yaml
  label: Nuix Computer Configuration API
  slug: nuix-computer-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-computer-configuration-api-openapi.yml
- filename: nuix-custodian-api-openapi.yml
  format: yaml
  label: Nuix Custodian API
  slug: nuix-custodian-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-custodian-api-openapi.yml
- filename: nuix-group-api-openapi.yml
  format: yaml
  label: Nuix Group API
  slug: nuix-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-group-api-openapi.yml
- filename: nuix-job-api-openapi.yml
  format: yaml
  label: Nuix Job API
  slug: nuix-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-job-api-openapi.yml
- filename: nuix-log-api-openapi.yml
  format: yaml
  label: Nuix Log API
  slug: nuix-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-log-api-openapi.yml
- filename: nuix-target-api-openapi.yml
  format: yaml
  label: Nuix Target API
  slug: nuix-target-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-target-api-openapi.yml
- filename: nuix-utility-api-openapi.yml
  format: yaml
  label: Nuix Utility API
  slug: nuix-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-utility-api-openapi.yml
- filename: nuix-access-api-openapi.yml
  format: yaml
  label: Nuix Access API
  slug: nuix-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-access-api-openapi.yml
- filename: nuix-analysis-api-openapi.yml
  format: yaml
  label: Nuix Analysis API
  slug: nuix-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-analysis-api-openapi.yml
- filename: nuix-culling-api-openapi.yml
  format: yaml
  label: Nuix Culling API
  slug: nuix-culling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-culling-api-openapi.yml
- filename: nuix-export-api-openapi.yml
  format: yaml
  label: Nuix Export API
  slug: nuix-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-export-api-openapi.yml
- filename: nuix-inventory-api-openapi.yml
  format: yaml
  label: Nuix Inventory API
  slug: nuix-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-inventory-api-openapi.yml
- filename: nuix-licensing-api-openapi.yml
  format: yaml
  label: Nuix Licensing API
  slug: nuix-licensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-licensing-api-openapi.yml
- filename: nuix-monitoring-api-openapi.yml
  format: yaml
  label: Nuix Monitoring API
  slug: nuix-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-monitoring-api-openapi.yml
- filename: nuix-processing-api-openapi.yml
  format: yaml
  label: Nuix Processing API
  slug: nuix-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-processing-api-openapi.yml
- filename: nuix-resources-api-openapi.yml
  format: yaml
  label: Nuix Resources API
  slug: nuix-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-resources-api-openapi.yml
- filename: nuix-scripting-api-openapi.yml
  format: yaml
  label: Nuix Scripting API
  slug: nuix-scripting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-scripting-api-openapi.yml
- filename: nuix-search-api-openapi.yml
  format: yaml
  label: Nuix Search API
  slug: nuix-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-search-api-openapi.yml
- filename: nuix-system-api-openapi.yml
  format: yaml
  label: Nuix System API
  slug: nuix-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuix/openapi/nuix-system-api-openapi.yml
consequence_counts:
  read: 113
  write: 128
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nuix Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 241
overview: 'Nuix exposes 241 API operations that an AI agent could call, of which 128 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 113 read and 128 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nuix
provider_slug: nuix
slug: nuix-agentic-access
source_filename: nuix-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/nuix-access-api-openapi.yml, openapi/nuix-analysis-api-openapi.yml, openapi/nuix-case-api-openapi.yml,\n  openapi/nuix-collection-and-survey-api-openapi.yml, openapi/nuix-collection-configuration-api-openapi.yml,\n  openapi/nuix-computer-api-openapi.yml, openapi/nuix-computer-configuration-api-openapi.yml,\n  openapi/nuix-culling-api-openapi.yml, openapi/nuix-custodian-api-openapi.yml, openapi/nuix-export-api-openapi.yml,\n  openapi/nuix-group-api-openapi.yml, openapi/nuix-inventory-api-openapi.yml, openapi/nuix-job-api-openapi.yml,\n  openapi/nuix-licensing-api-openapi.yml, openapi/nuix-log-api-openapi.yml, openapi/nuix-monitoring-api-openapi.yml,\n  openapi/nuix-processing-api-openapi.yml, openapi/nuix-resources-api-openapi.yml, openapi/nuix-scripting-api-openapi.yml,\n  openapi/nuix-search-api-openapi.yml, openapi/nuix-system-api-openapi.yml, openapi/nuix-target-api-openapi.yml,\n  openapi/nuix-utility-api-openapi.yml\n\
  description: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 241\n  by_action_class:\n    acting: 128\n    connected: 113\n  by_consequence:\n    write: 128\n    read: 113\n  human_in_the_loop_required: 0\noperations:\n- path: /authenticatedUsers/login\n  method: put\n  operationId: login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /authenticatedUsers/{username}\n  method: delete\n  operationId: deleteEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/clusterRuns\n  method: get\n  operationId: getClusterRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/domains\n  method: get\n  operationId: getDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/markupSets\n  method: get\n  operationId: getMarkupSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/markupSets\n  method: post\n  operationId: createMarkupSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/markupSet\n  method: get\n  operationId: getMarkupSetDeprecated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/itemTypes\n  method: get\n  operationId: getItemTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/reviewJobs/{reviewJobNameOrGuid}\n  method: get\n  operationId: getReviewJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/reviewJobs/{reviewJobNameOrGuid}\n  method: delete\n  operationId: deleteReviewJob\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/reviewJobs\n  method: get\n  operationId: getFastReviewJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/reviewJobs\n  method: post\n  operationId: createReviewJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/reviewJobs/{reviewJobNameOrGuid}/items\n  method: get\n  operationId: addItemsToReviewJob_1\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/reviewJobs/{reviewJobNameOrGuid}/items\n  method: post\n  operationId: addItemsToReviewJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/batches\n  method: get\n  operationId: getCaseBatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/history\n  method: get\n  operationId: getCaseHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/custodians\n\
  \  method: get\n  operationId: getCustodians\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/custodians\n  method: post\n  operationId: newCustodian\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/custodians/{custodian}\n  method: get\n  operationId: getCustodian_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/custodians/{custodian}\n  method: put\n  operationId: updateCustodian\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/custodians/{custodian}\n  method: delete\n  operationId: deleteCustodian_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/custodians/{custodian}/items\n  method: post\n  operationId: assignCustodianToItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/items/{itemGuid}/custodian\n  method: put\n  operationId:\
  \ assignCustodian\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/items/{itemGuid}/custodian\n  method: delete\n  operationId: unassignCustodian\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/items/{itemGuid}/custodian\n  method: get\n  operationId: getItemCustodian\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/entityTypes\n  method: get\n  operationId: getEntityTypes\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/reviewJobs/{reviewJobNameOrGuid}/tags\n  method: get\n  operationId: getTagsFromReviewJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/reviewJobs/{reviewJobNameOrGuid}/reviewers\n  method: get\n  operationId: getReviewersFromReviewJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/originalExtensions\n  method: get\n  operationId: getOriginalExtensions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/languages\n  method: get\n  operationId: getLanguages\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/investigatorTimeZone\n  method: get\n  operationId: getInvestigatorTimeZone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/investigatorTimeZone\n  method: put\n  operationId: setInvestigatorTimeZone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/markupSet/{markupSetNameOrGuid}\n  method: put\n  operationId: updateMarkupSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/markupSet/{markupSetNameOrGuid}\n  method: post\n  operationId: createMarkupSetDeprecated\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/markupSet/{markupSetNameOrGuid}\n  method: delete\n  operationId: deleteMarkupSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/wordCounts\n  method: post\n  operationId: wordCounts\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/auditSizes\n  method: post\n  operationId: auditSizes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/fileSizes\n  method: post\n  operationId: fileSizes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/itemSizes\n\
  \  method: post\n  operationId: itemSizes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/asyncFunctions/wordCounts\n  method: post\n  operationId: wordCountsAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/familyStatistics\n  method: post\n  operationId: familyStatistics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/asyncFunctions/familyStatistics\n  method: post\n  operationId: familyStatisticsAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/count\n  method: get\n  operationId: count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/count\n  method: post\n  operationId: countPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/items/{itemGuid}/itemText\n  method: get\n  operationId: getItemText\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/items/{itemGuid}/searchHits\n  method: post\n  operationId: getSearchHits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/items/{itemGuid}\n  method: get\n  operationId: getItemByFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/topLevelItems\n  method: get\n  operationId: getTopLevelItemsByCaseId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/items/{itemGuid}/comment\n  method: get\n  operationId: getItemComment\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/items/{itemGuid}/comment\n  method: put\n  operationId: modifyItemComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/itemShingles\n  method: put\n  operationId: getItemsShingles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/cases\n  method: get\n  operationId: listCasesAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v2/cases\n  method: post\n  operationId: createCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/cases/{caseId}\n  method: get\n  operationId: listCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/cases/{id}\n  method: put\n  operationId: modifyCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/cases/{id}\n  method: delete\n  operationId: deleteCase\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/collections\n  method: get\n  operationId: listCaseCollection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/collections\n  method: post\n  operationId: launchCaseCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/collectionsByPath\n  method: post\n  operationId: launchCollectionsByPath\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/collectionsByTarget\n  method: post\n  operationId: launchCollectionsByTarget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/collectionsByConfiguration\n  method: post\n  operationId: launchCollectionsByConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/configurations\n  method: get\n  operationId:\
  \ listConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/configurations\n  method: post\n  operationId: createConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/configurations/{id}\n  method: delete\n  operationId: deleteConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/computers\n  method: post\n  operationId: listComputersByFilter\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/compConfigurations\n  method: get\n  operationId: listComputerConfigsAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/compConfigurations/{confid}\n  method: get\n  operationId: listComputerConfigsOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/itemTags\n  method: post\n  operationId: bulkTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/itemTags\n  method: delete\n  operationId:\
  \ bulkRemoveTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/itemTags\n  method: patch\n  operationId: patchItemTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/tags\n  method: get\n  operationId: getTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/tags\n  method: post\n  operationId: createTagsForCase\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/tags\n  method: delete\n  operationId: deleteTagsForCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/tags\n  method: patch\n  operationId: patchCaseTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/excludedItems\n  method: put\n  operationId: bulkExcludeAsFunction\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/includedItems\n  method: put\n  operationId: bulkIncludeAsFunction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/clusterRuns\n  method: post\n  operationId: createClusterRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /cases/{caseId}/clusterRuns/{clusterRunNameOrGuid}/items\n  method: get\n  operationId: getClusterRunItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/clusterRuns/{clusterRunNameOrGuid}\n  method: delete\n  operationId: deleteClusterRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/bulkSearchers\n  method: post\n  operationId: bulkSearchers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /cases/{caseId}/exclusions\n  method: get\n  operationId: getExclusions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/items/{itemGuid}/customMetadata\n  method: get\n  operationId: getCustomMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/items/{itemGuid}/customMetadata\n  method: put\n  operationId: addCustomMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/items/{itemGuid}/customMetadata\n  method: delete\n  operationId: deleteCustomMetadata\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/itemCustomMetadata\n  method: post\n  operationId: bulkAddCustomMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/itemCustomMetadata\n  method: delete\n  operationId: bulkDeleteCustomMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /cases/{caseId}/itemCustomMetadata\n  method: patch\n  operationId: patchItemCustomMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/tags/{tagName}\n  method: put\n  operationId: renameTagsForCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/items/{itemGuid}/tags\n  method: get\n  operationId: getItemTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /cases/{caseId}/items/{itemGuid}/tags/{tagName}\n  method: put\n  operationId: tagItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/items/{itemGuid}/tags/{tagName}\n  method: delete\n  operationId: removeTagFromItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/itemSets/{itemSetNameOrGuid}\n  method: get\n  operationId: getItemSet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /cases/{caseId}/itemSets/{itemSetNameOrGuid}\n  method: put\n  operationId: renameItemSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/itemSets/{itemSetNameOrGuid}\n  method: delete\n  operationId: deleteItemSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/itemSets\n  method: get\n  operationId: getItemSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/itemSets\n\
  \  method: post\n  operationId: asyncCreateItemSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/itemSets/{itemSetNameOrGuid}/duplicates\n  method: get\n  operationId: getItemSetDuplicates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/itemSets/{itemSetNameOrGuid}/{itemGuid}/duplicates\n  method: get\n  operationId: findItemSetItemDuplicates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/itemSets/{itemSetNameOrGuid}/originals\n  method: get\n  operationId: getOriginals\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/itemSets/{itemSetNameOrGuid}/items\n  method: get\n  operationId: getItemSetItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/itemSets/{itemSetNameOrGuid}/items\n  method: post\n  operationId: addItemsToItemSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/itemSets/{itemSetNameOrGuid}/items\n  method: delete\n  operationId: removeItemsFromItemSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/itemSets/{itemSetNameOrGuid}/items\n  method: patch\n  operationId: patchItemsFromItemSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/itemSets/{itemSetNameOrGuid}/batches\n  method: get\n  operationId: getItemSetBatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/custodians\n  method: get\n  operationId: listCustodians\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n\n\n# --- truncated at 32 KB (69 KB total) ---\n# Full source: https://artifacts.apis.io/nuix/agentic-access/nuix-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/nuix/agentic-access/nuix-agentic-access.yml
summary_line: 241 operations · 128 acting
tags:
- Forensics
- eDiscovery
- Investigations
- Compliance
- Data Processing
- Legal Tech
- Intelligence
---
