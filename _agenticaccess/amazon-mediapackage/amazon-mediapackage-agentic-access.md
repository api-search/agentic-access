---
acting_count: 37
action_class_counts:
  acting: 37
  connected: 23
api_specs:
- filename: amazon-mediapackage-channels-api-openapi.yml
  format: yaml
  label: Amazon MediaPackage Channels API
  slug: amazon-mediapackage-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediapackage/openapi/amazon-mediapackage-channels-api-openapi.yml
- filename: amazon-mediapackage-harvest-jobs-api-openapi.yml
  format: yaml
  label: Amazon MediaPackage Harvest Jobs API
  slug: amazon-mediapackage-harvest-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediapackage/openapi/amazon-mediapackage-harvest-jobs-api-openapi.yml
- filename: amazon-mediapackage-origin-endpoints-api-openapi.yml
  format: yaml
  label: Amazon MediaPackage Origin Endpoints API
  slug: amazon-mediapackage-origin-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediapackage/openapi/amazon-mediapackage-origin-endpoints-api-openapi.yml
- filename: amazon-mediapackage-tags-api-openapi.yml
  format: yaml
  label: Amazon MediaPackage Tags API
  slug: amazon-mediapackage-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediapackage/openapi/amazon-mediapackage-tags-api-openapi.yml
- filename: amazon-mediapackage-assets-api-openapi.yml
  format: yaml
  label: Amazon MediaPackage Mediapackage Assets API
  slug: amazon-mediapackage-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediapackage/openapi/amazon-mediapackage-assets-api-openapi.yml
- filename: amazon-mediapackage-channelgroup-api-openapi.yml
  format: yaml
  label: Amazon MediaPackage Mediapackage Channelgroup API
  slug: amazon-mediapackage-channelgroup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediapackage/openapi/amazon-mediapackage-channelgroup-api-openapi.yml
- filename: amazon-mediapackage-operations-api-openapi.yml
  format: yaml
  label: Amazon MediaPackage Mediapackage Operations API
  slug: amazon-mediapackage-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediapackage/openapi/amazon-mediapackage-operations-api-openapi.yml
- filename: amazon-mediapackage-packaging-configurations-api-openapi.yml
  format: yaml
  label: Amazon MediaPackage Mediapackage Packaging Configurations API
  slug: amazon-mediapackage-packaging-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediapackage/openapi/amazon-mediapackage-packaging-configurations-api-openapi.yml
- filename: amazon-mediapackage-packaging-groups-api-openapi.yml
  format: yaml
  label: Amazon MediaPackage Mediapackage Packaging Groups API
  slug: amazon-mediapackage-packaging-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediapackage/openapi/amazon-mediapackage-packaging-groups-api-openapi.yml
- filename: amazon-mediapackage-policy-api-openapi.yml
  format: yaml
  label: Amazon MediaPackage Mediapackage Policy API
  slug: amazon-mediapackage-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediapackage/openapi/amazon-mediapackage-policy-api-openapi.yml
consequence_counts:
  read: 23
  safety-critical: 2
  write: 35
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon MediaPackage Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/originEndpoint/{OriginEndpointName}/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/reset
operation_count: 60
overview: 'Amazon MediaPackage exposes 60 API operations that an AI agent could call, of which 37 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 35 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon MediaPackage
provider_slug: amazon-mediapackage
slug: amazon-mediapackage-agentic-access
source_filename: amazon-mediapackage-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/amazon-mediapackage-assets-api-openapi.yml, openapi/amazon-mediapackage-channelgroup-api-openapi.yml,\n  openapi/amazon-mediapackage-channels-api-openapi.yml, openapi/amazon-mediapackage-harvest-jobs-api-openapi.yml,\n  openapi/amazon-mediapackage-operations-api-openapi.yml, openapi/amazon-mediapackage-origin-endpoints-api-openapi.yml,\n  openapi/amazon-mediapackage-packaging-configurations-api-openapi.yml, openapi/amazon-mediapackage-packaging-groups-api-openapi.yml,\n  openapi/amazon-mediapackage-policy-api-openapi.yml, openapi/amazon-mediapackage-tags-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 60\n  by_action_class:\n    acting: 37\n    connected: 23\n  by_consequence:\n\
  \    write: 35\n    read: 23\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /assets\n  method: post\n  operationId: CreateAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets\n  method: get\n  operationId: ListAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets/{Id}\n  method: delete\n  operationId: DeleteAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets/{Id}\n\
  \  method: get\n  operationId: DescribeAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channelGroup\n  method: post\n  operationId: CreateChannelGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channelGroup\n  method: get\n  operationId: ListChannelGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channelGroup/{ChannelGroupName}\n  method: get\n  operationId: GetChannelGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /channelGroup/{ChannelGroupName}\n  method: put\n  operationId: UpdateChannelGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channelGroup/{ChannelGroupName}\n  method: delete\n  operationId: DeleteChannelGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels\n  method: post\n  operationId: CreateChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels\n  method: get\n  operationId: ListChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{Id}\n  method: delete\n  operationId: DeleteChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{Id}\n  method: get\n  operationId: DescribeChannel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{Id}\n  method: put\n  operationId: UpdateChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channelGroup/{ChannelGroupName}/channel\n  method: post\n  operationId: CreateChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channelGroup/{ChannelGroupName}/channel\n  method: get\n  operationId: ListChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/\n  method: get\n  operationId: GetChannel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/\n  method: put\n  operationId: UpdateChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/\n  method: delete\n  operationId: DeleteChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{Id}/configure_logs\n  method: put\n  operationId: ConfigureLogs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /packaging_groups/{Id}/configure_logs\n  method: put\n  operationId: ConfigureLogs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{Id}/credentials\n  method: put\n  operationId: RotateChannelCredentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{Id}/ingest_endpoints/{IngestEndpointId}/credentials\n\
  \  method: put\n  operationId: RotateIngestEndpointCredentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /harvest_jobs\n  method: post\n  operationId: CreateHarvestJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /harvest_jobs\n  method: get\n  operationId: ListHarvestJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /harvest_jobs/{Id}\n  method: get\n  operationId: DescribeHarvestJob\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/originEndpoint/{OriginEndpointName}/harvestJob\n  method: post\n  operationId: CreateHarvestJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/originEndpoint/{OriginEndpointName}/harvestJob/{HarvestJobName}\n  method: get\n  operationId: GetHarvestJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/originEndpoint/{OriginEndpointName}/harvestJob/{HarvestJobName}\n\
  \  method: put\n  operationId: CancelHarvestJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channelGroup/{ChannelGroupName}/harvestJob\n  method: get\n  operationId: ListHarvestJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/reset\n  method: post\n  operationId: ResetChannelState\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n\
  - path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/originEndpoint/{OriginEndpointName}/reset\n  method: post\n  operationId: ResetOriginEndpointState\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /origin_endpoints\n  method: post\n  operationId: CreateOriginEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /origin_endpoints\n  method: get\n  operationId: ListOriginEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /origin_endpoints/{Id}\n  method: delete\n  operationId: DeleteOriginEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /origin_endpoints/{Id}\n  method: get\n  operationId: DescribeOriginEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /origin_endpoints/{Id}\n  method: put\n  operationId: UpdateOriginEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/originEndpoint\n  method: post\n  operationId: CreateOriginEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/originEndpoint\n  method: get\n  operationId: ListOriginEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/originEndpoint/{OriginEndpointName}\n  method: get\n  operationId: GetOriginEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/originEndpoint/{OriginEndpointName}\n\
  \  method: put\n  operationId: UpdateOriginEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/originEndpoint/{OriginEndpointName}\n  method: delete\n  operationId: DeleteOriginEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /packaging_configurations\n  method: post\n  operationId: CreatePackagingConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /packaging_configurations\n  method: get\n  operationId: ListPackagingConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /packaging_configurations/{Id}\n  method: delete\n  operationId: DeletePackagingConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /packaging_configurations/{Id}\n  method: get\n  operationId: DescribePackagingConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /packaging_groups\n  method: post\n  operationId: CreatePackagingGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /packaging_groups\n  method: get\n  operationId: ListPackagingGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /packaging_groups/{Id}\n  method: delete\n  operationId: DeletePackagingGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /packaging_groups/{Id}\n  method: get\n  operationId:\
  \ DescribePackagingGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /packaging_groups/{Id}\n  method: put\n  operationId: UpdatePackagingGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/policy\n  method: put\n  operationId: PutChannelPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/policy\n\
  \  method: get\n  operationId: GetChannelPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/policy\n  method: delete\n  operationId: DeleteChannelPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/originEndpoint/{OriginEndpointName}/policy\n  method: post\n  operationId: PutOriginEndpointPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/originEndpoint/{OriginEndpointName}/policy\n  method: get\n  operationId: GetOriginEndpointPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channelGroup/{ChannelGroupName}/channel/{ChannelName}/originEndpoint/{OriginEndpointName}/policy\n  method: delete\n  operationId: DeleteOriginEndpointPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{ResourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /tags/{ResourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{ResourceArn}\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-mediapackage/agentic-access/amazon-mediapackage-agentic-access.yml
summary_line: 60 operations · 37 acting · 2 human-in-the-loop
tags:
- Amazon Web Services
- Broadcasting
- Media Processing
- Media
---
