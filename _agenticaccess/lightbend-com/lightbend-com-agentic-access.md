---
acting_count: 50
action_class_counts:
  acting: 50
  connected: 20
api_specs:
- filename: lightbend-com-akkacontrolplane-api-openapi.yml
  format: yaml
  label: Lightbend Akka Control Plane API
  slug: lightbend-com-akkacontrolplane-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightbend-com/openapi/lightbend-com-akkacontrolplane-api-openapi.yml
consequence_counts:
  read: 20
  safety-critical: 50
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 50
kind: agentic-access
layout: agentic-access
method: generated
name: Lightbend Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/containerregistryconfigs
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/containerregistryconfigs
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/containerregistryconfigs/{name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/containerregistryconfigs/{name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/containerregistryconfigs/{name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/externalsecrets
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/externalsecrets
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/externalsecrets/{name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/externalsecrets/{name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/externalsecrets/{name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixbrokers
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixbrokers
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixbrokers/{name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixbrokers/{name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixbrokers/{name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixobjectstorages
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixobjectstorages
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixobjectstorages/{name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixobjectstorages/{name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixobjectstorages/{name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixroutes
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixroutes
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixroutes/{name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixroutes/{name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixroutes/{name}
operation_count: 70
overview: 'Lightbend exposes 70 API operations that an AI agent could call, of which 50 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read and 50 safety-critical.


  50 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lightbend
provider_slug: lightbend-com
slug: lightbend-com-agentic-access
source_filename: lightbend-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/lightbend-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 70\n  by_action_class:\n    connected: 20\n    acting: 50\n  by_consequence:\n    read: 20\n    safety-critical: 50\n  human_in_the_loop_required: 50\noperations:\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/containerregistryconfigs\n  method: get\n  operationId: listContainerRegistryConfigs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/containerregistryconfigs\n  method: post\n  operationId: createContainerRegistryConfig\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/containerregistryconfigs\n  method: delete\n  operationId: deleteContainerRegistryConfigs\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/containerregistryconfigs/{name}\n  method: delete\n  operationId: deleteContainerRegistryConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/containerregistryconfigs/{name}\n  method: put\n  operationId: putContainerRegistryConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/containerregistryconfigs/{name}\n  method: get\n  operationId: getContainerRegistryConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/containerregistryconfigs/{name}\n\
  \  method: patch\n  operationId: patchContainerRegistryConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/externalsecrets\n  method: get\n  operationId: listExternalSecrets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/externalsecrets\n  method: post\n  operationId: createExternalSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/externalsecrets\n  method: delete\n  operationId: deleteExternalSecrets\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/externalsecrets/{name}\n  method: delete\n  operationId: deleteExternalSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/externalsecrets/{name}\n\
  \  method: put\n  operationId: putExternalSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/externalsecrets/{name}\n  method: get\n  operationId: getExternalSecret\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/externalsecrets/{name}\n  method: patch\n  operationId: patchExternalSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixbrokers\n  method: get\n  operationId: listBrokers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixbrokers\n  method: post\n  operationId: createBroker\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixbrokers\n  method: delete\n  operationId: deleteBrokers\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixbrokers/{name}\n  method: delete\n  operationId: deleteBroker\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixbrokers/{name}\n  method: put\n  operationId: putBroker\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixbrokers/{name}\n  method: get\n  operationId: getBroker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixbrokers/{name}\n  method: patch\n  operationId: patchBroker\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixobjectstorages\n  method: get\n  operationId: listObjectStorages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixobjectstorages\n  method: post\n  operationId: createObjectStorage\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixobjectstorages\n  method: delete\n  operationId: deleteObjectStorages\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixobjectstorages/{name}\n  method:\
  \ delete\n  operationId: deleteObjectStorage\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixobjectstorages/{name}\n  method: put\n  operationId: putObjectStorage\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixobjectstorages/{name}\n  method: get\n  operationId: getObjectStorage\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixobjectstorages/{name}\n  method: patch\n  operationId: patchObjectStorage\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixroutes\n  method: get\n  operationId: listRoutes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixroutes\n  method: post\n  operationId: createRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixroutes\n  method: delete\n  operationId: deleteRoutes\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixroutes/{name}\n  method: delete\n  operationId: deleteRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n\
  \    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixroutes/{name}\n  method: put\n  operationId: putRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixroutes/{name}\n  method: get\n  operationId: getRoute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixroutes/{name}\n  method: patch\n  operationId: patchRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixsecrets\n  method: get\n  operationId: listSecrets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixsecrets\n  method: post\n  operationId: createSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixsecrets\n  method: delete\n  operationId: deleteSecrets\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixsecrets/{name}\n  method: delete\n  operationId: deleteSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixsecrets/{name}\n  method: put\n  operationId: putSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixsecrets/{name}\n  method: get\n  operationId: getSecret\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixsecrets/{name}\n  method: patch\n  operationId: patchSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixserviceconfigs\n  method: get\n  operationId: listServiceConfigs\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixserviceconfigs\n  method: post\n  operationId: createServiceConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixserviceconfigs\n  method: delete\n  operationId: deleteServiceConfigs\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixserviceconfigs/{name}\n  method: delete\n  operationId: deleteServiceConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixserviceconfigs/{name}\n  method: put\n  operationId: putServiceConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixserviceconfigs/{name}\n\
  \  method: get\n  operationId: getServiceConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixserviceconfigs/{name}\n  method: patch\n  operationId: patchServiceConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixservices\n  method: get\n  operationId: listServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixservices\n  method: post\n  operationId:\
  \ createService\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixservices\n  method: delete\n  operationId: deleteServices\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixservices/{name}\n  method: delete\n  operationId: deleteService\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixservices/{name}\n  method: put\n  operationId: putService\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixservices/{name}\n  method: get\n  operationId: getService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixservices/{name}\n  method: patch\n  operationId:\
  \ patchService\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixstores\n  method: get\n  operationId: listStores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixstores\n  method: post\n  operationId: createStore\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit:\
  \ required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixstores\n  method: delete\n  operationId: deleteStores\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixstores/{name}\n  method: delete\n  operationId: deleteStore\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixstores/{name}\n  method: put\n  operationId: putStore\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixstores/{name}\n  method: get\n  operationId: getStore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1alpha1/namespaces/{projectId}/kalixstores/{name}\n  method: patch\n  operationId: patchStore\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1beta1/namespaces/{projectId}/kalixobservabilities\n\
  \  method: get\n  operationId: listObservabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1beta1/namespaces/{projectId}/kalixobservabilities\n  method: post\n  operationId: createObservability\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1beta1/namespaces/{projectId}/kalixobservabilities\n  method: delete\n  operationId: deleteObservabilities\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1beta1/namespaces/{projectId}/kalixobservabilities/{name}\n  method: delete\n  operationId: deleteObservability\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1beta1/namespaces/{projectId}/kalixobservabilities/{name}\n  method: put\n  operationId: putObservability\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apis/kalix.io/v1beta1/namespaces/{projectId}/kalixobservabilities/{name}\n\
  \  method: get\n  operationId: getObservability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/kalix.io/v1beta1/namespaces/{projectId}/kalixobservabilities/{name}\n  method: patch\n  operationId: patchObservability\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/lightbend-com/agentic-access/lightbend-com-agentic-access.yml
summary_line: 70 operations · 50 acting · 50 human-in-the-loop
tags:
- Company
- Akka
- Distributed Systems
- Agentic AI
- JVM
- Reactive
- Microservices
- Event Sourcing
---
