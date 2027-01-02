---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 12
api_specs:
- filename: dpd-group-countries-api-openapi.yml
  format: yaml
  label: DPD Geo Countries API
  slug: geoapi-countries
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-countries-api-openapi.yml
- filename: dpd-group-customers-api-openapi.yml
  format: yaml
  label: DPD Geo Customers API
  slug: geoapi-customers
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-customers-api-openapi.yml
- filename: dpd-group-me-api-openapi.yml
  format: yaml
  label: DPD Geo Me API
  slug: geoapi-me
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-me-api-openapi.yml
- filename: dpd-group-parcels-api-openapi.yml
  format: yaml
  label: DPD Geo Parcels API
  slug: geoapi-parcels
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-parcels-api-openapi.yml
- filename: dpd-group-pickup-orders-api-openapi.yml
  format: yaml
  label: DPD Geo Pickup Orders API
  slug: geoapi-pickup-orders
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-pickup-orders-api-openapi.yml
- filename: dpd-group-shipments-api-openapi.yml
  format: yaml
  label: DPD Geo Shipments API
  slug: geoapi-shipments
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-shipments-api-openapi.yml
- filename: dpd-group-shipping-services-api-openapi.yml
  format: yaml
  label: DPD Geo Shipping Services API
  slug: geoapi-shipping-services
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-shipping-services-api-openapi.yml
- filename: dpd-group-shipping-api-openapi.yml
  format: yaml
  label: DPD META-API Shipment
  slug: meta-api-shipping
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-shipping-api-openapi.yml
- filename: dpd-group-courierordertag-api-openapi.yml
  format: yaml
  label: DPD Group Courier Order Tag API
  slug: dpd-group-courierordertag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-courierordertag-api-openapi.yml
- filename: dpd-group-dropoffpintag-api-openapi.yml
  format: yaml
  label: DPD Group Drop Off Pin Tag API
  slug: dpd-group-dropoffpintag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-dropoffpintag-api-openapi.yml
- filename: dpd-group-labelsprotocolstag-api-openapi.yml
  format: yaml
  label: DPD Group Labels Protocols Tag API
  slug: dpd-group-labelsprotocolstag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-labelsprotocolstag-api-openapi.yml
- filename: dpd-group-packagesparcelstag-api-openapi.yml
  format: yaml
  label: DPD Group Packages Parcels Tag API
  slug: dpd-group-packagesparcelstag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-packagesparcelstag-api-openapi.yml
- filename: dpd-group-postalcodetag-api-openapi.yml
  format: yaml
  label: DPD Group Postal Code Tag API
  slug: dpd-group-postalcodetag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-postalcodetag-api-openapi.yml
- filename: dpd-group-returnparceltag-api-openapi.yml
  format: yaml
  label: DPD Group Return Parcel Tag API
  slug: dpd-group-returnparceltag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-returnparceltag-api-openapi.yml
consequence_counts:
  physical: 24
  read: 12
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DPD Group Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /pickup-orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /pickup-orders/{pickupOrderId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /public/courierorder/v1/packagesPickupCall
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /public/courierorder/v1/packagesPickupCall
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /public/courierorder/v1/packagesPickupCall
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /public/shipment/v1/appendParcelsToPackage
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /public/shipment/v1/generateDomesticReturnLabel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /public/shipment/v1/generateDropOffPin
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /public/shipment/v1/generateInternationalPackageNumbers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /public/shipment/v1/generatePackagesNumbers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /public/shipment/v1/generateProtocol
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /public/shipment/v1/generateReturnLabel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /public/shipment/v1/generateReturnPackages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /public/shipment/v1/generateShipment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /public/shipment/v1/generateSpedLabels
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipping/v1/colreq
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipping/v1/label
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipping/v1/login
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipping/v1/pickupscheduling
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipping/v1/shipment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipping/v2/colreq
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipping/v2/pickupscheduling
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipping/v2/shipment
operation_count: 38
overview: 'DPD Group exposes 38 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 2 write, and 24 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DPD Group
provider_slug: dpd-group
slug: dpd-group-agentic-access
source_filename: dpd-group-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/dpd-group-countries-api-openapi.yml, openapi/dpd-group-courierordertag-api-openapi.yml,\n  openapi/dpd-group-customers-api-openapi.yml, openapi/dpd-group-dropoffpintag-api-openapi.yml,\n  openapi/dpd-group-labelsprotocolstag-api-openapi.yml, openapi/dpd-group-me-api-openapi.yml,\n  openapi/dpd-group-packagesparcelstag-api-openapi.yml, openapi/dpd-group-parcels-api-openapi.yml,\n  openapi/dpd-group-pickup-orders-api-openapi.yml, openapi/dpd-group-postalcodetag-api-openapi.yml,\n  openapi/dpd-group-returnparceltag-api-openapi.yml, openapi/dpd-group-shipments-api-openapi.yml,\n  openapi/dpd-group-shipping-api-openapi.yml, openapi/dpd-group-shipping-services-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\n\
  summary:\n  operations: 38\n  by_action_class:\n    connected: 12\n    acting: 26\n  by_consequence:\n    read: 12\n    physical: 24\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /countries\n  method: get\n  operationId: getCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/courierorder/v1/courierOrderAvailability\n  method: get\n  operationId: getCourierOrderAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/courierorder/v1/packagesPickupCall\n  method: post\n  operationId: packagesPickupCallInsert\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/courierorder/v1/packagesPickupCall\n  method: delete\n  operationId: packagesPickupCallDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/courierorder/v1/packagesPickupCall\n  method: patch\n  operationId: packagesPickupCallUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /customers\n  method: get\n  operationId: getCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customerDSW}/addresses\n  method: get\n  operationId: getCustomersByCustomerDSWAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/shipment/v1/generateDropOffPin\n  method: post\n  operationId: generateDropOffPin\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/shipment/v1/generateSpedLabels\n  method: post\n  operationId: generateSpedLabels\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/shipment/v1/generateProtocol\n  method: post\n  operationId: generateProtocol\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/shipment/v1/generatePackagesNumbers\n  method: post\n\
  \  operationId: generatePackagesNumbers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/shipment/v1/generateInternationalPackageNumbers\n  method: post\n  operationId: generateInternationalPackageNumbers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/shipment/v1/generateShipment\n  method: post\n  operationId: generateShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/shipment/v1/appendParcelsToPackage\n  method: post\n  operationId: appendParcelsToPackage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parcels\n  method: get\n  operationId: getParcels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parcels/labels\n  method: post\n  operationId: postParcelsLabels\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parcels/{parcelIdent}/labels\n  method: post\n  operationId: postParcelsByParcelIdentLabels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parcels/tracking\n  method: post\n  operationId: postParcelsTracking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parcels/{parcelIdent}/tracking\n  method: get\n  operationId: getParcelsByParcelIdentTracking\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parcels/{parcelIdent}/drop-off-codes\n  method: post\n  operationId: postParcelsByParcelIdentDropOffCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pickup-orders\n  method: post\n  operationId: postPickupOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pickup-orders/{pickupOrderId}\n  method: delete\n  operationId: deletePickupOrdersByPickupOrderId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pickup-orders/{pickupOrderId}\n  method: get\n  operationId: getPickupOrdersByPickupOrderId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/routing/v1/postalCode\n  method: get\n  operationId: findPostalCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/shipment/v1/generateReturnLabel\n  method: post\n  operationId: generateReturnLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/shipment/v1/generateDomesticReturnLabel\n  method: post\n  operationId: generateDomesticReturnLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/shipment/v1/generateReturnPackages\n  method: post\n  operationId: generateReturnPackages\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /shipments\n  method: post\n  operationId: postShipments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipping/v2/shipment\n  method: post\n  operationId: shippingV2ShipmentPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipping/v2/pickupscheduling\n  method: post\n  operationId: shippingV2PickupschedulingPost\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipping/v2/colreq\n  method: post\n  operationId: shippingV2ColreqPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipping/v1/shipment\n  method: post\n  operationId: shippingV1ShipmentPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipping/v1/pickupscheduling\n  method: post\n  operationId: shippingV1PickupschedulingPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipping/v1/login\n  method: post\n  operationId: shippingV1LoginPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipping/v1/label\n  method: post\n  operationId: shippingV1LabelPost\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipping/v1/colreq\n  method: post\n  operationId: shippingV1ColreqPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipping-services\n  method: get\n  operationId: getShippingServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/dpd-group/agentic-access/dpd-group-agentic-access.yml
summary_line: 38 operations · 26 acting
tags:
- Logistics
- Parcel
- Shipping
- Tracking
- Carrier
---
