---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 34
api_specs:
- filename: traqocontainer-com-account-api-openapi.yml
  format: yaml
  label: Traqo Ocean Account API
  slug: traqocontainer-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-account-api-openapi.yml
- filename: traqocontainer-com-carriers-api-openapi.yml
  format: yaml
  label: Traqo Ocean Carriers API
  slug: traqocontainer-com-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-carriers-api-openapi.yml
- filename: traqocontainer-com-container-api-openapi.yml
  format: yaml
  label: Traqo Ocean Container API
  slug: traqocontainer-com-container-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-container-api-openapi.yml
- filename: traqocontainer-com-disruptions-api-openapi.yml
  format: yaml
  label: Traqo Ocean Disruptions API
  slug: traqocontainer-com-disruptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-disruptions-api-openapi.yml
- filename: traqocontainer-com-history-api-openapi.yml
  format: yaml
  label: Traqo Ocean History API
  slug: traqocontainer-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-history-api-openapi.yml
- filename: traqocontainer-com-info-api-openapi.yml
  format: yaml
  label: Traqo Ocean Info API
  slug: traqocontainer-com-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-info-api-openapi.yml
- filename: traqocontainer-com-oauth2-api-openapi.yml
  format: yaml
  label: Traqo Ocean Oauth2 API
  slug: traqocontainer-com-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-oauth2-api-openapi.yml
- filename: traqocontainer-com-ocean-api-openapi.yml
  format: yaml
  label: Traqo Ocean Ocean API
  slug: traqocontainer-com-ocean-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-ocean-api-openapi.yml
- filename: traqocontainer-com-ports-api-openapi.yml
  format: yaml
  label: Traqo Ocean Ports API
  slug: traqocontainer-com-ports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-ports-api-openapi.yml
- filename: traqocontainer-com-references-api-openapi.yml
  format: yaml
  label: Traqo Ocean References API
  slug: traqocontainer-com-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-references-api-openapi.yml
- filename: traqocontainer-com-route-api-openapi.yml
  format: yaml
  label: Traqo Ocean Route API
  slug: traqocontainer-com-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-route-api-openapi.yml
- filename: traqocontainer-com-sharing-api-openapi.yml
  format: yaml
  label: Traqo Ocean Sharing API
  slug: traqocontainer-com-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-sharing-api-openapi.yml
- filename: traqocontainer-com-shipments-api-openapi.yml
  format: yaml
  label: Traqo Ocean Shipments API
  slug: traqocontainer-com-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-shipments-api-openapi.yml
- filename: traqocontainer-com-vessels-api-openapi.yml
  format: yaml
  label: Traqo Ocean Vessels API
  slug: traqocontainer-com-vessels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-vessels-api-openapi.yml
- filename: traqocontainer-com-voyages-api-openapi.yml
  format: yaml
  label: Traqo Ocean Voyages API
  slug: traqocontainer-com-voyages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-voyages-api-openapi.yml
- filename: traqocontainer-com-reference-api-openapi.yml
  format: yaml
  label: Traqo Ocean Reference API
  slug: traqocontainer-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-reference-api-openapi.yml
- filename: traqocontainer-com-tracking-api-openapi.yml
  format: yaml
  label: Traqo Ocean Tracking API
  slug: traqocontainer-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-tracking-api-openapi.yml
consequence_counts:
  physical: 10
  read: 34
  safety-critical: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Traqo Ocean Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v4/shipments/{shipmentId}/tracking
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /ocean/shipments/{shipment_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /references/{referenceId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /shipments/{id}/share
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v4/shipments/tracking
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v4/shipments/tracking
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /ocean/shipments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /ocean/shipments/{shipment_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipments/retry-failed
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /shipments/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /shipments/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /shipments/{id}/containers/{number}/milestones
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipments/{id}/share
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /track
operation_count: 50
overview: 'Traqo Ocean exposes 50 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 read, 2 write, 10 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Traqo Ocean
provider_slug: traqocontainer-com
slug: traqocontainer-com-agentic-access
source_filename: traqocontainer-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/traqocontainer-com-openapi.yml, openapi/traqocontainer-com-project44-openapi.yml,\n  openapi/traqocontainer-com-searates-openapi.yml, openapi/traqocontainer-com-shipsgo-openapi.yml,\n  openapi/traqocontainer-com-vizion-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 50\n  by_action_class:\n    connected: 34\n    acting: 16\n  by_consequence:\n    read: 34\n    physical: 10\n    safety-critical: 4\n    write: 2\n  human_in_the_loop_required: 4\noperations:\n- path: /container/{number}\n  method: get\n  operationId: trackContainer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /bl/{number}\n  method: get\n  operationId: trackBillOfLading\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /track\n  method: post\n  operationId: bulkTrack\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /carriers/lookup\n  method: get\n  operationId: lookupCarrier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /carriers\n  method: get\n  operationId: listCarriers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /shipments\n  method: get\n  operationId: listShipments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/usage\n  method: get\n  operationId: getAccountUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipments/{id}/share\n  method: post\n  operationId: createShipmentShare\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipments/{id}/share\n  method: delete\n  operationId: revokeShipmentShare\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /shipments/retry-failed\n  method: post\n  operationId: retryFailedShipments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipments/{id}\n  method: get\n  operationId: getShipment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipments/{id}\n  method: patch\n  operationId: correctShipment\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipments/{id}\n  method: delete\n  operationId: untrackShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipments/{id}/containers/{number}/milestones\n  method: patch\n  operationId: setContainerMilestones\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vessel/track\n  method: get\n  operationId: trackVessel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /voyage/schedules\n  method: get\n  operationId: voyageSchedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ports/congestion\n  method: get\n  operationId: congestionBoard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ports/{locode}/dwell\n  method: get\n  operationId: portDwell\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /ports\n  method: get\n  operationId: searchPorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ports/{locode}/congestion\n  method: get\n  operationId: portCongestion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /disruptions\n  method: get\n  operationId: listDisruptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /disruptions/{id}\n  method: get\n  operationId: getDisruption\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipments/{id}/disruptions\n  method: get\n  operationId: shipmentDisruptions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/oauth2/token\n  method: post\n  operationId: createAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v4/shipments/tracking\n  method: post\n  operationId: createShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v4/shipments/tracking\n  method: put\n  operationId: upsertShipment\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v4/shipments/{shipmentId}/tracking\n  method: get\n  operationId: getShipment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/shipments/{shipmentId}/tracking\n  method: delete\n  operationId: deleteShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v4/shipments/{shipmentId}/tracking/history\n\
  \  method: get\n  operationId: getShipmentHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/shipments/{shipmentId}/eventhistory\n  method: get\n  operationId: getShipmentEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/shipments/{shipmentId}/positionhistory\n  method: get\n  operationId: getShipmentPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracking\n  method: get\n  operationId: tracking-by-any-number\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /container\n  method: get\n  operationId: tracking-by-container\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference\n  method: get\n  operationId: tracking-by-bl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /route\n  method: get\n  operationId: route-information\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /info/sealines\n  method: get\n  operationId: shipping-lines-info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history\n  method: get\n  operationId: historical-data\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history?id={id}\n\
  \  method: get\n  operationId: historical-data-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ocean/carriers\n  method: get\n  operationId: listOceanCarriers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ocean/shipments\n  method: post\n  operationId: createOceanShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ocean/shipments\n  method: get\n  operationId: listOceanShipments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /ocean/shipments/{shipment_id}\n  method: get\n  operationId: getOceanShipment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ocean/shipments/{shipment_id}\n  method: patch\n  operationId: updateOceanShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ocean/shipments/{shipment_id}\n  method: delete\n  operationId: deleteOceanShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /references\n  method: post\n  operationId: createReference\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /references\n  method: get\n  operationId: listReferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /references/{referenceId}\n  method: get\n  operationId: getReference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /references/{referenceId}\n  method: delete\n  operationId: deactivateReference\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /references/{referenceId}/updates\n  method: get\n  operationId: listReferenceUpdates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /carriers\n  method: get\n  operationId: listCarriers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/traqocontainer-com/agentic-access/traqocontainer-com-agentic-access.yml
summary_line: 50 operations · 16 acting · 4 human-in-the-loop
tags:
- Company
- Container Tracking
- Ocean Freight
- Logistics
- Shipping
- Bill of Lading
- Supply Chain Visibility
- Webhook
---
