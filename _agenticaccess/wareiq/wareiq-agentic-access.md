---
acting_count: 60
action_class_counts:
  acting: 60
  connected: 29
api_specs:
- filename: wareiq-core-api-openapi.yml
  format: yaml
  label: WareIQ Core API
  slug: wareiq-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wareiq/openapi/wareiq-core-api-openapi.yml
- filename: wareiq-orders-api-openapi.yml
  format: yaml
  label: WareIQ Orders API
  slug: wareiq-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wareiq/openapi/wareiq-orders-api-openapi.yml
- filename: wareiq-products-api-openapi.yml
  format: yaml
  label: WareIQ Products API
  slug: wareiq-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wareiq/openapi/wareiq-products-api-openapi.yml
- filename: wareiq-webhooks-api-openapi.yml
  format: yaml
  label: WareIQ Webhooks API
  slug: wareiq-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wareiq/openapi/wareiq-webhooks-api-openapi.yml
consequence_counts:
  physical: 46
  read: 29
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WareIQ Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /celery/shipping/v1/force_run
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /celery/shipping/v1/run
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /downloads/v1/invoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /downloads/v1/manifest
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /downloads/v1/packlist
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /downloads/v1/picklist
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /downloads/v1/shiplabels
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /downloads/v1/{type}/{subset}/download
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/add
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/v1/badges/shopify
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/v1/bulkAssignPickup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/v1/bulkcancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/v1/bulkupdate/{mark_op}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/v1/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/v1/create_return/{unique_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/v1/manifests
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /orders/v1/order/{unique_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/v1/serviceability
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/v1/shipments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/v1/shipments/track
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/v1/updateNdr
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/v1/upload
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/v2/actions/cod/accept
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/v2/actions/cod/reject
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/v2/actions/manifests/create
operation_count: 89
overview: 'WareIQ exposes 89 API operations that an AI agent could call, of which 60 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read, 14 write, and 46 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WareIQ
provider_slug: wareiq
slug: wareiq-agentic-access
source_filename: wareiq-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/wareiq-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 89\n  by_action_class:\n    acting: 60\n    connected: 29\n  by_consequence:\n    physical: 46\n    read: 29\n    write: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /orders/v2/update/weight_dimension\n  method: post\n  operationId: ordersUpdateWeightAndDimension\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/update/pickup_points\n\
  \  method: patch\n  operationId: ordersUpdatePickupoint\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/update/pickup_points\n  method: post\n  operationId: ordersBulkChangeV2AssignPickups\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/update/customer_info\n  method: post\n  operationId: ordersUpdateCustomerDetails\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/actions/cod/accept\n  method: post\n  operationId: ordersUpdateCodAccept\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/actions/cod/reject\n  method: post\n  operationId: ordersUpdateCodReject\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/actions/shipping_provider\n  method: post\n  operationId: ordersUpdateShippingProvider\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/update/b2b_documents\n  method: post\n  operationId: ordersUpdateB2BDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/orders/{type}/{subset}\n\
  \  method: post\n  operationId: ordersV2OrdersList\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/forward/create\n  method: post\n  operationId: ordersV2AddOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/returns/create\n  method: post\n  operationId: ordersV2CreateReturnOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/{unique_id}\n  method: post\n  operationId: ordersV2OrderDetails\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/cancel\n  method: post\n  operationId: ordersV2CancelOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/orders/{type}/{subset}/filters\n  method: get\n  operationId: ordersV2FilterDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/v2/manifests/{manifest_id}\n  method: get\n  operationId: pickupsPickupOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/v2/actions/manifests/create\n  method: post\n  operationId: pickupsRequestPickups\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/upload\n\
  \  method: post\n  operationId: ordersBulkChangeV2CreateOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/mark/{order_status}\n  method: post\n  operationId: ordersBulkChangeV2OrderStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/ivr/call\n  method: get\n  operationId: ivrIvrCall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/v2/ivr/call_history\n  method: get\n  operationId: ivrIvrCallHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/v2/ivr/callback/{ivr_id}\n  method: post\n  operationId: ivrIvrPassThrough\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /downloads/v1/{type}/{subset}/download\n  method: post\n  operationId: downloadsDownloadOrdersV2\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /downloads/v1/manifests/{manifest_id}/all\n  method: get\n  operationId: downloadsDownloadPickupOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /downloads/v1/shiplabels\n  method: post\n  operationId: downloadsDownloadShiplabels\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /downloads/v1/invoice\n  method: post\n  operationId: downloadsDownloadInvoices\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /downloads/v1/picklist\n  method: post\n  operationId: downloadsDownloadPickList\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /downloads/v1/packlist\n  method: post\n  operationId: downloadsDownloadPackList\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /downloads/v1/manifest\n  method: post\n  operationId: downloadsDownloadManifests\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /downloads/v1/list\n  method: post\n  operationId: downloadsGetDownloadsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipping/v1/pincode_serviceability\n  method: post\n  operationId: serviceabilityServiceability\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipping/v1/pincode_serviceability\n  method: get\n  operationId: serviceabilityServiceability2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/v1/badges/shopify\n  method: post\n  operationId: serviceabilityServiceabilityBadgeShopify\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipping/v1/couriers/estimates\n  method: post\n  operationId: serviceabilityShippableCouriers\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracking/v1/shipments/{awb}/all\n  method: get\n  operationId: trackTrackAnOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracking/v1/shipments/{awb}/wiq\n  method: get\n  operationId: trackTrackShipments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipping/v1/shipments\n  method: post\n  operationId: shippingShipments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /celery/shipping/v1/run\n  method: post\n  operationId: shippingShipOrdersBasedOnShippingRules\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /celery/shipping/v1/force_run\n  method: post\n  operationId: shippingShipOrdersForcefullyWithACourier\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /warehouses/v1/pickups_and_returns/list\n  method: get\n  operationId: warehousesPickupWarehouseDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/v2/failed\n  method: get\n  operationId: ordersFailedOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/v2/actions/ndr\n  method: post\n  operationId: ordersUpdateNdr\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/manifests\n  method: post\n\
  \  operationId: ordersManifests\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v1/ship_orders\n  method: get\n  operationId: ordersCouriersList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/v2/invoice/{unique_id}\n  method: get\n  operationId: ordersInvoiceDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /warehouses/v1/pickups_and_returns\n  method: post\n  operationId: pickupsReturnsPickupsAndReturns\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /warehouses/v1/pickups_and_returns\n  method: get\n  operationId: pickupsReturnsListOfPickupsAndReturns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /warehouses/v1/pickups_and_returns\n  method: patch\n  operationId: pickupsReturnsPickupsAndReturns2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /warehouses/v1/wiq\n  method: get\n  operationId: pickupsReturnsAssignWareiqWarehouse\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /warehouses/v1/wiq\n  method: post\n  operationId: pickupsReturnsAssignWareiqWarehouse2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /core/v1/wiqWarehouses\n  method: patch\n  operationId: pickupsReturnsAssignWareiqWarehouses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /core/v1/wiqWarehouses\n  method: get\n  operationId: deprecatedPickupsReturnsAssignWareiqWarehouse\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /core/v1/wiqWarehouses\n  method: post\n  operationId: deprecatedPickupsReturnsAssignWareiqWarehouse2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /warehouses/v1/check_prefix\n  method: post\n  operationId: warehousesCheckWarehousePrefix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /core/v1/childAccounts\n  method: get\n  operationId: clientManagementChildAccountDetails\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/v1/sellers\n  method: patch\n  operationId: sellerApisUpdateSellerInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/v1/sellers\n  method: post\n  operationId: sellerApisAddSellerInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/v1/sellers\n  method: get\n  operationId: sellerApisGetSellerInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/v1/add_sku\n  method: post\n  operationId: productsCreateAProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/v1/master\n  method: post\n  operationId: productsListOfProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/v1/details\n  method: get\n  operationId: productsProductDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/v1/inventory_details\n  method: get\n  operationId: productsInventoryDetails\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/v1/add_combo\n  method: post\n  operationId: productsCreateACombo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/v1/map_channel_products\n  method: post\n  operationId: productsMapAProductToAChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/v1/map_sku\n  method: get\n  operationId: productsUnmapAProductToAChannel\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/v1/upload\n  method: post\n  operationId: deprecatedOrdersBulkChangeCreateOrdersInBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v1/bulkupdate/{mark_op}\n  method: post\n  operationId: deprecatedOrdersBulkChangeUpdateOrdersInBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /orders/v1/bulkcancel\n  method: post\n  operationId: deprecatedOrdersBulkChangeCancelOrdersInBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v1/bulkAssignPickup\n  method: post\n  operationId: deprecatedOrdersBulkChangeAssignPickupsInBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v1/serviceability\n  method: post\n  operationId: deprecatedServiceabilityServiceability\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v1/serviceability\n  method: get\n  operationId: deprecatedServiceabilityServiceability2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{type}/{subset}\n  method: post\n  operationId: deprecatedOrdersOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v1/cancel\n\
  \  method: post\n  operationId: deprecatedOrdersCancelOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v2/{type}/{subset}\n  method: post\n  operationId: deprecatedOrdersOrdersListV2\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/add\n  method: post\n  operationId: deprecatedOrdersAddOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/add\n  method: get\n  operationId: deprecatedOrdersSearchOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/v1/create_return/{unique_id}\n  method: post\n  operationId: deprecatedOrdersCreateReturnOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v1/order/{unique_id}\n  method: get\n  operationId: deprecatedOrdersOrderDetails\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/v1/order/{unique_id}\n  method: patch\n  operationId: deprecatedOrdersOrderDetails2\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v1/failedOrders\n  method: get\n  operationId: deprecatedOrdersFailedOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/v1/manifests\n  method: post\n  operationId: deprecatedOrdersManifests\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v1/updateNdr\n  method: post\n  operationId: deprecatedOrdersUpdateNdr\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v1/invoice/{unique_id}\n  method: get\n  operationId: deprecatedOrdersInvoiceDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /core/v2/clientPickupsAndReturns\n  method: post\n  operationId: deprecatedPickupsReturnsPickupsAndReturns\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /core/v2/clientPickupsAndReturns\n  method: get\n  operationId: deprecatedPickupsReturnsListOfPickupsAndReturns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /core/v2/clientPickupsAndReturns\n  method: patch\n  operationId: deprecatedPickupsReturnsPickupsAndReturns2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /core/v1/updateClientPickupsAndReturnStatus\n  method:\
  \ post\n  operationId: deprecatedWarehousesUpdateStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/v1/track/{awb}\n  method: get\n  operationId: deprecatedTrackTrackAnOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/v1/shipments/track\n  method: post\n  operationId: deprecatedTrackTrackShipments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /orders/v1/shipments\n  method: post\n  operationId: deprecatedShippingShipments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/wareiq/agentic-access/wareiq-agentic-access.yml
summary_line: 89 operations · 60 acting
tags:
- Company
- E-Commerce
- Fulfillment
- Logistics
- Shipping
- Warehousing
- 3PL
- India
- Order Management
---
