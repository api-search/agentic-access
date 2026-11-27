---
acting_count: 135
action_class_counts:
  acting: 135
  connected: 209
api_specs:
- filename: csiro-aahl-api-openapi.yml
  format: yaml
  label: CSIRO AAHL API
  slug: csiro-aahl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-aahl-api-openapi.yml
- filename: csiro-api-v2-admin-api-openapi.yml
  format: yaml
  label: CSIRO Api-V2 Admin API
  slug: csiro-api-v2-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-api-v2-admin-api-openapi.yml
- filename: csiro-api-v2-authentication-api-openapi.yml
  format: yaml
  label: CSIRO Api-V2 Authentication API
  slug: csiro-api-v2-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-api-v2-authentication-api-openapi.yml
- filename: csiro-api-v2-casda-observations-api-openapi.yml
  format: yaml
  label: CSIRO Api-V2 Casda Observations API
  slug: csiro-api-v2-casda-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-api-v2-casda-observations-api-openapi.yml
- filename: csiro-api-v2-collections-api-openapi.yml
  format: yaml
  label: CSIRO Api-V2 Collections API
  slug: csiro-api-v2-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-api-v2-collections-api-openapi.yml
- filename: csiro-api-v2-dna-sequence-collections-api-openapi.yml
  format: yaml
  label: CSIRO Api-V2 DNA Sequence Collections API
  slug: csiro-api-v2-dna-sequence-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-api-v2-dna-sequence-collections-api-openapi.yml
- filename: csiro-api-v2-supporting-data-api-openapi.yml
  format: yaml
  label: CSIRO Api-V2 Supporting Data API
  slug: csiro-api-v2-supporting-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-api-v2-supporting-data-api-openapi.yml
- filename: csiro-api-v2-user-profile-api-openapi.yml
  format: yaml
  label: CSIRO Api-V2 User Profile API
  slug: csiro-api-v2-user-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-api-v2-user-profile-api-openapi.yml
- filename: csiro-api-v2-user-tasks-api-openapi.yml
  format: yaml
  label: CSIRO Api-V2 User Tasks API
  slug: csiro-api-v2-user-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-api-v2-user-tasks-api-openapi.yml
- filename: csiro-atnf-api-openapi.yml
  format: yaml
  label: CSIRO ATNF API
  slug: csiro-atnf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-atnf-api-openapi.yml
- filename: csiro-casda-api-openapi.yml
  format: yaml
  label: CSIRO CASDA API
  slug: csiro-casda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-casda-api-openapi.yml
- filename: csiro-collection-browse-api-openapi.yml
  format: yaml
  label: CSIRO Collection Browse API
  slug: csiro-collection-browse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-collection-browse-api-openapi.yml
- filename: csiro-collection-data-api-openapi.yml
  format: yaml
  label: CSIRO Collection Data API
  slug: csiro-collection-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-collection-data-api-openapi.yml
- filename: csiro-collection-download-api-openapi.yml
  format: yaml
  label: CSIRO Collection Download API
  slug: csiro-collection-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-collection-download-api-openapi.yml
- filename: csiro-collection-search-api-openapi.yml
  format: yaml
  label: CSIRO Collection Search API
  slug: csiro-collection-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-collection-search-api-openapi.yml
- filename: csiro-external-systems-api-openapi.yml
  format: yaml
  label: CSIRO External Systems API
  slug: csiro-external-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-external-systems-api-openapi.yml
- filename: csiro-licence-api-openapi.yml
  format: yaml
  label: CSIRO Licence API
  slug: csiro-licence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-licence-api-openapi.yml
- filename: csiro-orcid-api-openapi.yml
  format: yaml
  label: CSIRO ORCID API
  slug: csiro-orcid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-orcid-api-openapi.yml
- filename: csiro-specimen-images-api-openapi.yml
  format: yaml
  label: CSIRO Specimen Images API
  slug: csiro-specimen-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-specimen-images-api-openapi.yml
- filename: csiro-ui-display-api-openapi.yml
  format: yaml
  label: CSIRO UI Display API
  slug: csiro-ui-display-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csiro/openapi/csiro-ui-display-api-openapi.yml
consequence_counts:
  physical: 3
  read: 209
  write: 132
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CSIRO Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v2/admin/sendUnpublishedNotifications
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v2/collection/{id}/withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v2/collections/{id}/changeCollaborators
operation_count: 344
overview: 'CSIRO exposes 344 API operations that an AI agent could call, of which 135 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 209 read, 132 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CSIRO
provider_slug: csiro
slug: csiro-agentic-access
source_filename: csiro-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/csiro-aahl-api-openapi.yml, openapi/csiro-api-v2-admin-api-openapi.yml, openapi/csiro-api-v2-authentication-api-openapi.yml,\n  openapi/csiro-api-v2-casda-observations-api-openapi.yml, openapi/csiro-api-v2-collections-api-openapi.yml,\n  openapi/csiro-api-v2-dna-sequence-collections-api-openapi.yml, openapi/csiro-api-v2-supporting-data-api-openapi.yml,\n  openapi/csiro-api-v2-user-profile-api-openapi.yml, openapi/csiro-api-v2-user-tasks-api-openapi.yml,\n  openapi/csiro-atnf-api-openapi.yml, openapi/csiro-casda-api-openapi.yml, openapi/csiro-collection-browse-api-openapi.yml,\n  openapi/csiro-collection-data-api-openapi.yml, openapi/csiro-collection-download-api-openapi.yml,\n  openapi/csiro-collection-search-api-openapi.yml, openapi/csiro-external-systems-api-openapi.yml,\n  openapi/csiro-licence-api-openapi.yml, openapi/csiro-orcid-api-openapi.yml, openapi/csiro-specimen-images-api-openapi.yml,\n  openapi/csiro-ui-display-api-openapi.yml\n\
  description: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 344\n  by_action_class:\n    connected: 209\n    acting: 135\n  by_consequence:\n    read: 209\n    write: 132\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /ws/v2/domains/aahlMicroscopyImages/search\n  method: get\n  operationId: getAahlResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ws/v2/domains/aahlMicroscopyImages/fields\n  method: get\n  operationId: getFields_2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/user/{id}\n  method: get\n  operationId:\
  \ getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/user/{id}\n  method: put\n  operationId: updateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/updateForCode\n  method: put\n  operationId: updateForCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/systemTasks/{taskId}/retry\n  method: put\n  operationId: manualRetry\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/systemTasks/schedule\n  method: put\n  operationId: scheduleTasks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/systemTasks/queue/unpause\n  method: put\n  operationId: unpauseQueues\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/systemTasks/queue/pause\n\
  \  method: put\n  operationId: pauseQueues\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/restUsers/{id}\n  method: put\n  operationId: updateRestUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/restUsers/{id}\n  method: delete\n  operationId: deleteRestUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v2/admin/other-users/{id}\n  method: put\n  operationId: updateOtherUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/organisations/{id}\n  method: put\n  operationId: updateOrganisation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/opalProjects/{projectId}/team\n  method: get\n  operationId: getOpalProjectTeam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v2/admin/opalProjects/{projectId}/team\n  method: put\n  operationId: saveOpalProjectTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/lookups/{lookupGroup}\n  method: get\n  operationId: getLookupValues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/lookups/{lookupGroup}\n  method: put\n  operationId: updateLookupValue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v2/admin/lookups/{lookupGroup}\n  method: post\n  operationId: createLookupValue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/lookups/{lookupGroup}\n  method: delete\n  operationId: deleteLookupValue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/licences/{id}\n  method: put\n  operationId: updateLicence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/licences/{id}\n  method: delete\n  operationId: deleteLicence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/featuredCollections\n  method: put\n  operationId: updateFeaturedCollections\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/externalsystems/{id}\n  method: put\n  operationId: updateSystemTag\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/collections/{id}/singlefolder\n  method: put\n  operationId: setSingleFolderCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/collections/{id}/s3Access\n  method: put\n  operationId: addS3DepositorBucketAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/collections/{dataCollectionId}/regenerateChecksum\n\
  \  method: put\n  operationId: regenerateChecksum\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/collections/{dataCollectionId}/permitted-users\n  method: put\n  operationId: updatePermittedUsers_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/collections/updateCasdaDois\n  method: put\n  operationId: updateCasdaDois\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/collections/contact/{dataCollectionId}\n  method: put\n  operationId: updateContactForCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/collection/{id}/updateDoiMetadata\n  method: put\n  operationId: updateDoiMetaData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/collection/{id}/rightsStatement\n  method: put\n  operationId: updateRightsStatement\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/collection/{id}/mintProgressDoi\n  method: put\n  operationId: mintProgressDoi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/collection/{id}/interval\n  method: put\n  operationId: updateProgressiveDoiInterval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v2/admin/collection/{id}/externalSystems\n  method: put\n  operationId: updateExternalSystems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/{recordType}/index\n  method: post\n  operationId: indexRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/user\n  method: post\n  operationId: createUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/systemTasks/{taskId}/move/{destQueue}\n  method: post\n  operationId: moveSystemTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/sendUnpublishedNotifications\n  method: post\n  operationId: sendUnpublishedNotifications\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/restUsers\n  method: get\n  operationId:\
  \ getRestUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/restUsers\n  method: post\n  operationId: createRestUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/queue/workers/{taskQueue}/suspend\n  method: post\n  operationId: suspendWorker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/queue/workers/{taskQueue}/resume\n  method: post\n  operationId: resumeWorker\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/queue/workers/suspend\n  method: post\n  operationId: suspendAllWorkers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/queue/workers/resume\n  method: post\n  operationId: resumeAllWorkers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v2/admin/organisations\n  method: get\n  operationId: getOrganisationsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/organisations\n  method: post\n  operationId: createOrganisation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/organisations/updateROR\n  method: post\n  operationId: updateOrgsWithRORId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /api/v2/admin/licences\n  method: post\n  operationId: createLicence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/irpUpdate\n  method: post\n  operationId: updateIrpHierarchy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/impersonate\n  method: post\n  operationId: impersonateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/forCodes\n  method: post\n  operationId: updateResearchFieldCodesForYear\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/forCodes/updateMapping\n  method: post\n  operationId: uploadForCodeMappings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/forCodes/collection/updateMapping\n  method: post\n  operationId: uploadForCodeMappingsForCollections\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/facilities/save\n  method: post\n  operationId: saveFacility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/externalsystems\n  method: post\n  operationId: createNewSystemTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/datacollection/{collectionId}/index\n\
  \  method: post\n  operationId: indexDataCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/csiroStaffUpdate\n  method: post\n  operationId: updateCsiroStaff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/collections/{id}/thumbnails\n  method: post\n  operationId: regenerateThumbnails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/collections/{id}/thumbnails\n  method: delete\n  operationId: deleteThumbnails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/collection/{id}/unblock\n  method: post\n  operationId: unblockCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/collection/{id}/block\n  method: post\n  operationId: blockCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/andsPid/update/{handlePartA}/{handlePartB}\n  method: post\n  operationId: updateAndsPid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/andsPid/mint\n  method: post\n  operationId: createAndsPid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/andsPid/add/{handlePartA}/{handlePartB}\n\
  \  method: post\n  operationId: addAndsPid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/systemTasks\n  method: get\n  operationId: getSystemTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/systemTasks/queue\n  method: get\n  operationId: getQueueStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/recordTypes\n  method: get\n  operationId: getRecordTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v2/admin/queue/workflow-executions\n  method: get\n  operationId: getWorkflowExecutions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/queue/workers\n  method: get\n  operationId: getWorkerStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/queue/workers/{taskQueue}\n  method: get\n  operationId: getWorkerStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/queue/namespaces\n  method: get\n  operationId: getNamespaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/orgNodes/{buNodeCode}/teams\n\
  \  method: get\n  operationId: getTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/orgNodes/{buNodeCode}/projects\n  method: get\n  operationId: getProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/opalProjects\n  method: get\n  operationId: getOpalProjectsForUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/opalProjects/{userId}\n  method: get\n  operationId: getOpalProjectsForSpecifiedUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/lookups\n  method: get\n  operationId: getLookupGroupNames\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/licences/{type}\n  method: get\n  operationId: getLicenceList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/globus/collections\n  method: get\n  operationId: getGlobusCollectionList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/globus/collections/{id}\n  method: get\n  operationId: getGlobusCollectionById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/globus/collections/{id}\n  method: delete\n  operationId: deleteGlobusCollectionById\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/facility/{type}\n  method: get\n  operationId: getFacilities_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/collections/{fedoraId}/versions\n  method: get\n  operationId: getCollectionsMatchingFedoraId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/collection\n  method: get\n  operationId: getCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/collection/{id}\n\
  \  method: get\n  operationId: getCollection_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/checkPawsey\n  method: get\n  operationId: checkPawsey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/andsPid/{handlePartA}/{handlePartB}\n  method: get\n  operationId: getAndPid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/andsPid/manageAndsPid\n  method: get\n  operationId: manageAndPid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/adoreport\n  method: get\n  operationId: generateAdoReport\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/adoreport/{dataCollectionCommonId}\n  method: get\n  operationId: generateAdoReport_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/globus/dap/collections\n  method: delete\n  operationId: deleteGlobusCollections\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/facilities/{type}/{key}/delete\n  method: delete\n  operationId: deleteFacility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/collections/templates\n  method: delete\n  operationId: deleteNamelessTemplateCollections\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/andsPid/{handlePartA}/{handlePartB}/{index}\n  method: delete\n  operationId: deleteAndsPid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/authentication/opal\n  method: get\n  operationId: authenticateOpalUser\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/casda/observation/{sbid}/{projectCode}/quality/released\n  method: get\n  operationId: getReleasedObservationQuality\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/casda/observation/{sbid}/{projectCode}/quality/released\n  method: post\n  operationId: saveReleasedQuality\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/casda/observation/metadata\n  method: get\n  operationId: searchObservationMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/system/collections/{id}\n  method: get\n  operationId: getCollectionForSystemUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/system/collections/{id}\n  method: put\n  operationId: saveCollectionBySystemUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (96 KB total) ---\n# Full source: https://artifacts.apis.io/csiro/agentic-access/csiro-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/csiro/agentic-access/csiro-agentic-access.yml
summary_line: 344 operations · 135 acting
tags:
- Company
- Government
- Science
- Research
- Australia
- Open Data
- Research Data
---
