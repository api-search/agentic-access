---
acting_count: 35
action_class_counts:
  acting: 35
  connected: 49
api_specs:
- filename: hollyhr-com-org-units-api-openapi.yml
  format: yaml
  label: HollyHR Org Units API
  slug: hollyhr-com-org-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-org-units-api-openapi.yml
- filename: hollyhr-com-people-api-openapi.yml
  format: yaml
  label: HollyHR People API
  slug: hollyhr-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-people-api-openapi.yml
- filename: hollyhr-com-time-off-api-openapi.yml
  format: yaml
  label: HollyHR Time Off API
  slug: hollyhr-com-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-time-off-api-openapi.yml
- filename: hollyhr-com-webhooks-api-openapi.yml
  format: yaml
  label: HollyHR Webhooks API
  slug: hollyhr-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-webhooks-api-openapi.yml
- filename: hollyhr-com-working-patterns-api-openapi.yml
  format: yaml
  label: HollyHR Working Patterns API
  slug: hollyhr-com-working-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-working-patterns-api-openapi.yml
- filename: hollyhr-com-custom-fields-api-openapi.yml
  format: yaml
  label: HollyHR Custom Fields API
  slug: hollyhr-com-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-custom-fields-api-openapi.yml
- filename: hollyhr-com-documents-api-openapi.yml
  format: yaml
  label: HollyHR Documents API
  slug: hollyhr-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-documents-api-openapi.yml
- filename: hollyhr-com-employers-api-openapi.yml
  format: yaml
  label: HollyHR Employers API
  slug: hollyhr-com-employers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-employers-api-openapi.yml
- filename: hollyhr-com-exports-api-openapi.yml
  format: yaml
  label: HollyHR Exports API
  slug: hollyhr-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-exports-api-openapi.yml
- filename: hollyhr-com-integrations-api-openapi.yml
  format: yaml
  label: HollyHR Integrations API
  slug: hollyhr-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-integrations-api-openapi.yml
- filename: hollyhr-com-meta-api-openapi.yml
  format: yaml
  label: HollyHR Meta API
  slug: hollyhr-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-meta-api-openapi.yml
- filename: hollyhr-com-organisation-api-openapi.yml
  format: yaml
  label: HollyHR Organisation API
  slug: hollyhr-com-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-organisation-api-openapi.yml
- filename: hollyhr-com-provider-mappings-api-openapi.yml
  format: yaml
  label: HollyHR Provider Mappings API
  slug: hollyhr-com-provider-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-provider-mappings-api-openapi.yml
- filename: hollyhr-com-reference-data-api-openapi.yml
  format: yaml
  label: HollyHR Reference Data API
  slug: hollyhr-com-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-reference-data-api-openapi.yml
consequence_counts:
  read: 49
  safety-critical: 1
  write: 34
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: HollyHR Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /webhooks/{webhookId}
operation_count: 84
overview: 'HollyHR exposes 84 API operations that an AI agent could call, of which 35 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 49 read, 34 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HollyHR
provider_slug: hollyhr-com
slug: hollyhr-com-agentic-access
source_filename: hollyhr-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/hollyhr-com-custom-fields-api-openapi.yml, openapi/hollyhr-com-documents-api-openapi.yml,\n  openapi/hollyhr-com-employers-api-openapi.yml, openapi/hollyhr-com-exports-api-openapi.yml,\n  openapi/hollyhr-com-integrations-api-openapi.yml, openapi/hollyhr-com-meta-api-openapi.yml,\n  openapi/hollyhr-com-org-units-api-openapi.yml, openapi/hollyhr-com-organisation-api-openapi.yml,\n  openapi/hollyhr-com-people-api-openapi.yml, openapi/hollyhr-com-provider-mappings-api-openapi.yml,\n  openapi/hollyhr-com-reference-data-api-openapi.yml, openapi/hollyhr-com-time-off-api-openapi.yml,\n  openapi/hollyhr-com-webhooks-api-openapi.yml, openapi/hollyhr-com-working-patterns-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\n\
  summary:\n  operations: 84\n  by_action_class:\n    connected: 49\n    acting: 35\n  by_consequence:\n    read: 49\n    write: 34\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /custom-fields\n  method: get\n  operationId: listCustomFieldDefinitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{personId}/custom-fields\n  method: get\n  operationId: getPersonCustomFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{personId}/custom-fields\n  method: patch\n  operationId: updatePersonCustomFields\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /documents\n  method: get\n  operationId: listDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{documentId}\n  method: get\n  operationId: getDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employers\n  method: get\n  operationId: listEmployers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employers\n  method: post\n  operationId: createEmployer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /employers/{employerId}\n  method: get\n  operationId: getEmployer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employers/{employerId}\n  method: patch\n  operationId: updateEmployer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payroll-readiness-export\n  method: get\n  operationId: getPayrollReadinessExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payroll-changes-export\n  method: get\n  operationId: getPayrollChangesExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integration-readiness\n  method: get\n  operationId: getIntegrationReadiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: getApiPrincipal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata\n  method: get\n  operationId: getApiMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org-units\n  method: get\n  operationId: listOrgUnits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org-units\n  method: post\n  operationId: createOrgUnit\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org-units/{orgUnitId}\n  method: get\n  operationId: getOrgUnit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org-units/{orgUnitId}\n  method: patch\n  operationId: updateOrgUnit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org-units/{orgUnitId}\n  method: delete\n  operationId: archiveOrgUnit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org-units/{orgUnitId}/reactivate\n  method: post\n  operationId: reactivateOrgUnit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organisation\n  method: get\n  operationId: getOrganisation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organisation/locations\n  method: get\n  operationId: listOrganisationLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /people\n  method: get\n  operationId: listPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people\n  method: post\n  operationId: createPerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people/{personId}\n  method: get\n  operationId: getPerson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{personId}\n  method: patch\n  operationId: updatePerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people/{personId}/personal\n  method: get\n  operationId: getPersonPersonalProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{personId}/avatar\n  method: get\n  operationId: getPersonAvatar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{personId}/org-links\n  method: get\n  operationId: getPersonOrgLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{personId}/custom-fields\n  method: get\n  operationId: getPersonCustomFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{personId}/custom-fields\n  method: patch\n  operationId: updatePersonCustomFields\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people/{personId}/time-off-balance\n  method: get\n  operationId: getPersonTimeOffBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{personId}/time-off-balance/ledger\n  method: get\n  operationId: listPersonLeaveBalanceLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{personId}/time-off-balance/adjustments\n\
  \  method: post\n  operationId: createPersonLeaveBalanceAdjustment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people/{personId}/end\n  method: post\n  operationId: endPerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people/{personId}/reactivate\n  method: post\n  operationId: reactivatePerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /people/{personId}/employment\n  method: get\n  operationId: getPersonEmployment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{personId}/employment\n  method: patch\n  operationId: updatePersonEmployment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people/{personId}/employment-history\n  method: get\n  operationId: listPersonEmploymentHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{personId}/employment-history\n  method: post\n  operationId: createPersonEmploymentHistory\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people/{personId}/employment-history/{historyId}\n  method: get\n  operationId: getPersonEmploymentHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{personId}/employment-history/{historyId}\n  method: patch\n  operationId: updatePersonEmploymentHistory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider-mappings\n  method: get\n  operationId: listProviderMappings\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference/countries\n  method: get\n  operationId: listReferenceCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference/statuses\n  method: get\n  operationId: listReferenceProfileStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference/work-types\n  method: get\n  operationId: listReferenceWorkTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference/work-places\n  method: get\n  operationId: listReferenceWorkPlaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference/time-off-statuses\n  method: get\n  operationId: listReferenceTimeOffStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference/time-off-categories\n  method: get\n  operationId: listReferenceTimeOffCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference/time-off-categories\n  method: post\n  operationId: createTimeOffCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reference/time-off-categories/{categoryId}\n  method:\
  \ get\n  operationId: getTimeOffCategory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference/time-off-categories/{categoryId}\n  method: patch\n  operationId: updateTimeOffCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reference/time-off-categories/{categoryId}\n  method: delete\n  operationId: archiveTimeOffCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reference/document-types\n  method:\
  \ get\n  operationId: listReferenceDocumentTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{personId}/time-off-balance\n  method: get\n  operationId: getPersonTimeOffBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{personId}/time-off-balance/ledger\n  method: get\n  operationId: listPersonLeaveBalanceLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{personId}/time-off-balance/adjustments\n  method: post\n  operationId: createPersonLeaveBalanceAdjustment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /time-off\n  method: get\n  operationId: listTimeOff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /time-off\n  method: post\n  operationId: createTimeOff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /time-off/who-is-out\n  method: get\n  operationId: listWhoIsOut\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /time-off/{timeOffId}\n  method: get\n  operationId: getTimeOff\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /time-off/{timeOffId}\n  method: patch\n  operationId: updateTimeOff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /time-off/{timeOffId}/approve\n  method: post\n  operationId: approveTimeOff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /time-off/{timeOffId}/decline\n  method: post\n  operationId: declineTimeOff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /time-off/{timeOffId}/cancel\n  method: post\n  operationId: cancelTimeOff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /time-off/settings\n  method: get\n  operationId: getTimeOffSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /time-off/settings\n  method: patch\n  operationId: updateTimeOffSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public-holidays\n  method: get\n  operationId: listPublicHolidays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhookId}\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhookId}\n  method: patch\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhookId}\n  method: delete\n  operationId: disableWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /webhooks/{webhookId}/rotate-secret\n  method: post\n  operationId: rotateWebhookSecret\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhookId}/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhookId}/deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhookId}/health\n  method: get\n  operationId: getWebhookHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhookId}/deliveries/{deliveryId}\n  method: get\n  operationId: getWebhookDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhookId}/deliveries/{deliveryId}/redeliver\n  method: post\n  operationId: redeliverWebhookDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /working-patterns\n  method: get\n  operationId: listWorkingPatterns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /working-patterns\n  method: post\n  operationId: createWorkingPattern\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /working-patterns/{workingPatternId}\n  method: get\n  operationId: getWorkingPattern\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /working-patterns/{workingPatternId}\n  method: patch\n  operationId: updateWorkingPattern\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /working-patterns/{workingPatternId}\n  method: delete\n  operationId: archiveWorkingPattern\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hollyhr-com/agentic-access/hollyhr-com-agentic-access.yml
summary_line: 84 operations · 35 acting · 1 human-in-the-loop
tags:
- Human Resources
- Software-as-a-Service
- United Kingdom
- Small Business
- Payroll
---
