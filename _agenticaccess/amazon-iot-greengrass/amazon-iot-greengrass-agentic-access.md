---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 15
api_specs:
- filename: amazon-iot-greengrass-greengrass-api-openapi.yml
  format: yaml
  label: Amazon IoT Greengrass API
  slug: amazon-iot-greengrass-greengrass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iot-greengrass/openapi/amazon-iot-greengrass-greengrass-api-openapi.yml
- filename: amazon-iot-greengrass-tags-api-openapi.yml
  format: yaml
  label: Amazon IoT Greengrass Tags API
  slug: amazon-iot-greengrass-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iot-greengrass/openapi/amazon-iot-greengrass-tags-api-openapi.yml
- filename: amazon-iot-greengrass-certificateauthorities-api-openapi.yml
  format: yaml
  label: Amazon IoT Greengrass Iot Greengrass Certificateauthorities API
  slug: amazon-iot-greengrass-certificateauthorities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iot-greengrass/openapi/amazon-iot-greengrass-certificateauthorities-api-openapi.yml
- filename: amazon-iot-greengrass-operations-api-openapi.yml
  format: yaml
  label: Amazon IoT Greengrass Iot Greengrass Operations API
  slug: amazon-iot-greengrass-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iot-greengrass/openapi/amazon-iot-greengrass-operations-api-openapi.yml
- filename: amazon-iot-greengrass-role-api-openapi.yml
  format: yaml
  label: Amazon IoT Greengrass Iot Greengrass Role API
  slug: amazon-iot-greengrass-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iot-greengrass/openapi/amazon-iot-greengrass-role-api-openapi.yml
- filename: amazon-iot-greengrass-versions-api-openapi.yml
  format: yaml
  label: Amazon IoT Greengrass Iot Greengrass Versions API
  slug: amazon-iot-greengrass-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iot-greengrass/openapi/amazon-iot-greengrass-versions-api-openapi.yml
consequence_counts:
  physical: 3
  read: 15
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon IoT Greengrass Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /greengrass/v2/deployments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /greengrass/v2/deployments/{deploymentId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /greengrass/v2/deployments/{deploymentId}/cancel
operation_count: 29
overview: 'Amazon IoT Greengrass exposes 29 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 11 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon IoT Greengrass
provider_slug: amazon-iot-greengrass
slug: amazon-iot-greengrass-agentic-access
source_filename: amazon-iot-greengrass-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/amazon-iot-greengrass-openapi-original.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    acting: 14\n    connected: 15\n  by_consequence:\n    write: 11\n    read: 15\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /greengrass/servicerole\n  method: put\n  operationId: AssociateServiceRoleToAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /greengrass/servicerole\n  method: delete\n  operationId:\
  \ DisassociateServiceRoleFromAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /greengrass/servicerole\n  method: get\n  operationId: GetServiceRoleForAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /greengrass/v2/coreDevices/{coreDeviceThingName}/associateClientDevices\n  method: post\n  operationId: BatchAssociateClientDeviceWithCoreDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /greengrass/v2/coreDevices/{coreDeviceThingName}/disassociateClientDevices\n\
  \  method: post\n  operationId: BatchDisassociateClientDeviceFromCoreDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /greengrass/v2/deployments/{deploymentId}/cancel\n  method: post\n  operationId: CancelDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /greengrass/v2/createComponentVersion\n  method: post\n  operationId: CreateComponentVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /greengrass/v2/deployments\n  method: post\n  operationId: CreateDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /greengrass/v2/deployments\n  method: get\n  operationId: ListDeployments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /greengrass/v2/components/{arn}\n  method: delete\n  operationId: DeleteComponent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /greengrass/v2/components/{arn}\n  method: get\n  operationId: GetComponent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /greengrass/v2/coreDevices/{coreDeviceThingName}\n  method: delete\n  operationId: DeleteCoreDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /greengrass/v2/coreDevices/{coreDeviceThingName}\n  method: get\n  operationId: GetCoreDevice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /greengrass/v2/deployments/{deploymentId}\n  method: delete\n  operationId: DeleteDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /greengrass/v2/deployments/{deploymentId}\n  method: get\n  operationId: GetDeployment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /greengrass/v2/components/{arn}/metadata\n  method: get\n  operationId: DescribeComponent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /greengrass/v2/components/{arn}/artifacts/{artifactName}\n\
  \  method: get\n  operationId: GetComponentVersionArtifact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /greengrass/things/{thingName}/connectivityInfo\n  method: get\n  operationId: GetConnectivityInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /greengrass/things/{thingName}/connectivityInfo\n  method: put\n  operationId: UpdateConnectivityInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /greengrass/v2/coreDevices/{coreDeviceThingName}/associatedClientDevices\n  method: get\n  operationId: ListClientDevicesAssociatedWithCoreDevice\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /greengrass/v2/components/{arn}/versions\n  method: get\n  operationId: ListComponentVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /greengrass/v2/components\n  method: get\n  operationId: ListComponents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /greengrass/v2/coreDevices\n  method: get\n  operationId: ListCoreDevices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /greengrass/v2/coreDevices/{coreDeviceThingName}/effectiveDeployments\n  method: get\n  operationId: ListEffectiveDeployments\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /greengrass/v2/coreDevices/{coreDeviceThingName}/installedComponents\n  method: get\n  operationId: ListInstalledComponents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{resourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{resourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /greengrass/v2/resolveComponentCandidates\n\
  \  method: post\n  operationId: ResolveComponentCandidates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{resourceArn}#tagKeys\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-iot-greengrass/agentic-access/amazon-iot-greengrass-agentic-access.yml
summary_line: 29 operations · 14 acting
tags:
- Amazon Web Services
- Edge Computing
- IoT
- Lambda
- Machine Learning
- Real-Time Processing
---
