---
acting_count: 33
action_class_counts:
  acting: 33
  connected: 22
api_specs:
- filename: shippypro-addresses-api-openapi.yml
  format: yaml
  label: Shippypro Addresses API
  slug: shippypro-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-addresses-api-openapi.yml
- filename: shippypro-carriers-api-openapi.yml
  format: yaml
  label: Shippypro Carriers API
  slug: shippypro-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-carriers-api-openapi.yml
- filename: shippypro-dropoff-points-api-openapi.yml
  format: yaml
  label: Shippypro Dropoff Points API
  slug: shippypro-dropoff-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-dropoff-points-api-openapi.yml
- filename: shippypro-manifest-api-openapi.yml
  format: yaml
  label: Shippypro Manifest API
  slug: shippypro-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-manifest-api-openapi.yml
- filename: shippypro-marketplaces-api-openapi.yml
  format: yaml
  label: Shippypro Marketplaces API
  slug: shippypro-marketplaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-marketplaces-api-openapi.yml
- filename: shippypro-monitoring-api-openapi.yml
  format: yaml
  label: Shippypro Monitoring API
  slug: shippypro-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-monitoring-api-openapi.yml
- filename: shippypro-orders-api-openapi.yml
  format: yaml
  label: Shippypro Orders API
  slug: shippypro-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-orders-api-openapi.yml
- filename: shippypro-paperless-api-openapi.yml
  format: yaml
  label: Shippypro Paperless API
  slug: shippypro-paperless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-paperless-api-openapi.yml
- filename: shippypro-pickup-api-openapi.yml
  format: yaml
  label: Shippypro Pickup API
  slug: shippypro-pickup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-pickup-api-openapi.yml
- filename: shippypro-printing-api-openapi.yml
  format: yaml
  label: Shippypro Printing API
  slug: shippypro-printing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-printing-api-openapi.yml
- filename: shippypro-shipments-api-openapi.yml
  format: yaml
  label: Shippypro Shipments API
  slug: shippypro-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-shipments-api-openapi.yml
- filename: shippypro-webhooks-api-openapi.yml
  format: yaml
  label: Shippypro Webhooks API
  slug: shippypro-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-webhooks-api-openapi.yml
- filename: shippypro-white-labels-api-openapi.yml
  format: yaml
  label: Shippypro White Labels API
  slug: shippypro-white-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-white-labels-api-openapi.yml
consequence_counts:
  physical: 20
  read: 22
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Shippypro Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/ArchiveOrders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/CloseMasterShipment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/CloseShipments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/CreateCrossBorderInvoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/CreateInvoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/CreateMasterShipment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/DeletePendingOrder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/Edit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/Edit-Partial
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/EditPendingOrders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/IsPendingOrder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/MarkOrdersAsPrinted
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/PrintOrder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/PrintOrderBySKU
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/PutOrder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/PutShippedOrder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/Ship
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/UpdateOrders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/UploadPaperlessPostShip
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/VoidShipments
operation_count: 55
overview: 'Shippypro exposes 55 API operations that an AI agent could call, of which 33 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 13 write, and 20 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Shippypro
provider_slug: shippypro
slug: shippypro-agentic-access
source_filename: shippypro-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/shippypro-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 55\n  by_action_class:\n    acting: 33\n    connected: 22\n  by_consequence:\n    physical: 20\n    read: 22\n    write: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/Ship\n  method: post\n  operationId: Ship\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/Edit\n  method: post\n  operationId: Edit\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/Edit-Partial\n  method: post\n  operationId: EditPartial\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/GetRates\n  method: post\n  operationId: GetRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/GetTracking\n  method: post\n  operationId: GetTracking\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/CheckAddress\n  method: post\n  operationId: CheckAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/IsResidentialAddress\n  method: post\n  operationId: IsResidentialAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/BookPickup\n  method: post\n  operationId: BookPickup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/GetPickups\n  method: post\n  operationId: GetPickups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/CancelPickup\n  method: post\n  operationId: CancelPickup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/GetPickupAvailability\n  method: post\n  operationId: GetPickupAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/GetMarketplaces\n\
  \  method: post\n  operationId: GetMarketplaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/GetCarriers\n  method: post\n  operationId: GetCarriers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/GetCarrierOptions\n  method: post\n  operationId: GetCarrierOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/GetCarrierPackagesTypes\n  method: post\n  operationId: GetCarrierPackagesTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/CreateManifest\n  method: post\n  operationId: CreateManifest\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/GetManifest\n  method: post\n  operationId: GetManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/DeleteManifest\n  method: post\n  operationId: DeleteManifest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/CloseShipments\n  method: post\n  operationId: CloseShipments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/UploadPaperlessDocumentation\n  method: post\n  operationId: UploadPaperlessDocumentation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/DeletePaperlessDocumentation\n  method: post\n  operationId: DeletePaperlessDocumentation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/UploadPaperlessPostShip\n\
  \  method: post\n  operationId: UploadPaperlessPostShip\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/CreateCrossBorderInvoice\n  method: post\n  operationId: CreateCrossBorderInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/GetOrder\n  method: post\n  operationId: GetOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/ArchiveOrders\n  method: post\n  operationId: ArchiveOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/UpdateOrders\n  method: post\n  operationId: UpdateOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/PutOrder\n  method: post\n  operationId: PutOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/VoidShipments\n  method: post\n  operationId: VoidShipments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/GetLabelUrl\n  method: post\n  operationId: GetLabelUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/GetPendingOrders\n  method: post\n  operationId: GetPendingOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/GetShippedOrders\n  method: post\n  operationId: GetShippedOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/DeletePendingOrder\n  method: post\n  operationId: DeletePendingOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/IsPendingOrder\n  method: post\n  operationId: IsPendingOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/EditPendingOrders\n  method: post\n  operationId: EditPendingOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/PutShippedOrder\n  method: post\n  operationId: PutShippedOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/GetPOD\n  method: post\n  operationId: GetPOD\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/GetPODDocument\n  method: post\n  operationId: GetPODDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/GetDetailedPricing\n  method: post\n  operationId: GetDetailedPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/CreateInvoice\n  method: post\n  operationId: CreateInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/MarkOrdersAsPrinted\n\
  \  method: post\n  operationId: MarkOrdersAsPrinted\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/GetShipmentsReport\n  method: post\n  operationId: GetShipmentsReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/GetReturnsReport\n  method: post\n  operationId: GetReturnsReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/CreateMasterShipment\n  method: post\n  operationId: CreateMasterShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/CloseMasterShipment\n  method: post\n  operationId: CloseMasterShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/GetPrinters\n  method: post\n  operationId: GetPrinters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/PrintOrder\n  method: post\n  operationId: PrintOrder\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/PrintOrderBySKU\n  method: post\n  operationId: PrintOrderBySKU\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/GetDropOffPoints\n  method: post\n  operationId: GetDropOffPoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/GetDropOffInfo\n  method: post\n  operationId: GetDropOffInfo\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/GetLoginToken\n  method: post\n  operationId: GetLoginToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/RegisterNewUser\n  method: post\n  operationId: RegisterNewUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/BlockUser\n  method: post\n  operationId: BlockUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/UnblockUser\n  method: post\n  operationId: UnblockUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/GetCustomers\n  method: post\n  operationId: GetCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Ping\n  method: post\n  operationId: Ping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/shippypro/agentic-access/shippypro-agentic-access.yml
summary_line: 55 operations · 33 acting
tags:
- Shipping
- E-Commerce
- Logistics
- Integration
- Company
---
