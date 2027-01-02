---
acting_count: 40
action_class_counts:
  acting: 40
  connected: 46
api_specs:
- filename: travelkit-dev-airwallex-issuing-api-api-openapi.yml
  format: yaml
  label: TravelKit Airwallex Issuing API
  slug: travelkit-dev-airwallex-issuing-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-airwallex-issuing-api-api-openapi.yml
- filename: travelkit-dev-apaleo-pms-api-api-openapi.yml
  format: yaml
  label: TravelKit Apaleo PMS API
  slug: travelkit-dev-apaleo-pms-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-apaleo-pms-api-api-openapi.yml
- filename: travelkit-dev-avis-budget-group-cars-api-api-openapi.yml
  format: yaml
  label: TravelKit Avis Budget Group Cars API
  slug: travelkit-dev-avis-budget-group-cars-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-avis-budget-group-cars-api-api-openapi.yml
- filename: travelkit-dev-booking-com-demand-api-api-openapi.yml
  format: yaml
  label: TravelKit Booking.com Demand API
  slug: travelkit-dev-booking-com-demand-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-booking-com-demand-api-api-openapi.yml
- filename: travelkit-dev-catalog-api-openapi.yml
  format: yaml
  label: TravelKit Catalog API
  slug: travelkit-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-catalog-api-openapi.yml
- filename: travelkit-dev-duffel-air-api-api-openapi.yml
  format: yaml
  label: TravelKit Duffel Air API
  slug: travelkit-dev-duffel-air-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-duffel-air-api-api-openapi.yml
- filename: travelkit-dev-expedia-group-rapid-api-api-openapi.yml
  format: yaml
  label: TravelKit Expedia Group Rapid API
  slug: travelkit-dev-expedia-group-rapid-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-expedia-group-rapid-api-api-openapi.yml
- filename: travelkit-dev-getyourguide-partner-api-api-openapi.yml
  format: yaml
  label: TravelKit GetYourGuide Partner API
  slug: travelkit-dev-getyourguide-partner-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-getyourguide-partner-api-api-openapi.yml
- filename: travelkit-dev-hotelbeds-hotel-api-api-openapi.yml
  format: yaml
  label: TravelKit Hotelbeds Hotel API
  slug: travelkit-dev-hotelbeds-hotel-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-hotelbeds-hotel-api-api-openapi.yml
- filename: travelkit-dev-platform-discovery-api-openapi.yml
  format: yaml
  label: TravelKit Platform Discovery API
  slug: travelkit-dev-platform-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-platform-discovery-api-openapi.yml
- filename: travelkit-dev-rail-europe-era-api-api-openapi.yml
  format: yaml
  label: TravelKit Rail Europe ERA API
  slug: travelkit-dev-rail-europe-era-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-rail-europe-era-api-api-openapi.yml
- filename: travelkit-dev-records-api-openapi.yml
  format: yaml
  label: TravelKit Records API
  slug: travelkit-dev-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-records-api-openapi.yml
- filename: travelkit-dev-schemas-api-openapi.yml
  format: yaml
  label: TravelKit Schemas API
  slug: travelkit-dev-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-schemas-api-openapi.yml
- filename: travelkit-dev-webhooks-api-openapi.yml
  format: yaml
  label: TravelKit Webhooks API
  slug: travelkit-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-webhooks-api-openapi.yml
consequence_counts:
  physical: 13
  read: 46
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TravelKit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /booking-com/3.1/orders/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /booking-com/3.1/orders/create
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /booking-com/3.1/orders/details
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /booking-com/3.1/orders/preview
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /booking-com/3.3/orders/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /booking-com/3.3/orders/create
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /booking-com/3.3/orders/details
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /booking-com/3.3/orders/preview
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /duffel/air/order_cancellations
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /duffel/air/order_cancellations/{id}/actions/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /duffel/air/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /rail-europe/bookings/{id}/checkout/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /rail-europe/bookings/{id}/refunds
operation_count: 86
overview: 'TravelKit exposes 86 API operations that an AI agent could call, of which 40 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 46 read, 27 write, and 13 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TravelKit
provider_slug: travelkit-dev
slug: travelkit-dev-agentic-access
source_filename: travelkit-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/travelkit-dev-catalog-openapi.yml, openapi/travelkit-dev-mock-platform-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 86\n  by_action_class:\n    connected: 46\n    acting: 40\n  by_consequence:\n    read: 46\n    write: 27\n    physical: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /catalog/v1/index.json\n  method: get\n  operationId: getCatalogIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/v1/mcp/{slug}.json\n  method: get\n  operationId: getMcpRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/v1/skill/{slug}.json\n  method: get\n  operationId: getSkillRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/v1/api/{slug}.json\n  method: get\n  operationId: getApiRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/v1/provider/{slug}.json\n  method: get\n  operationId: getProviderRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/v1/agent/{slug}.json\n  method: get\n  operationId: getAgentRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/v1/schema/{name}.json\n\
  \  method: get\n  operationId: getRecordSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/v1/collections.json\n  method: get\n  operationId: getCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/v1/claims.json\n  method: get\n  operationId: getListingClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/v1/openapi.json\n  method: get\n  operationId: getOpenApiDescription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: getPlatformIndex\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /index.json\n  method: get\n  operationId: getCatalogIndexJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /_webhooks/events\n  method: get\n  operationId: listWebhookEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /_webhooks/preview\n  method: post\n  operationId:\
  \ previewSignedWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /expedia-rapid/_endpoints\n  method: get\n  operationId: getEndpoints_expedia_rapid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /expedia-rapid/v3/regions\n  method: get\n  operationId: expedia_rapid_get_v3_regions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /expedia-rapid/v3/regions/{region_id}\n  method: get\n  operationId: expedia_rapid_get_v3_regions_region_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /expedia-rapid/v3/properties/content\n  method: get\n  operationId: expedia_rapid_get_v3_properties_content\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /expedia-rapid/v3/properties/availability\n  method: get\n  operationId: expedia_rapid_get_v3_properties_availability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /expedia-rapid/v3/properties/{property_id}/rooms/{room_id}/rates/{rate_id}\n  method: get\n  operationId: expedia_rapid_get_v3_properties_property_id_rooms_room_id_rates_rate_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /expedia-rapid/v3/itineraries\n  method: post\n  operationId: expedia_rapid_post_v3_itineraries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /expedia-rapid/v3/itineraries/{itinerary_id}\n  method: get\n  operationId: expedia_rapid_get_v3_itineraries_itinerary_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /expedia-rapid/v3/itineraries/{itinerary_id}\n  method: delete\n  operationId: expedia_rapid_delete_v3_itineraries_itinerary_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /expedia-rapid/v3/itineraries/{itinerary_id}/rooms/{confirmation_id}\n  method: delete\n  operationId: expedia_rapid_delete_v3_itineraries_itinerary_id_rooms_confirmation_id\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /duffel/_endpoints\n  method: get\n  operationId: getEndpoints_duffel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /duffel/air/offer_requests\n  method: post\n  operationId: duffel_post_air_offer_requests\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /duffel/air/offers/{id}\n  method: get\n  operationId: duffel_get_air_offers_id\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /duffel/air/orders\n  method: post\n  operationId: duffel_post_air_orders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /duffel/air/orders/{id}\n  method: get\n  operationId: duffel_get_air_orders_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /duffel/air/order_cancellations\n  method: post\n  operationId: duffel_post_air_order_cancellations\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /duffel/air/order_cancellations/{id}/actions/confirm\n  method: post\n  operationId: duffel_post_air_order_cancellations_id_actions_confirm\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hotelbeds/_endpoints\n  method: get\n  operationId: getEndpoints_hotelbeds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hotelbeds/hotel-api/1.0/hotels\n  method: post\n  operationId: hotelbeds_post_hotel_api_1_0_hotels\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hotelbeds/hotel-api/1.0/checkrates\n  method: post\n  operationId: hotelbeds_post_hotel_api_1_0_checkrates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hotelbeds/hotel-api/1.0/bookings\n  method: post\n  operationId: hotelbeds_post_hotel_api_1_0_bookings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /hotelbeds/hotel-api/1.0/bookings/{reference}\n  method: get\n  operationId: hotelbeds_get_hotel_api_1_0_bookings_reference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hotelbeds/hotel-api/1.0/bookings/{reference}\n  method: delete\n  operationId: hotelbeds_delete_hotel_api_1_0_bookings_reference\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking-com/_endpoints\n  method: get\n  operationId: getEndpoints_booking_com\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking-com/3.3/accommodations/search\n\
  \  method: post\n  operationId: booking_com_post_3_3_accommodations_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking-com/3.3/accommodations/availability\n  method: post\n  operationId: booking_com_post_3_3_accommodations_availability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking-com/3.3/orders/preview\n  method: post\n  operationId: booking_com_post_3_3_orders_preview\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking-com/3.3/orders/create\n  method: post\n  operationId: booking_com_post_3_3_orders_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking-com/3.3/orders/details\n  method: post\n  operationId: booking_com_post_3_3_orders_details\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking-com/3.3/orders/cancel\n  method: post\n  operationId: booking_com_post_3_3_orders_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking-com/3.1/accommodations/search\n  method: post\n  operationId: booking_com_post_3_1_accommodations_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking-com/3.1/accommodations/availability\n  method: post\n  operationId: booking_com_post_3_1_accommodations_availability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking-com/3.1/orders/preview\n  method: post\n  operationId: booking_com_post_3_1_orders_preview\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking-com/3.1/orders/create\n  method: post\n  operationId: booking_com_post_3_1_orders_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking-com/3.1/orders/details\n  method: post\n  operationId: booking_com_post_3_1_orders_details\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking-com/3.1/orders/cancel\n  method: post\n  operationId: booking_com_post_3_1_orders_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /getyourguide/_endpoints\n  method:\
  \ get\n  operationId: getEndpoints_getyourguide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getyourguide/1/tours\n  method: get\n  operationId: getyourguide_get_1_tours\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getyourguide/1/tours/{tour_id}/availability\n  method: get\n  operationId: getyourguide_get_1_tours_tour_id_availability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getyourguide/1/carts\n  method: post\n  operationId: getyourguide_post_1_carts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /getyourguide/1/bookings\n  method: post\n  operationId: getyourguide_post_1_bookings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /getyourguide/1/bookings/{booking_id}\n  method: get\n  operationId: getyourguide_get_1_bookings_booking_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getyourguide/1/bookings/{booking_id}\n  method: delete\n  operationId: getyourguide_delete_1_bookings_booking_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apaleo/_endpoints\n  method: get\n  operationId: getEndpoints_apaleo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apaleo/connect/token\n  method: post\n  operationId: apaleo_post_connect_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apaleo/booking/v1/offers\n  method: get\n  operationId: apaleo_get_booking_v1_offers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apaleo/booking/v1/bookings\n  method: post\n  operationId:\
  \ apaleo_post_booking_v1_bookings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apaleo/booking/v1/reservations/{id}\n  method: get\n  operationId: apaleo_get_booking_v1_reservations_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apaleo/finance/v1/folios/{id}\n  method: get\n  operationId: apaleo_get_finance_v1_folios_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apaleo/booking/v1/reservation-actions/{id}/cancel\n  method: put\n  operationId: apaleo_put_booking_v1_reservation_actions_id_cancel\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /airwallex/_endpoints\n  method: get\n  operationId: getEndpoints_airwallex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /airwallex/api/v1/authentication/login\n  method: post\n  operationId: airwallex_post_api_v1_authentication_login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /airwallex/api/v1/issuing/cards/create\n  method: post\n  operationId: airwallex_post_api_v1_issuing_cards_create\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /airwallex/api/v1/simulation/issuing/create\n  method: post\n  operationId: airwallex_post_api_v1_simulation_issuing_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /airwallex/api/v1/issuing/cards/{card_id}\n  method: get\n  operationId: airwallex_get_api_v1_issuing_cards_card_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /airwallex/api/v1/issuing/cards/{card_id}/update\n  method:\
  \ post\n  operationId: airwallex_post_api_v1_issuing_cards_card_id_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rail-europe/_endpoints\n  method: get\n  operationId: getEndpoints_rail_europe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rail-europe/oauth20/token\n  method: post\n  operationId: rail_europe_post_oauth20_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rail-europe/offers/point-to-point/searches\n\
  \  method: post\n  operationId: rail_europe_post_offers_point_to_point_searches\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rail-europe/bookings\n  method: post\n  operationId: rail_europe_post_bookings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rail-europe/bookings/{id}\n  method: get\n  operationId: rail_europe_get_bookings_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rail-europe/bookings/{id}/checkout/confirm\n\
  \  method: post\n  operationId: rail_europe_post_bookings_id_checkout_confirm\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rail-europe/bookings/{id}/refunds\n  method: post\n  operationId: rail_europe_post_bookings_id_refunds\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /avis-budget/_endpoints\n  method: get\n  operationId: getEndpoints_avis_budget\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /avis-budget/oauth/token/v2\n  method: post\n  operationId: avis_budget_post_oauth_token_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /avis-budget/cars/locations/v2/keyword\n  method: get\n  operationId: avis_budget_get_cars_locations_v2_keyword\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /avis-budget/cars/catalog/v2/vehicles\n  method: get\n  operationId: avis_budget_get_cars_catalog_v2_vehicles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /avis-budget/cars/reservation/v2\n\
  \  method: post\n  operationId: avis_budget_post_cars_reservation_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /avis-budget/cars/reservation/v2/{confirmation_number}\n  method: get\n  operationId: avis_budget_get_cars_reservation_v2_confirmation_number\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /avis-budget/cars/reservation/v2/{confirmation_number}\n  method: delete\n  operationId: avis_budget_delete_cars_reservation_v2_confirmation_number\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/travelkit-dev/agentic-access/travelkit-dev-agentic-access.yml
summary_line: 86 operations · 40 acting
tags:
- Company
- Travel
- MCP
- AI Agents
- Agent Skills
- API Catalog
- Sandbox
- Airports
- Open Source
---
