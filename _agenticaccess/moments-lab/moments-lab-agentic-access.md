---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 25
api_specs:
- filename: moments-lab-byos-credential-api-openapi.yml
  format: yaml
  label: Moments Lab BYOS Credential API
  slug: moments-lab-byos-credential-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-byos-credential-api-openapi.yml
- filename: moments-lab-event-api-openapi.yml
  format: yaml
  label: Moments Lab Event API
  slug: moments-lab-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-event-api-openapi.yml
- filename: moments-lab-just-index-api-openapi.yml
  format: yaml
  label: Moments Lab Just Index API
  slug: moments-lab-just-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-just-index-api-openapi.yml
- filename: moments-lab-live-recording-api-openapi.yml
  format: yaml
  label: Moments Lab Live recording API
  slug: moments-lab-live-recording-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-live-recording-api-openapi.yml
- filename: moments-lab-media-api-openapi.yml
  format: yaml
  label: Moments Lab Media API
  slug: moments-lab-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-media-api-openapi.yml
- filename: moments-lab-mediahub-api-openapi.yml
  format: yaml
  label: Moments Lab Media Hub API
  slug: moments-lab-mediahub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-mediahub-api-openapi.yml
- filename: moments-lab-mediametadata-api-openapi.yml
  format: yaml
  label: Moments Lab Media Metadata API
  slug: moments-lab-mediametadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-mediametadata-api-openapi.yml
- filename: moments-lab-organisation-api-openapi.yml
  format: yaml
  label: Moments Lab Organisation API
  slug: moments-lab-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-organisation-api-openapi.yml
- filename: moments-lab-program-api-openapi.yml
  format: yaml
  label: Moments Lab Program API
  slug: moments-lab-program-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-program-api-openapi.yml
consequence_counts:
  physical: 2
  read: 25
  safety-critical: 2
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Moments Lab Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /recording/{recording_uid}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /recording/{recording_uid}/stop-now
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /analysis-request
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /ingest-request
operation_count: 53
overview: 'Moments Lab exposes 53 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 24 write, 2 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Moments Lab
provider_slug: moments-lab
slug: moments-lab-agentic-access
source_filename: moments-lab-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/moments-lab-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 53\n  by_action_class:\n    connected: 25\n    acting: 28\n  by_consequence:\n    read: 25\n    write: 24\n    physical: 2\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /media/{id}/metadata\n  method: get\n  operationId: MediaMetadataController_getMetadataByMediaId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{id}/metadata\n  method: patch\n  operationId: MediaMetadataController_patchMetadataByMediaId\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/metadata\n  method: get\n  operationId: MediaMetadataController_getMetadataByExternalId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/metadata\n  method: patch\n  operationId: MediaMetadataController_patchMetadataByExternalId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analysis-request\n  method: post\n  operationId: JustIndexController_analyseMedia\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analysis-request/{analysis_request_id}\n  method: get\n  operationId: GetAnalysisStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media\n  method: get\n  operationId: MediaController_getMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media\n  method: put\n  operationId: MediaController_updateMediaFromExternal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media\n  method: delete\n  operationId: MediaController_deleteMediaByExternal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/analysis\n  method: get\n  operationId: MediaController_getAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/analysis/persons\n  method: get\n  operationId: MediaController_getPersons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/analysis/labels\n  method: get\n  operationId: MediaController_getLabels\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/analysis/speeches\n  method: get\n  operationId: MediaController_getSpeeches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/analysis/mxt\n  method: get\n  operationId: MediaController_getMxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{id}\n  method: put\n  operationId: MediaController_updateMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{id}\n  method:\
  \ delete\n  operationId: MediaController_deleteMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{id}\n  method: get\n  operationId: MediaController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{id}/restore\n  method: post\n  operationId: MediaController_restoreMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{id}/analysis\n  method: get\n  operationId: MediaController_getAnalysisByMediaId\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{id}/analysis/persons\n  method: get\n  operationId: MediaController_getPersonsByMediaId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{id}/analysis/labels\n  method: get\n  operationId: MediaController_getLabelsByMediaId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{id}/analysis/speeches\n  method: get\n  operationId: MediaController_getSpeechesByMediaId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{id}/analysis/mxt\n  method: get\n  operationId: MediaController_getMxtByMediaId\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{id}/ingest-request\n  method: get\n  operationId: MediaController_getIngestRequestByMediaId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{id}/representation/{profile_uid}/byos-details\n  method: get\n  operationId: MediaController_getRepresentationByosDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{id}/representation/{profile_uid}/byos-details\n  method: put\n  operationId: MediaController_updateRepresentationByosDetails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{id}/representation/byos\n  method: post\n  operationId: MediaController_createByosRepresentation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ingest-request\n  method: post\n  operationId: MediaHubController_ingestMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ingest-request/{job_request_id}\n  method: get\n  operationId: GetJobStatus\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organisation\n  method: get\n  operationId: OrganisationController_listOrganisations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organisation\n  method: post\n  operationId: OrganisationController_createOrganisation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organisation/{uid}\n  method: get\n  operationId: OrganisationController_findByUid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organisation/{uid}\n  method:\
  \ put\n  operationId: OrganisationController_updateOrganisation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organisation/{uid}\n  method: delete\n  operationId: OrganisationController_deleteOrganisation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /event\n  method: post\n  operationId: EventController_createEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /event/{uid}\n  method: put\n  operationId: EventController_updateEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /event/{uid}\n  method: get\n  operationId: EventController_getEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recording\n  method: post\n  operationId: RecordingController_newRecording\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /recording/now\n  method: post\n  operationId: RecordingController_newNowRecording\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recording/{recording_uid}/stop-now\n  method: post\n  operationId: RecordingController_stopRecordingNow\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /recording/{recording_uid}/stop\n  method: post\n  operationId: RecordingController_stopRecordingAt\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /recording/{recording_uid}\n  method: delete\n  operationId: RecordingController_deleteRecording\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recording/{recording_uid}\n  method: put\n  operationId: RecordingController_updateRecording\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /program\n  method: get\n  operationId: ProgramController_getAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program\n  method: post\n  operationId: ProgramController_createProgram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/{uid}\n  method: get\n  operationId: ProgramController_getByUid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/{uid}\n  method: put\n  operationId: ProgramController_updateProgram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/{uid}\n  method: delete\n  operationId: ProgramController_deleteProgram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/{uid}/restore\n  method: put\n  operationId: ProgramController_restoreProgram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /byos-credentials\n  method: get\n  operationId: CredentialController_listCredentials\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /byos-credentials\n  method: post\n  operationId: CredentialController_createCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /byos-credentials/{uid}\n  method: get\n  operationId: CredentialController_getCredentialByUid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /byos-credentials/{uid}\n  method: put\n  operationId: CredentialController_updateCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/moments-lab/agentic-access/moments-lab-agentic-access.yml
summary_line: 53 operations · 28 acting · 2 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Video
- Media
- Video Indexing
- Content Discovery
- Search
---
