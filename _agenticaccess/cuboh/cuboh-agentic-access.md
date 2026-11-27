---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 8
api_specs:
- filename: cuboh-locations-api-openapi.yml
  format: yaml
  label: Cuboh Locations API
  slug: cuboh-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuboh/openapi/cuboh-locations-api-openapi.yml
- filename: cuboh-menu-api-openapi.yml
  format: yaml
  label: Cuboh Menu API
  slug: cuboh-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuboh/openapi/cuboh-menu-api-openapi.yml
- filename: cuboh-orders-api-openapi.yml
  format: yaml
  label: Cuboh Orders API
  slug: cuboh-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuboh/openapi/cuboh-orders-api-openapi.yml
- filename: cuboh-webhooks-api-openapi.yml
  format: yaml
  label: Cuboh Webhooks API
  slug: cuboh-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuboh/openapi/cuboh-webhooks-api-openapi.yml
consequence_counts:
  physical: 8
  read: 8
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Cuboh Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v2/external-integration/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v2/external-integration/order-group/{order_group_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v2/external-integration/order/{order_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cuboh-connect-order/{order_id}/accept/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cuboh-connect-order/{order_id}/cancel/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cuboh-connect-order/{order_id}/complete/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cuboh-connect-order/{order_id}/refund/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cuboh-connect-order/{order_id}/upcharge/
operation_count: 20
overview: 'Cuboh exposes 20 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 4 write, and 8 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cuboh
provider_slug: cuboh
slug: cuboh-agentic-access
source_filename: cuboh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/cuboh-locations-api-openapi.yml, openapi/cuboh-menu-api-openapi.yml, openapi/cuboh-orders-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    acting: 12\n    connected: 8\n  by_consequence:\n    write: 4\n    read: 8\n    physical: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v2/external-integration/merchant/{external_integration_merchant_uuid}/status\n  method: post\n  operationId: postApiV2ExternalIntegrationMerchantByExternalIntegrationMerchantUuidStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/external-integration/merchant/{external_integration_merchant_uuid}/orders\n  method: get\n  operationId: getApiV2ExternalIntegrationMerchantByExternalIntegrationMerchantUuidOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/external-integration/merchant/{external_integration_merchant_uuid}/menus\n  method: post\n  operationId: postApiV2ExternalIntegrationMerchantByExternalIntegrationMerchantUuidMenus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/external-integration/merchant/{external_integration_merchant_uuid}/menus\n \
  \ method: get\n  operationId: getApiV2ExternalIntegrationMerchantByExternalIntegrationMerchantUuidMenus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/external-integration/merchant/{external_integration_merchant_uuid}/menus\n  method: patch\n  operationId: patchApiV2ExternalIntegrationMerchantByExternalIntegrationMerchantUuidMenus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/external-integration/merchant/{external_integration_merchant_uuid}/menus/{external_menu_id}\n  method: get\n  operationId: getApiV2ExternalIntegrationMerchantByExternalIntegrationMerchantUuidMenusByExternalMenuId\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/external-integration/merchant/{external_integration_merchant_uuid}/validate/{external_menu_id}\n  method: post\n  operationId: postApiV2ExternalIntegrationMerchantByExternalIntegrationMerchantUuidValidateByExternalMenuId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/external-integration/merchant/{external_integration_merchant_uuid}/validate/{external_menu_id}\n  method: get\n  operationId: getApiV2ExternalIntegrationMerchantByExternalIntegrationMerchantUuidValidateByExternalMenuId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/external-integration/merchant/{external_integration_merchant_uuid}/item/status-update\n  method: post\n  operationId: postApiV2ExternalIntegrationMerchantByExternalIntegrationMerchantUuidItemStatusUpdate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/external-integration/order\n  method: post\n  operationId: postApiV2ExternalIntegrationOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/external-integration/order\n  method: get\n  operationId: getApiV2ExternalIntegrationOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/external-integration/order/{order_id}\n\
  \  method: get\n  operationId: getApiV2ExternalIntegrationOrderByOrderId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/external-integration/order/{order_id}/cancel\n  method: post\n  operationId: postApiV2ExternalIntegrationOrderByOrderIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/external-integration/order-group/{order_group_id}/cancel\n  method: post\n  operationId: postApiV2ExternalIntegrationOrderGroupByOrderGroupIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cuboh-connect-order/{order_id}/accept/\n  method: post\n  operationId: postCubohConnectOrderByOrderIdAccept\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cuboh-connect-order/{order_id}/complete/\n  method: post\n  operationId: postCubohConnectOrderByOrderIdComplete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cuboh-connect-order/{order_id}/cancel/\n  method: post\n  operationId: postCubohConnectOrderByOrderIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cuboh-connect-order/{order_id}/refund/\n  method: post\n  operationId: postCubohConnectOrderByOrderIdRefund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cuboh-connect-order/{order_id}/upcharge/\n\
  \  method: post\n  operationId: postCubohConnectOrderByOrderIdUpcharge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cuboh-connect-order/{order_id}/details/\n  method: get\n  operationId: getCubohConnectOrderByOrderIdDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/cuboh/agentic-access/cuboh-agentic-access.yml
summary_line: 20 operations · 12 acting
tags:
- Restaurant
- Online Ordering
- Delivery
- Point-of-Sale
- Order Aggregation
---
