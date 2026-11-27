---
acting_count: 65
action_class_counts:
  acting: 65
  connected: 44
api_specs:
- filename: amazon-mediaconnect-bridges-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Bridges API
  slug: amazon-mediaconnect-bridges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-bridges-api-openapi.yml
- filename: amazon-mediaconnect-entitlements-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Entitlements API
  slug: amazon-mediaconnect-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-entitlements-api-openapi.yml
- filename: amazon-mediaconnect-flows-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Flows API
  slug: amazon-mediaconnect-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-flows-api-openapi.yml
- filename: amazon-mediaconnect-gateway-instances-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Gateway Instances API
  slug: amazon-mediaconnect-gateway-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-gateway-instances-api-openapi.yml
- filename: amazon-mediaconnect-gateways-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Gateways API
  slug: amazon-mediaconnect-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-gateways-api-openapi.yml
- filename: amazon-mediaconnect-offerings-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Offerings API
  slug: amazon-mediaconnect-offerings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-offerings-api-openapi.yml
- filename: amazon-mediaconnect-reservations-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Reservations API
  slug: amazon-mediaconnect-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-reservations-api-openapi.yml
- filename: amazon-mediaconnect-tags-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Tags API
  slug: amazon-mediaconnect-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-tags-api-openapi.yml
- filename: amazon-mediaconnect-destinationendpoint-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Mediaconnect Destinationendpoint API
  slug: amazon-mediaconnect-destinationendpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-destinationendpoint-api-openapi.yml
- filename: amazon-mediaconnect-mediastreams-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Mediaconnect Mediastreams API
  slug: amazon-mediaconnect-mediastreams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-mediastreams-api-openapi.yml
- filename: amazon-mediaconnect-operations-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Mediaconnect Operations API
  slug: amazon-mediaconnect-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-operations-api-openapi.yml
- filename: amazon-mediaconnect-outputs-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Mediaconnect Outputs API
  slug: amazon-mediaconnect-outputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-outputs-api-openapi.yml
- filename: amazon-mediaconnect-routerinput-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Mediaconnect Routerinput API
  slug: amazon-mediaconnect-routerinput-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-routerinput-api-openapi.yml
- filename: amazon-mediaconnect-routernetworkinterface-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Mediaconnect Routernetworkinterface API
  slug: amazon-mediaconnect-routernetworkinterface-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-routernetworkinterface-api-openapi.yml
- filename: amazon-mediaconnect-routeroutput-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Mediaconnect Routeroutput API
  slug: amazon-mediaconnect-routeroutput-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-routeroutput-api-openapi.yml
- filename: amazon-mediaconnect-source-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Mediaconnect Source API
  slug: amazon-mediaconnect-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-source-api-openapi.yml
- filename: amazon-mediaconnect-sourceendpoint-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Mediaconnect Sourceendpoint API
  slug: amazon-mediaconnect-sourceendpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-sourceendpoint-api-openapi.yml
- filename: amazon-mediaconnect-sources-api-openapi.yml
  format: yaml
  label: Amazon MediaConnect Mediaconnect Sources API
  slug: amazon-mediaconnect-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconnect/openapi/amazon-mediaconnect-sources-api-openapi.yml
consequence_counts:
  physical: 1
  read: 44
  safety-critical: 4
  write: 60
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon MediaConnect Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/flows/stop/{FlowArn}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/flows/{FlowArn}/entitlements/{EntitlementArn}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/routerInput/stop/{Arn}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/routerOutput/stop/{Arn}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/offerings/{OfferingArn}
operation_count: 109
overview: 'Amazon MediaConnect exposes 109 API operations that an AI agent could call, of which 65 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 44 read, 60 write, 1 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon MediaConnect
provider_slug: amazon-mediaconnect
slug: amazon-mediaconnect-agentic-access
source_filename: amazon-mediaconnect-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-mediaconnect-bridges-api-openapi.yml, openapi/amazon-mediaconnect-destinationendpoint-api-openapi.yml,\n  openapi/amazon-mediaconnect-entitlements-api-openapi.yml, openapi/amazon-mediaconnect-flows-api-openapi.yml,\n  openapi/amazon-mediaconnect-gateway-instances-api-openapi.yml, openapi/amazon-mediaconnect-gateways-api-openapi.yml,\n  openapi/amazon-mediaconnect-mediastreams-api-openapi.yml, openapi/amazon-mediaconnect-offerings-api-openapi.yml,\n  openapi/amazon-mediaconnect-operations-api-openapi.yml, openapi/amazon-mediaconnect-outputs-api-openapi.yml,\n  openapi/amazon-mediaconnect-reservations-api-openapi.yml, openapi/amazon-mediaconnect-routerinput-api-openapi.yml,\n  openapi/amazon-mediaconnect-routernetworkinterface-api-openapi.yml, openapi/amazon-mediaconnect-routeroutput-api-openapi.yml,\n  openapi/amazon-mediaconnect-source-api-openapi.yml, openapi/amazon-mediaconnect-sourceendpoint-api-openapi.yml,\n\
  \  openapi/amazon-mediaconnect-sources-api-openapi.yml, openapi/amazon-mediaconnect-tags-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 109\n  by_action_class:\n    acting: 65\n    connected: 44\n  by_consequence:\n    write: 60\n    read: 44\n    safety-critical: 4\n    physical: 1\n  human_in_the_loop_required: 4\noperations:\n- path: /v1/bridges\n  method: post\n  operationId: CreateBridge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bridges\n  method: get\n  operationId: ListBridges\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bridges/{BridgeArn}\n  method: get\n  operationId: DescribeBridge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bridges/{BridgeArn}\n  method: put\n  operationId: UpdateBridge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bridges/{BridgeArn}\n  method: delete\n  operationId: DeleteBridge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/destinationEndpoints\n  method: get\n  operationId: BatchGetDestinationEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/destinationEndpoints\n  method: post\n  operationId: ListDestinationEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/destinationEndpoint\n  method: post\n  operationId: RegisterDestinationEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/destinationEndpoint/{Arn}\n  method: get\n  operationId: GetDestinationEndpoint\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/destinationEndpoint/{Arn}\n  method: put\n  operationId: UpdateDestinationEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/destinationEndpoint/{Arn}\n  method: delete\n  operationId: DeregisterDestinationEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/entitlements\n  method: get\n  operationId: ListEntitlements\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/flows/{FlowArn}/entitlements\n  method: post\n  operationId: GrantFlowEntitlements\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/{FlowArn}/entitlements/{EntitlementArn}\n  method: delete\n  operationId: RevokeFlowEntitlement\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/flows/{FlowArn}/entitlements/{EntitlementArn}\n  method: put\n  operationId:\
  \ UpdateFlowEntitlement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/start/{FlowArn}\n  method: post\n  operationId: StartFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/stop/{FlowArn}\n  method: post\n  operationId: StopFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /v1/flows\n  method: post\n  operationId: CreateFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows\n  method: get\n  operationId: ListFlows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/flows/{FlowArn}\n  method: get\n  operationId: DescribeFlow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/flows/{FlowArn}\n  method: put\n  operationId: UpdateFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/{FlowArn}\n  method: delete\n  operationId: DeleteFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gateway-instances/{GatewayInstanceArn}\n  method: get\n  operationId: DescribeGatewayInstance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway-instances/{GatewayInstanceArn}\n  method: put\n  operationId: UpdateGatewayInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gateway-instances/{GatewayInstanceArn}\n  method: delete\n  operationId: DeregisterGatewayInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gateway-instances\n  method: get\n  operationId: ListGatewayInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateways\n  method: post\n  operationId: CreateGateway\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gateways\n  method: get\n  operationId: ListGateways\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateways/{GatewayArn}\n  method: get\n  operationId: DescribeGateway\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateways/{GatewayArn}\n  method: delete\n  operationId: DeleteGateway\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/{FlowArn}/mediaStreams\n  method: post\n  operationId: AddFlowMediaStreams\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/{FlowArn}/mediaStreams/{MediaStreamName}\n  method: delete\n  operationId: RemoveFlowMediaStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/{FlowArn}/mediaStreams/{MediaStreamName}\n  method: put\n  operationId: UpdateFlowMediaStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/offerings/{OfferingArn}\n  method: get\n  operationId: DescribeOffering\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/offerings/{OfferingArn}\n  method: post\n  operationId: PurchaseOffering\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/offerings\n  method: get\n  operationId: ListOfferings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bridges/{BridgeArn}/state\n  method: put\n  operationId: UpdateBridgeState\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connectEndpoints/{DestinationEndpointArn}\n  method: put\n  operationId: ConnectEndpoints\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/disconnectEndpoints/{DestinationEndpointArn}\n  method: put\n  operationId: DisconnectEndpoints\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/destinationEndpoints\n  method: get\n  operationId: BatchGetDestinationEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/destinationEndpoints\n  method: post\n  operationId: ListDestinationEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/flows/{FlowArn}/vpcInterfaces\n  method: post\n  operationId: AddFlowVpcInterfaces\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/{FlowArn}/vpcInterfaces/{VpcInterfaceName}\n  method: delete\n  operationId: RemoveFlowVpcInterface\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/{FlowArn}/source-metadata\n  method: get\n  operationId: DescribeFlowSourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routerInput/{Arn}/source-metadata\n  method: get\n  operationId: GetRouterInputSourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/flows/{FlowArn}/source-thumbnail\n  method: get\n  operationId: DescribeFlowSourceThumbnail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/routerInput/{Arn}/thumbnail\n  method: get\n  operationId: GetRouterInputThumbnail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routerInputs\n  method: get\n  operationId: BatchGetRouterInput\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routerInputs\n  method: post\n  operationId: ListRouterInputs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routerNetworkInterfaces\n  method: get\n  operationId: BatchGetRouterNetworkInterface\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routerNetworkInterfaces\n  method: post\n  operationId:\
  \ ListRouterNetworkInterfaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routerOutputs\n  method: get\n  operationId: BatchGetRouterOutput\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routerOutputs\n  method: post\n  operationId: ListRouterOutputs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sourceEndpoints\n  method: get\n  operationId: BatchGetSourceEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sourceEndpoints\n  method: post\n  operationId: ListSourceEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bridges/{BridgeArn}/outputs\n  method: post\n  operationId: AddBridgeOutputs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bridges/{BridgeArn}/outputs/{OutputName}\n  method: delete\n  operationId: RemoveBridgeOutput\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bridges/{BridgeArn}/outputs/{OutputName}\n  method: put\n  operationId: UpdateBridgeOutput\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/{FlowArn}/outputs\n  method: post\n  operationId: AddFlowOutputs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/{FlowArn}/outputs/{OutputArn}\n  method: delete\n  operationId: RemoveFlowOutput\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/{FlowArn}/outputs/{OutputArn}\n\
  \  method: put\n  operationId: UpdateFlowOutput\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reservations/{ReservationArn}\n  method: get\n  operationId: DescribeReservation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reservations\n  method: get\n  operationId: ListReservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routerInput/restart/{Arn}\n  method: post\n  operationId: RestartRouterInput\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/routerInput/start/{Arn}\n  method: post\n  operationId: StartRouterInput\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/routerInput/stop/{Arn}\n  method: post\n  operationId: StopRouterInput\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/routerInputs\n  method: get\n  operationId: BatchGetRouterInput\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routerInputs\n  method: post\n  operationId: ListRouterInputs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routerInput\n  method: post\n  operationId: CreateRouterInput\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/routerInput/{Arn}\n  method: get\n  operationId: GetRouterInput\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routerInput/{Arn}\n  method: put\n  operationId: UpdateRouterInput\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/routerInput/{Arn}\n  method: delete\n  operationId: DeleteRouterInput\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/routerNetworkInterfaces\n  method: get\n  operationId: BatchGetRouterNetworkInterface\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routerNetworkInterfaces\n  method: post\n  operationId: ListRouterNetworkInterfaces\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routerNetworkInterface\n  method: post\n  operationId: CreateRouterNetworkInterface\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/routerNetworkInterface/{Arn}\n  method: get\n  operationId: GetRouterNetworkInterface\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routerNetworkInterface/{Arn}\n  method: put\n  operationId: UpdateRouterNetworkInterface\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/routerNetworkInterface/{Arn}\n  method: delete\n  operationId: DeleteRouterNetworkInterface\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/routerOutput/restart/{Arn}\n  method: post\n  operationId: RestartRouterOutput\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/routerOutput/start/{Arn}\n  method: post\n  operationId: StartRouterOutput\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/routerOutput/stop/{Arn}\n  method: post\n  operationId: StopRouterOutput\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/routerOutput/takeRouterInput/{RouterOutputArn}\n  method: put\n  operationId: TakeRouterInput\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/routerOutputs\n  method: get\n  operationId: BatchGetRouterOutput\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routerOutputs\n  method: post\n  operationId: ListRouterOutputs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routerOutput\n  method: post\n  operationId: CreateRouterOutput\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/routerOutput/{Arn}\n  method: get\n  operationId: GetRouterOutput\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/routerOutput/{Arn}\n  method: put\n  operationId: UpdateRouterOutput\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/routerOutput/{Arn}\n  method: delete\n  operationId: DeleteRouterOutput\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/{FlowArn}/source\n  method: post\n  operationId: AddFlowSources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/{FlowArn}/source/{SourceArn}\n  method: delete\n  operationId: RemoveFlowSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/{FlowArn}/source/{SourceArn}\n  method: put\n  operationId: UpdateFlowSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sourceEndpoints\n  method: get\n  operationId: BatchGetSourceEndpoint\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sourceEndpoints\n  method: post\n  operationId: ListSourceEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sourceEndpoint\n  method: post\n  operationId: RegisterSourceEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sourceEndpoint/{Arn}\n  method: get\n  operationId: GetSourceEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sourceEndpoint/{Arn}\n  method: put\n  operationId: UpdateSourceEndpoint\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sourceEndpoint/{Arn}\n  method: delete\n  operationId: DeregisterSourceEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bridges/{BridgeArn}/sources\n  method: post\n  operationId: AddBridgeSources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/bridges/{BridgeArn}/sources/{SourceName}\n  method: delete\n  operationId: RemoveBridgeSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bridges/{BridgeArn}/sources/{SourceName}\n  method: put\n  operationId: UpdateBridgeSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/{FlowArn}/source\n  method: post\n  operationId: AddFlowSources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/{FlowArn}/source/{SourceArn}\n  method: delete\n  operationId: RemoveFlowSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/{FlowArn}/source/{SourceArn}\n  method: put\n  operationId: UpdateFlowSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (33 KB total) ---\n# Full source: https://artifacts.apis.io/amazon-mediaconnect/agentic-access/amazon-mediaconnect-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/amazon-mediaconnect/agentic-access/amazon-mediaconnect-agentic-access.yml
summary_line: 109 operations · 65 acting · 4 human-in-the-loop
tags:
- Amazon Web Services
- Broadcasting
- Live Streaming
- Media
- Media Transport
---
