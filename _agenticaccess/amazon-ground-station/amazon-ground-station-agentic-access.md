---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 22
api_specs:
- filename: amazon-ground-station-agent-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Agent API
  slug: amazon-ground-station-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-agent-api-openapi.yml
- filename: amazon-ground-station-config-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Config API
  slug: amazon-ground-station-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-config-api-openapi.yml
- filename: amazon-ground-station-contact-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Contact API
  slug: amazon-ground-station-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-contact-api-openapi.yml
- filename: amazon-ground-station-contacts-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Contacts API
  slug: amazon-ground-station-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-contacts-api-openapi.yml
- filename: amazon-ground-station-ephemerides-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Ephemerides API
  slug: amazon-ground-station-ephemerides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-ephemerides-api-openapi.yml
- filename: amazon-ground-station-ephemeris-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Ephemeris API
  slug: amazon-ground-station-ephemeris-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-ephemeris-api-openapi.yml
- filename: amazon-ground-station-groundstation-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Groundstation API
  slug: amazon-ground-station-groundstation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-groundstation-api-openapi.yml
- filename: amazon-ground-station-minute-usage-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Minute Usage API
  slug: amazon-ground-station-minute-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-minute-usage-api-openapi.yml
- filename: amazon-ground-station-missionprofile-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Missionprofile API
  slug: amazon-ground-station-missionprofile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-missionprofile-api-openapi.yml
- filename: amazon-ground-station-satellite-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Satellite API
  slug: amazon-ground-station-satellite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-satellite-api-openapi.yml
- filename: amazon-ground-station-tags-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Tags API
  slug: amazon-ground-station-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-tags-api-openapi.yml
- filename: amazon-ground-station-operations-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Ground Station Operations API
  slug: amazon-ground-station-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-operations-api-openapi.yml
- filename: amazon-ground-station-versions-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Ground Station Versions API
  slug: amazon-ground-station-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-versions-api-openapi.yml
- filename: amazon-ground-station-dataflow-endpoint-group-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Dataflow Endpoint Group API
  slug: amazon-ground-station-dataflow-endpoint-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-dataflow-endpoint-group-api-openapi.yml
consequence_counts:
  read: 22
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Ground Station Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 41
overview: 'Amazon Ground Station exposes 41 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 19 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Ground Station
provider_slug: amazon-ground-station
slug: amazon-ground-station-agentic-access
source_filename: amazon-ground-station-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-ground-station-agent-api-openapi.yml, openapi/amazon-ground-station-config-api-openapi.yml,\n  openapi/amazon-ground-station-contact-api-openapi.yml, openapi/amazon-ground-station-contacts-api-openapi.yml,\n  openapi/amazon-ground-station-dataflow-endpoint-group-api-openapi.yml, openapi/amazon-ground-station-ephemerides-api-openapi.yml,\n  openapi/amazon-ground-station-ephemeris-api-openapi.yml, openapi/amazon-ground-station-groundstation-api-openapi.yml,\n  openapi/amazon-ground-station-minute-usage-api-openapi.yml, openapi/amazon-ground-station-missionprofile-api-openapi.yml,\n  openapi/amazon-ground-station-operations-api-openapi.yml, openapi/amazon-ground-station-satellite-api-openapi.yml,\n  openapi/amazon-ground-station-tags-api-openapi.yml, openapi/amazon-ground-station-versions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI.\
  \ A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    acting: 19\n    connected: 22\n  by_consequence:\n    write: 19\n    read: 22\n  human_in_the_loop_required: 0\noperations:\n- path: /agent\n  method: post\n  operationId: RegisterAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/{agentId}\n  method: put\n  operationId: UpdateAgentStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /config\n  method: post\n  operationId: CreateConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /config\n  method: get\n  operationId: ListConfigs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /config/{configType}/{configId}\n  method: get\n  operationId: GetConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /config/{configType}/{configId}\n  method: put\n  operationId: UpdateConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /config/{configType}/{configId}\n  method: delete\n  operationId: DeleteConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact\n  method: post\n  operationId: ReserveContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact/{contactId}\n  method: get\n  operationId: DescribeContact\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact/{contactId}\n  method: delete\n  operationId: CancelContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts\n  method: post\n  operationId: ListContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts\n  method: post\n  operationId: ListContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataflowEndpointGroup\n  method: post\n  operationId: CreateDataflowEndpointGroup\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dataflowEndpointGroup\n  method: get\n  operationId: ListDataflowEndpointGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataflowEndpointGroup/{dataflowEndpointGroupId}\n  method: get\n  operationId: GetDataflowEndpointGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataflowEndpointGroup/{dataflowEndpointGroupId}\n  method: delete\n  operationId: DeleteDataflowEndpointGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ephemerides\n  method: post\n  operationId: ListEphemerides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ephemeris\n  method: post\n  operationId: CreateEphemeris\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ephemeris/{ephemerisId}\n  method: get\n  operationId: DescribeEphemeris\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ephemeris/{ephemerisId}\n  method: put\n  operationId: UpdateEphemeris\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ephemeris/{ephemerisId}\n  method: delete\n  operationId: DeleteEphemeris\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groundstation\n  method: get\n  operationId: ListGroundStations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /minute-usage\n  method: post\n  operationId: GetMinuteUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /missionprofile\n  method: post\n  operationId: CreateMissionProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /missionprofile\n  method: get\n  operationId: ListMissionProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /missionprofile/{missionProfileId}\n  method: get\n  operationId: GetMissionProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /missionprofile/{missionProfileId}\n  method: put\n  operationId: UpdateMissionProfile\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /missionprofile/{missionProfileId}\n  method: delete\n  operationId: DeleteMissionProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agentResponseUrl/{agentId}/{taskId}\n  method: get\n  operationId: GetAgentTaskResponseUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/{agentId}/configuration\n  method: get\n  operationId: GetAgentConfiguration\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataflowEndpointGroupV2\n  method: post\n  operationId: CreateDataflowEndpointGroupV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groundstation/{groundStationId}/antenna\n  method: get\n  operationId: ListAntennas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groundstation/{groundStationId}/reservation\n  method: get\n  operationId: ListGroundStationReservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /satellite/{satelliteId}\n\
  \  method: get\n  operationId: GetSatellite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /satellite\n  method: get\n  operationId: ListSatellites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{resourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{resourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{resourceArn}\n\
  \  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact/{contactId}/versions/{versionId}\n  method: get\n  operationId: DescribeContactVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact/{contactId}/versions\n  method: get\n  operationId: ListContactVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact/{contactId}/versions\n  method: post\n  operationId: UpdateContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-ground-station/agentic-access/amazon-ground-station-agentic-access.yml
summary_line: 41 operations · 19 acting
tags:
- Amazon Web Services
- Data Processing
- IoT
- Satellite Communications
- Space Technology
- Satellite
---
