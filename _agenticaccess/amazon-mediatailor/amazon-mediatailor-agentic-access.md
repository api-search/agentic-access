---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 25
api_specs:
- filename: amazon-mediatailor-channel-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Channel API
  slug: amazon-mediatailor-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-channel-api-openapi.yml
- filename: amazon-mediatailor-channels-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Channels API
  slug: amazon-mediatailor-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-channels-api-openapi.yml
- filename: amazon-mediatailor-tags-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Tags API
  slug: amazon-mediatailor-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-tags-api-openapi.yml
- filename: amazon-mediatailor-alerts-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Alerts API
  slug: amazon-mediatailor-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-alerts-api-openapi.yml
- filename: amazon-mediatailor-function-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Mediatailor Function API
  slug: amazon-mediatailor-function-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-function-api-openapi.yml
- filename: amazon-mediatailor-configure-logs-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Configure Logs API
  slug: amazon-mediatailor-configure-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-configure-logs-api-openapi.yml
- filename: amazon-mediatailor-playback-configuration-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Playback Configuration API
  slug: amazon-mediatailor-playback-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-playback-configuration-api-openapi.yml
- filename: amazon-mediatailor-playback-configurations-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Playback Configurations API
  slug: amazon-mediatailor-playback-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-playback-configurations-api-openapi.yml
- filename: amazon-mediatailor-prefetch-schedule-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Prefetch Schedule API
  slug: amazon-mediatailor-prefetch-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-prefetch-schedule-api-openapi.yml
- filename: amazon-mediatailor-source-location-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Source Location API
  slug: amazon-mediatailor-source-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-source-location-api-openapi.yml
- filename: amazon-mediatailor-source-locations-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Source Locations API
  slug: amazon-mediatailor-source-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-source-locations-api-openapi.yml
consequence_counts:
  read: 25
  safety-critical: 1
  write: 31
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon MediaTailor Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /channel/{ChannelName}/stop
operation_count: 57
overview: 'Amazon MediaTailor exposes 57 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 31 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon MediaTailor
provider_slug: amazon-mediatailor
slug: amazon-mediatailor-agentic-access
source_filename: amazon-mediatailor-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-mediatailor-alerts-api-openapi.yml, openapi/amazon-mediatailor-channel-api-openapi.yml,\n  openapi/amazon-mediatailor-channels-api-openapi.yml, openapi/amazon-mediatailor-configure-logs-api-openapi.yml,\n  openapi/amazon-mediatailor-function-api-openapi.yml, openapi/amazon-mediatailor-livesource-api-openapi.yml,\n  openapi/amazon-mediatailor-operations-api-openapi.yml, openapi/amazon-mediatailor-playback-configuration-api-openapi.yml,\n  openapi/amazon-mediatailor-playback-configurations-api-openapi.yml, openapi/amazon-mediatailor-prefetch-schedule-api-openapi.yml,\n  openapi/amazon-mediatailor-source-location-api-openapi.yml, openapi/amazon-mediatailor-source-locations-api-openapi.yml,\n  openapi/amazon-mediatailor-tags-api-openapi.yml, openapi/amazon-mediatailor-vodsource-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance\
  \ starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 57\n  by_action_class:\n    connected: 25\n    acting: 32\n  by_consequence:\n    read: 25\n    write: 31\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /alerts\n  method: get\n  operationId: ListAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channel/{ChannelName}\n  method: post\n  operationId: CreateChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channel/{ChannelName}\n  method: get\n  operationId: DescribeChannel\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channel/{ChannelName}\n  method: put\n  operationId: UpdateChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channel/{ChannelName}\n  method: delete\n  operationId: DeleteChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channel/{ChannelName}/schedule\n  method: get\n  operationId: GetChannelSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channel/{ChannelName}/start\n  method: put\n  operationId: StartChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channel/{ChannelName}/stop\n  method: put\n  operationId: StopChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /channel/{ChannelName}/policy\n  method: put\n  operationId: PutChannelPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channel/{ChannelName}/policy\n  method: get\n  operationId: GetChannelPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channel/{ChannelName}/policy\n  method: delete\n  operationId: DeleteChannelPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channel/{ChannelName}/program/{ProgramName}\n  method: post\n  operationId: CreateProgram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channel/{ChannelName}/program/{ProgramName}\n  method: get\n  operationId: DescribeProgram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channel/{ChannelName}/program/{ProgramName}\n  method: put\n  operationId: UpdateProgram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channel/{ChannelName}/program/{ProgramName}\n  method: delete\n  operationId: DeleteProgram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channel/{ChannelName}\n  method: post\n  operationId: CreateChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channel/{ChannelName}\n  method: get\n  operationId: DescribeChannel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channel/{ChannelName}\n  method: put\n  operationId: UpdateChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channel/{ChannelName}\n  method: delete\n  operationId: DeleteChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels\n  method: get\n  operationId: ListChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /configureLogs/playbackConfiguration\n  method: put\n  operationId: ConfigureLogsForPlaybackConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /configureLogs/channel\n  method: put\n  operationId: ConfigureLogsForChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /function/{FunctionId}\n  method: put\n  operationId: PutFunction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /function/{FunctionId}\n  method: get\n  operationId: GetFunction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /function/{FunctionId}\n\
  \  method: delete\n  operationId: DeleteFunction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /functions\n  method: get\n  operationId: ListFunctions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourceLocation/{SourceLocationName}/liveSource/{LiveSourceName}\n  method: post\n  operationId: CreateLiveSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourceLocation/{SourceLocationName}/liveSource/{LiveSourceName}\n\
  \  method: get\n  operationId: DescribeLiveSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourceLocation/{SourceLocationName}/liveSource/{LiveSourceName}\n  method: put\n  operationId: UpdateLiveSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourceLocation/{SourceLocationName}/liveSource/{LiveSourceName}\n  method: delete\n  operationId: DeleteLiveSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /sourceLocation/{SourceLocationName}/liveSources\n  method: get\n  operationId: ListLiveSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /functions\n  method: get\n  operationId: ListFunctions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourceLocation/{SourceLocationName}/liveSources\n  method: get\n  operationId: ListLiveSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourceLocation/{SourceLocationName}/vodSources\n  method: get\n  operationId: ListVodSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playbackConfiguration\n  method:\
  \ put\n  operationId: PutPlaybackConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /playbackConfiguration/{Name}\n  method: get\n  operationId: GetPlaybackConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playbackConfiguration/{Name}\n  method: delete\n  operationId: DeletePlaybackConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /playbackConfigurations\n  method: get\n  operationId:\
  \ ListPlaybackConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playbackConfigurations\n  method: get\n  operationId: ListPlaybackConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prefetchSchedule/{PlaybackConfigurationName}/{Name}\n  method: post\n  operationId: CreatePrefetchSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prefetchSchedule/{PlaybackConfigurationName}/{Name}\n  method: get\n  operationId: GetPrefetchSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prefetchSchedule/{PlaybackConfigurationName}/{Name}\n  method: delete\n  operationId: DeletePrefetchSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prefetchSchedule/{PlaybackConfigurationName}\n  method: post\n  operationId: ListPrefetchSchedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourceLocation/{SourceLocationName}\n  method: post\n  operationId: CreateSourceLocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourceLocation/{SourceLocationName}\n  method: get\n  operationId: DescribeSourceLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourceLocation/{SourceLocationName}\n  method: put\n  operationId: UpdateSourceLocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourceLocation/{SourceLocationName}\n  method: delete\n  operationId: DeleteSourceLocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourceLocations\n  method: get\n  operationId: ListSourceLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourceLocations\n  method: get\n  operationId: ListSourceLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{ResourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{ResourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{ResourceArn}\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourceLocation/{SourceLocationName}/vodSource/{VodSourceName}\n  method: post\n  operationId: CreateVodSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourceLocation/{SourceLocationName}/vodSource/{VodSourceName}\n  method: get\n  operationId: DescribeVodSource\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourceLocation/{SourceLocationName}/vodSource/{VodSourceName}\n  method: put\n  operationId: UpdateVodSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourceLocation/{SourceLocationName}/vodSource/{VodSourceName}\n  method: delete\n  operationId: DeleteVodSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourceLocation/{SourceLocationName}/vodSources\n  method: get\n  operationId:\
  \ ListVodSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amazon-mediatailor/agentic-access/amazon-mediatailor-agentic-access.yml
summary_line: 57 operations · 32 acting · 1 human-in-the-loop
tags:
- Amazon Web Services
- Broadcasting
- Media Processing
- Media
---
