---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 25
api_specs:
- filename: postnl-shipment-api-openapi.yml
  format: yaml
  label: PostNL Shipment API v4
  slug: shipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-shipment-api-openapi.yml
- filename: postnl-barcode-api-openapi.yml
  format: yaml
  label: PostNL Barcode API
  slug: barcode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-barcode-api-openapi.yml
- filename: postnl-confirming-api-openapi.yml
  format: yaml
  label: PostNL Confirming API
  slug: confirming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-confirming-api-openapi.yml
- filename: postnl-labelling-api-openapi.yml
  format: yaml
  label: PostNL Labelling API
  slug: labelling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-labelling-api-openapi.yml
- filename: postnl-shippingstatus-api-openapi.yml
  format: yaml
  label: PostNL Shipping Status API
  slug: shippingstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-shippingstatus-api-openapi.yml
- filename: postnl-checkout-api-openapi.yml
  format: yaml
  label: PostNL Checkout API
  slug: checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-checkout-api-openapi.yml
- filename: postnl-postalcode-check-api-openapi.yml
  format: yaml
  label: PostNL Checkout Postalcode Check API
  slug: postalcode-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-postalcode-check-api-openapi.yml
- filename: postnl-deliverydate-api-openapi.yml
  format: yaml
  label: PostNL Deliverydate API
  slug: deliverydate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-deliverydate-api-openapi.yml
- filename: postnl-locations-api-openapi.yml
  format: yaml
  label: PostNL Locations API
  slug: locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-locations-api-openapi.yml
- filename: postnl-timeframes-api-openapi.yml
  format: yaml
  label: PostNL Timeframes API
  slug: timeframes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-timeframes-api-openapi.yml
- filename: postnl-consigments-api-openapi.yml
  format: yaml
  label: PostNL Consigments API
  slug: postnl-consigments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-consigments-api-openapi.yml
- filename: postnl-address-api-openapi.yml
  format: yaml
  label: PostNL Address API
  slug: postnl-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-address-api-openapi.yml
consequence_counts:
  physical: 8
  read: 25
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PostNL Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipment/delivery/v4/barcode
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipment/delivery/v4/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipment/delivery/v4/label
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipment/delivery/v4/labelconfirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipment/delivery/v4/return/generate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipment/v1/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipment/v2/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipment/v2_2/label
operation_count: 34
overview: 'PostNL exposes 34 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 1 write, and 8 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PostNL
provider_slug: postnl
slug: postnl-agentic-access
source_filename: postnl-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/postnl-address-benelux-api-openapi.yml, openapi/postnl-address-insight-api-openapi.yml,\n  openapi/postnl-address-international-api-openapi.yml, openapi/postnl-address-netherlands-api-openapi.yml,\n  openapi/postnl-barcode-api-openapi.yml, openapi/postnl-checkout-api-openapi.yml, openapi/postnl-company-check-api-openapi.yml,\n  openapi/postnl-confirming-api-openapi.yml, openapi/postnl-deliverydate-api-openapi.yml, openapi/postnl-labelling-api-openapi.yml,\n  openapi/postnl-locations-api-openapi.yml, openapi/postnl-postalcode-check-api-openapi.yml,\n  openapi/postnl-shipment-api-openapi.yml, openapi/postnl-shippingstatus-api-openapi.yml, openapi/postnl-timeframes-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\n\
  summary:\n  operations: 34\n  by_action_class:\n    connected: 25\n    acting: 9\n  by_consequence:\n    read: 25\n    write: 1\n    physical: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/address/benelux\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /address/national/insight/v1/basic\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/address/international\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/address/netherlands\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/v1_1/barcode\n  method: get\n  operationId: GenerateBarcode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/v1/checkout\n  method: post\n  operationId: Checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /company/search/v3/companysearch\n  method: get\n  operationId: CompanyCheckAPI1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/search/v3/companynameandaddress\n\
  \  method: get\n  operationId: CompanyCheckAPI2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/search/v3/companyaddress\n  method: get\n  operationId: CompanyCheckAPI3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/search/v3/companyphone\n  method: get\n  operationId: CompanyCheckAPI4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/v2/confirm\n  method: post\n  operationId: ConfirmShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipment/v2_2/calculate/date/delivery\n  method: get\n  operationId: CalculateDeliveryDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/v2_2/calculate/date/shipping\n  method: get\n  operationId: CalculateShippingDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/v2_2/label\n  method: post\n  operationId: GenerateLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipment/v2_1/locations/nearest\n\
  \  method: get\n  operationId: GetPickupLocationsByAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/v2_1/locations/nearest/geocode\n  method: get\n  operationId: GetPickupLocationsByCoordinates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/v2_1/locations/area\n  method: get\n  operationId: GetPickupLocationsWithinArea\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/v2_1/locations/lookup\n  method: get\n  operationId: GetPickupLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/checkout/v1/postalcodecheck\n  method:\
  \ get\n  operationId: CheckoutPostalcodeCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/delivery/v4/barcode\n  method: post\n  operationId: CreateBarcodes\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipment/delivery/v4/confirm\n  method: post\n  operationId: ConfirmShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /shipment/delivery/v4/label\n  method: post\n  operationId: CreateLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipment/delivery/v4/locations/near-coordinates\n  method: post\n  operationId: GetPickupLocationsByCoordinates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/delivery/v4/locations/lookup\n  method: post\n  operationId: GetPickupLocationLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/delivery/v4/locations/near-address\n\
  \  method: post\n  operationId: GetPickupLocationsByAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/delivery/v4/return/generate\n  method: post\n  operationId: CreateReturnShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipment/delivery/v4/labelconfirm\n  method: post\n  operationId: CreateShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /shipment/delivery/v4/timeframe/multipleservices\n  method: post\n  operationId: GetDeliveryDateWithMultipleServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/delivery/v4/timeframe/singleservice\n  method: post\n  operationId: GetDeliveryDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/v2/status/barcode/{barcode}\n  method: get\n  operationId: GetStatusByBarcode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/v2/status/reference/{referenceId}\n  method: get\n  operationId: GetStatusByReference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/v2/status/signature/{barcode}\n  method: get\n  operationId: GetShipmentSignature\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/v2/status/{customernumber}/updatedshipments\n  method: get\n  operationId: GetUpdatedStatusByCustomerNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/v2_1/calculate/timeframes\n  method: get\n  operationId: RetrieveDeliveryTimeframes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/postnl/agentic-access/postnl-agentic-access.yml
summary_line: 34 operations · 9 acting
tags:
- Company
- Shipping
- Logistics
- Postal
- Netherlands
- Parcel
- Address Validation
- E-Commerce
---
