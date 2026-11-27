---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 55
api_specs:
- filename: commonelements-com-aggregates-and-compliance-api-openapi.yml
  format: yaml
  label: Common Elements Aggregates and compliance API
  slug: commonelements-com-aggregates-and-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-aggregates-and-compliance-api-openapi.yml
- filename: commonelements-com-association-resources-api-openapi.yml
  format: yaml
  label: Common Elements Association resources API
  slug: commonelements-com-association-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-association-resources-api-openapi.yml
- filename: commonelements-com-associations-api-openapi.yml
  format: yaml
  label: Common Elements Associations API
  slug: commonelements-com-associations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-associations-api-openapi.yml
- filename: commonelements-com-bulk-delivery-api-openapi.yml
  format: yaml
  label: Common Elements Bulk delivery API
  slug: commonelements-com-bulk-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-bulk-delivery-api-openapi.yml
- filename: commonelements-com-bulk-export-api-openapi.yml
  format: yaml
  label: Common Elements Bulk export API
  slug: commonelements-com-bulk-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-bulk-export-api-openapi.yml
- filename: commonelements-com-change-feed-api-openapi.yml
  format: yaml
  label: Common Elements Change feed API
  slug: commonelements-com-change-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-change-feed-api-openapi.yml
- filename: commonelements-com-cross-association-collections-api-openapi.yml
  format: yaml
  label: Common Elements Cross-association collections API
  slug: commonelements-com-cross-association-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-cross-association-collections-api-openapi.yml
- filename: commonelements-com-dataset-catalog-api-openapi.yml
  format: yaml
  label: Common Elements Dataset catalog API
  slug: commonelements-com-dataset-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-dataset-catalog-api-openapi.yml
- filename: commonelements-com-meta-api-openapi.yml
  format: yaml
  label: Common Elements Meta API
  slug: commonelements-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-meta-api-openapi.yml
- filename: commonelements-com-professionals-and-licenses-api-openapi.yml
  format: yaml
  label: Common Elements Professionals and licenses API
  slug: commonelements-com-professionals-and-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-professionals-and-licenses-api-openapi.yml
- filename: commonelements-com-statutes-api-openapi.yml
  format: yaml
  label: Common Elements Statutes API
  slug: commonelements-com-statutes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-statutes-api-openapi.yml
- filename: commonelements-com-vendors-api-openapi.yml
  format: yaml
  label: Common Elements Vendors API
  slug: commonelements-com-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonelements-com/openapi/commonelements-com-vendors-api-openapi.yml
consequence_counts:
  read: 55
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Common Elements Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 61
overview: 'Common Elements exposes 61 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 55 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Common Elements
provider_slug: commonelements-com
slug: commonelements-com-agentic-access
source_filename: commonelements-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/commonelements-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 61\n  by_action_class:\n    connected: 55\n    acting: 6\n  by_consequence:\n    read: 55\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/datasets\n  method: get\n  operationId: datasetsCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}/datasets\n  method: get\n  operationId: datasetsAssociationIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/changes\n  method: get\n  operationId: changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changes/summary\n  method: get\n  operationId: changesSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/lookup\n  method: get\n  operationId: associationsLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/match\n  method: get\n  operationId: associationsMatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/by-address\n  method: get\n  operationId: associationsByAddress\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/nearby\n  method: get\n  operationId: associationsNearby\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}/risk\n  method: get\n  operationId: associationsRisk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}/building-safety\n  method: get\n  operationId: associationsBuildingSafety\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}/vendors\n  method: get\n  operationId: associationsVendors\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}\n  method: get\n  operationId: associationsDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}/officers\n  method: get\n  operationId: associationsOfficers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}/management\n  method: get\n  operationId: associationsManagement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}/buildings\n  method: get\n  operationId: associationsBuildings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/statutes/search\n  method: get\n  operationId: statutesSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/statutes/by-state\n  method: get\n  operationId: statutesByState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/statutes/sections/{id}\n  method: get\n  operationId: statutesSectionDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/vendors\n  method: get\n  operationId: vendorsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/vendors/{id}\n  method: get\n  operationId:\
  \ vendorsDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/vendors/{id}/reviews\n  method: get\n  operationId: vendorsReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/licenses/verify\n  method: get\n  operationId: licensesVerify\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/professionals/search\n  method: get\n  operationId: professionalsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/professionals/{id}\n  method: get\n  operationId: professionalsDetail\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/professionals/{id}/associations\n  method: get\n  operationId: professionalsAssociations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/geo/state-summary\n  method: get\n  operationId: geoStateSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compliance/scan\n  method: post\n  operationId: complianceScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/export/{resource}\n  method: get\n  operationId: export\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/changes\n  method: get\n  operationId: exportChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}/parcels\n  method: get\n  operationId: resourceAssociationParcels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}/structures\n  method: get\n  operationId: resourceAssociationStructures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}/permits\n  method: get\n  operationId: resourceAssociationPermits\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}/violations\n  method: get\n  operationId: resourceAssociationViolations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}/hazards\n  method: get\n  operationId: resourceAssociationHazards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}/insurance\n  method: get\n  operationId: resourceAssociationInsurance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}/legal\n  method: get\n  operationId: resourceAssociationLegal\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}/financials\n  method: get\n  operationId: resourceAssociationFinancials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}/governance\n  method: get\n  operationId: resourceAssociationGovernance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/associations/{id}/documents\n  method: get\n  operationId: resourceAssociationDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/storm-events\n  method: get\n  operationId: resourceCollectionStormEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insurance/carriers\n  method: get\n  operationId: resourceCollectionInsuranceCarriers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insurance/rate-filings\n  method: get\n  operationId: resourceCollectionRateFilings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/legal/cases\n  method: get\n  operationId: resourceCollectionLegalCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/complaints\n  method: get\n  operationId: resourceCollectionComplaints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/deliveries/datasets\n  method: get\n  operationId: deliveriesCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deliveries\n  method: post\n  operationId: deliveriesCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/deliveries\n  method: get\n  operationId: deliveriesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deliveries/{id}\n  method: get\n  operationId: deliveriesStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deliveries/{id}\n  method: delete\n  operationId: deliveriesCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/deliveries/{id}/download\n  method: get\n  operationId: deliveriesDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deliveries/schedules\n  method: post\n  operationId: deliveriesSchedulesCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/deliveries/schedules\n  method: get\n  operationId: deliveriesSchedulesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deliveries/schedules/{id}\n  method: get\n  operationId: deliveriesScheduleDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deliveries/schedules/{id}\n  method: patch\n  operationId: deliveriesScheduleUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/deliveries/schedules/{id}\n  method: delete\n  operationId: deliveriesScheduleDelete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/openapi\n  method: get\n  operationId: getOpenApiDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/meta\n  method: get\n  operationId: getMetaIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/meta/status\n  method: get\n  operationId: getApiStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/meta/usage\n  method: get\n  operationId: getKeyUsage\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/meta/dictionary\n  method: get\n  operationId: getDataDictionary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/meta/sandbox\n  method: get\n  operationId: getSandboxManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/commonelements-com/agentic-access/commonelements-com-agentic-access.yml
summary_line: 61 operations · 6 acting
tags:
- Company
- HOA
- Community Associations
- Real Estate
- PropTech
- Property Data
- Compliance
- Flood Risk
---
