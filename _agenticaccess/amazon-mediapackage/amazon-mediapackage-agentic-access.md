---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 7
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
  read: 7
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon MediaPackage Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'Amazon MediaPackage exposes 19 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon MediaPackage
provider_slug: amazon-mediapackage
slug: amazon-mediapackage-agentic-access
source_filename: amazon-mediapackage-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/amazon-mediapackage-openapi-original.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    acting: 12\n    connected: 7\n  by_consequence:\n    write: 12\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /channels/{id}/configure_logs\n  method: put\n  operationId: ConfigureLogs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels\n  method: post\n  operationId: CreateChannel\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels\n  method: get\n  operationId: ListChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /harvest_jobs\n  method: post\n  operationId: CreateHarvestJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /harvest_jobs\n  method: get\n  operationId: ListHarvestJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /origin_endpoints\n  method: post\n  operationId: CreateOriginEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /origin_endpoints\n  method: get\n  operationId: ListOriginEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{id}\n  method: delete\n  operationId: DeleteChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{id}\n  method: get\n  operationId:\
  \ DescribeChannel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{id}\n  method: put\n  operationId: UpdateChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /origin_endpoints/{id}\n  method: delete\n  operationId: DeleteOriginEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /origin_endpoints/{id}\n  method: get\n  operationId: DescribeOriginEndpoint\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /origin_endpoints/{id}\n  method: put\n  operationId: UpdateOriginEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /harvest_jobs/{id}\n  method: get\n  operationId: DescribeHarvestJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{resource-arn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{resource-arn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{id}/credentials\n  method: put\n  operationId: RotateChannelCredentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{id}/ingest_endpoints/{ingest_endpoint_id}/credentials\n  method: put\n  operationId: RotateIngestEndpointCredentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /tags/{resource-arn}#tagKeys\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-mediapackage/agentic-access/amazon-mediapackage-agentic-access.yml
summary_line: 19 operations · 12 acting
tags:
- Amazon Web Services
- Broadcasting
- Media Processing
- Media
---
