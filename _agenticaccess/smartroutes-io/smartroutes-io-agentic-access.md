---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 23
api_specs:
- filename: smartroutes-io-booking-api-openapi.yml
  format: yaml
  label: SmartRoutes Booking API
  slug: smartroutes-io-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-booking-api-openapi.yml
- filename: smartroutes-io-capacities-api-openapi.yml
  format: yaml
  label: SmartRoutes Capacities API
  slug: smartroutes-io-capacities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-capacities-api-openapi.yml
- filename: smartroutes-io-custom-fields-api-openapi.yml
  format: yaml
  label: SmartRoutes Custom Fields API
  slug: smartroutes-io-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-custom-fields-api-openapi.yml
- filename: smartroutes-io-customers-api-openapi.yml
  format: yaml
  label: SmartRoutes Customers API
  slug: smartroutes-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-customers-api-openapi.yml
- filename: smartroutes-io-driver-questionnaires-api-openapi.yml
  format: yaml
  label: SmartRoutes Driver Questionnaires API
  slug: smartroutes-io-driver-questionnaires-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-driver-questionnaires-api-openapi.yml
- filename: smartroutes-io-notification-tasks-api-openapi.yml
  format: yaml
  label: SmartRoutes Notification Tasks API
  slug: smartroutes-io-notification-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-notification-tasks-api-openapi.yml
- filename: smartroutes-io-notifications-api-openapi.yml
  format: yaml
  label: SmartRoutes Notifications API
  slug: smartroutes-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-notifications-api-openapi.yml
- filename: smartroutes-io-order-statuses-api-openapi.yml
  format: yaml
  label: SmartRoutes Order Statuses API
  slug: smartroutes-io-order-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-order-statuses-api-openapi.yml
- filename: smartroutes-io-orders-api-openapi.yml
  format: yaml
  label: SmartRoutes Orders API
  slug: smartroutes-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-orders-api-openapi.yml
- filename: smartroutes-io-plans-api-openapi.yml
  format: yaml
  label: SmartRoutes Plans API
  slug: smartroutes-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-plans-api-openapi.yml
- filename: smartroutes-io-proof-of-delivery-api-openapi.yml
  format: yaml
  label: SmartRoutes Proof of Delivery API
  slug: smartroutes-io-proof-of-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-proof-of-delivery-api-openapi.yml
- filename: smartroutes-io-routes-api-openapi.yml
  format: yaml
  label: SmartRoutes Routes API
  slug: smartroutes-io-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-routes-api-openapi.yml
- filename: smartroutes-io-third-parties-api-openapi.yml
  format: yaml
  label: SmartRoutes Third Parties API
  slug: smartroutes-io-third-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-third-parties-api-openapi.yml
- filename: smartroutes-io-vehicles-api-openapi.yml
  format: yaml
  label: SmartRoutes Vehicles API
  slug: smartroutes-io-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-vehicles-api-openapi.yml
- filename: smartroutes-io-webhooks-api-openapi.yml
  format: yaml
  label: SmartRoutes Webhooks API
  slug: smartroutes-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-webhooks-api-openapi.yml
- filename: smartroutes-io-zone-groups-api-openapi.yml
  format: yaml
  label: SmartRoutes Zone Groups API
  slug: smartroutes-io-zone-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-zone-groups-api-openapi.yml
consequence_counts:
  physical: 12
  read: 23
  safety-critical: 2
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: SmartRoutes Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /plans/{id}/dispatch
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /routes/{id}/dispatch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /booking/availability
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /notifications/schedule/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /order-statuses
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /order-statuses/{status}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /orders/order-number/{order_number}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /orders/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{id}/attachments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /plans/optimise/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /plans/optimise/orders-for-ids
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /routes/{id}/add-orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /routes/{id}/remove-orders
operation_count: 45
overview: 'SmartRoutes exposes 45 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 8 write, 12 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SmartRoutes
provider_slug: smartroutes-io
slug: smartroutes-io-agentic-access
source_filename: smartroutes-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/smartroutes-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 23\n    acting: 22\n  by_consequence:\n    read: 23\n    physical: 12\n    safety-critical: 2\n    write: 8\n  human_in_the_loop_required: 2\noperations:\n- path: /order-statuses\n  method: get\n  operationId: listOrderStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /order-statuses\n  method: post\n  operationId: addOrderStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /order-statuses/{status}\n  method: delete\n  operationId: deleteOrderStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routes/{id}/dispatch\n  method: post\n  operationId: dispatchRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit:\
  \ required\n- path: /plans/{id}/dispatch\n  method: post\n  operationId: dispatchPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /booking/availability\n  method: post\n  operationId: checkBookingAvailabilityForOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /custom-fields\n  method: get\n  operationId: listCustomFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /capacities\n  method: get\n  operationId: listCapacities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers\n  method: get\n  operationId: listCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers\n  method: post\n  operationId: createCustomers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{id}\n  method: get\n  operationId: getCustomerById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /customers/{id}\n  method: put\n  operationId: updateCustomerById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notification-tasks\n  method: get\n  operationId: listNotificationTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notifications/templates\n  method: get\n  operationId: listNotificationTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notifications/schedule/orders\n  method: post\n  operationId: scheduleOrderNotifications\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: post\n  operationId: createOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{id}\n  method: get\n  operationId: getOrderById\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{id}\n  method: put\n  operationId: updateOrderById\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{id}/attachments\n  method: post\n  operationId: addOrderAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routes/{id}/remove-orders\n  method: post\n  operationId: removeOrdersFromRoute\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routes/{id}/add-orders\n  method: post\n  operationId: addOrdersToRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/order-number/{order_number}\n  method: delete\n  operationId: deleteOrdersByOrderNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /plans/optimise/orders\n  method: post\n  operationId: optimisePlanForDate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /plans/optimise/orders-for-ids\n  method: post\n  operationId: optimisePlanForOrderIds\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /plans/optimise/{id}\n  method: get\n  operationId: getOptimisationJobById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plans/{id}\n  method: get\n  operationId: getPlanById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plans/{id}\n  method: delete\n  operationId: deletePlanById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /plans\n  method: get\n  operationId: listPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /routes/{id}\n  method: get\n  operationId: getRouteById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routes/{id}\n  method: put\n  operationId: updateRouteById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routes/{id}/reverse\n  method: post\n  operationId: reverseRouteById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routes\n  method: get\n  operationId: listRoutes\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /third-parties\n  method: get\n  operationId: listThirdParties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles\n  method: post\n  operationId: createVehicle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vehicles\n  method: get\n  operationId: listVehicles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles/{id}\n  method: put\n  operationId: updateVehicleById\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vehicles/{id}\n  method: get\n  operationId: getVehicleById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles/{id}\n  method: delete\n  operationId: deleteVehicleById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /zone-groups\n  method: get\n  operationId: listZoneGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /zone-groups/{id}/bounds/contains\n  method: post\n  operationId: getZoneGroupForLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /driver-questionnaire-submission/{id}\n  method: get\n  operationId: getDriverQuestionnaireSubmissionById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /driver-questionnaire-images/{id}\n  method: get\n  operationId: getDriverQuestionnaireImageById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proof-of-delivery/photos/{id}\n  method: get\n  operationId: getProofOfDeliveryPhotoById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /proof-of-delivery/signatures/{id}\n  method: get\n  operationId: getProofOfDeliverySignatureById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/smartroutes-io/agentic-access/smartroutes-io-agentic-access.yml
summary_line: 45 operations · 22 acting · 2 human-in-the-loop
tags:
- Logistics
- Delivery
- Route Planning
- Software-as-a-Service
- Smart Routes
---
