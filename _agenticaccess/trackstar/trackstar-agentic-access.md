---
acting_count: 70
action_class_counts:
  acting: 70
  connected: 70
api_specs:
- filename: trackstar-auth-api-openapi.yml
  format: yaml
  label: Trackstar Auth API
  slug: trackstar-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-auth-api-openapi.yml
- filename: trackstar-carrier-api-openapi.yml
  format: yaml
  label: Trackstar Carrier API
  slug: trackstar-carrier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-carrier-api-openapi.yml
- filename: trackstar-cart-api-openapi.yml
  format: yaml
  label: Trackstar Cart API
  slug: trackstar-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-cart-api-openapi.yml
- filename: trackstar-erp-api-openapi.yml
  format: yaml
  label: Trackstar ERP API
  slug: trackstar-erp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-erp-api-openapi.yml
- filename: trackstar-events-api-openapi.yml
  format: yaml
  label: Trackstar Events API
  slug: trackstar-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-events-api-openapi.yml
- filename: trackstar-freight-api-openapi.yml
  format: yaml
  label: Trackstar Freight API
  slug: trackstar-freight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-freight-api-openapi.yml
- filename: trackstar-integration-requests-api-openapi.yml
  format: yaml
  label: Trackstar Integration Requests API
  slug: trackstar-integration-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-integration-requests-api-openapi.yml
- filename: trackstar-integrations-api-openapi.yml
  format: yaml
  label: Trackstar Integrations API
  slug: trackstar-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-integrations-api-openapi.yml
- filename: trackstar-sandbox-api-openapi.yml
  format: yaml
  label: Trackstar Sandbox API
  slug: trackstar-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-sandbox-api-openapi.yml
- filename: trackstar-schedules-api-openapi.yml
  format: yaml
  label: Trackstar Schedules API
  slug: trackstar-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-schedules-api-openapi.yml
- filename: trackstar-webhooks-api-openapi.yml
  format: yaml
  label: Trackstar Webhooks API
  slug: trackstar-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-webhooks-api-openapi.yml
- filename: trackstar-wms-api-openapi.yml
  format: yaml
  label: Trackstar Wms API
  slug: trackstar-wms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-wms-api-openapi.yml
consequence_counts:
  physical: 26
  read: 70
  write: 44
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Trackstar Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /carrier/invoice-line-items/{invoice_line_item_id}/trackstar-tags
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cart/orders/{order_id}/refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cart/orders/{order_id}/shipments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /cart/orders/{order_id}/trackstar-tags
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /erp/purchase-order-receipts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /erp/purchase-orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /erp/purchase-orders/{purchase_order_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /erp/purchase-orders/{purchase_order_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /erp/purchase-orders/{purchase_order_id}/trackstar-tags
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /erp/sales-order-shipments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /erp/sales-orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /erp/sales-orders/{sales_order_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /erp/sales-orders/{sales_order_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /erp/sales-orders/{sales_order_id}/trackstar-tags
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sandbox/simulate/cart/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /sandbox/simulate/orders/{order_id}/fulfill
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /wms/inbound-shipments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /wms/inbound-shipments/{inbound_shipment_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /wms/inbound-shipments/{inbound_shipment_id}/receive
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /wms/inbound-shipments/{inbound_shipment_id}/trackstar-tags
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /wms/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /wms/orders/{order_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /wms/orders/{order_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /wms/orders/{order_id}/file
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /wms/orders/{order_id}/shipments
operation_count: 140
overview: 'Trackstar exposes 140 API operations that an AI agent could call, of which 70 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 70 read, 44 write, and 26 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Trackstar
provider_slug: trackstar
slug: trackstar-agentic-access
source_filename: trackstar-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/trackstar-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 140\n  by_action_class:\n    connected: 70\n    acting: 70\n  by_consequence:\n    read: 70\n    write: 44\n    physical: 26\n  human_in_the_loop_required: 0\noperations:\n- path: /events\n  method: get\n  operationId: get_GET__events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-logs\n  method: get\n  operationId: get_search_api_logs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/kits\n  method:\
  \ post\n  operationId: post_wms_create_kit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erp/items\n  method: get\n  operationId: get_erp_get_items\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /link/token\n  method: post\n  operationId: post_POST__link_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wms/orders\n  method: get\n  operationId: get_wms_get_orders\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/orders\n  method: post\n  operationId: post_wms_create_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /magic-links\n  method: get\n  operationId: get_get_magic_links_external\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /magic-links\n  method: post\n  operationId: post_create_magic_link_external\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections\n  method: get\n  operationId: get_GET__connections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections\n  method: patch\n  operationId: patch_update_connection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections\n  method: delete\n  operationId: delete_delete_connection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /wms/returns\n  method: get\n  operationId: get_wms_get_returns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/returns\n  method: post\n  operationId: post_wms_create_return\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wms/billing\n  method: get\n  operationId: get_wms_get_bills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cart/orders\n  method: get\n  operationId: get_cart_get_orders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /erp/vendors\n  method: get\n  operationId: get_erp_get_vendors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/products\n  method: get\n  operationId: get_wms_get_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/products\n  method: post\n  operationId: post_wms_create_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /link/exchange\n  method: post\n  operationId: post_POST__link_exchange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wms/inventory\n  method: get\n  operationId: get_wms_get_inventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/inventory\n  method: post\n  operationId: post_wms_create_inventory_item\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /carrier/files\n  method: get\n  operationId: get_carrier_get_files\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cart/products\n\
  \  method: get\n  operationId: get_cart_get_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erp/inventory\n  method: get\n  operationId: get_erp_get_inventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erp/locations\n  method: get\n  operationId: get_erp_get_locations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erp/customers\n  method: get\n  operationId: get_erp_get_customers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erp/employees\n  method: get\n  operationId: get_erp_get_employees\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/warehouses\n  method: get\n  operationId: get_wms_get_warehouses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/warehouses\n  method: post\n  operationId: post_wms_create_warehouse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-logs/facets\n  method: get\n  operationId: get_get_api_log_facets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/passthrough\n  method: post\n  operationId: post_wms_passthrough\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cart/warehouses\n  method: get\n  operationId: get_cart_get_warehouses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erp/passthrough\n  method: post\n  operationId: post_erp_passthrough\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/sync\n  method: post\n  operationId: post_sync_connection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cart/passthrough\n  method: post\n  operationId: post_cart_passthrough\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erp/sales-orders\n  method: get\n  operationId: get_erp_get_sales_orders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erp/sales-orders\n  method: post\n  operationId: post_erp_create_sales_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /freight/shipments\n  method: get\n  operationId: get_freight_get_shipments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/orders/channels\n  method: get\n  operationId: get_wms_get_order_channels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erp/purchase-orders\n  method: get\n  operationId: get_erp_get_purchase_orders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erp/purchase-orders\n  method: post\n  operationId: post_erp_create_purchase_order\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules/toggle-all\n  method: patch\n  operationId: patch_toggle_all_schedules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration-requests\n  method: post\n  operationId: post_POST__integration-requests\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /wms/inventory/ledger\n  method: get\n  operationId: get_wms_get_inventory_ledger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/shipping-methods\n  method: get\n  operationId: get_wms_get_shipping_methods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/inbound-shipments\n  method: get\n  operationId: get_wms_get_inbound_shipments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/inbound-shipments\n  method: post\n  operationId: post_wms_create_inbound_shipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wms/kits/{kit_id}\n  method: put\n  operationId: put_wms_update_kit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wms/warehouse-customers\n  method: get\n  operationId: get_wms_get_warehouse_customers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erp/items/{item_id}\n  method: get\n  operationId: get_erp_get_item\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /erp/sales-order-shipments\n  method: get\n  operationId: get_erp_get_sales_order_shipments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erp/sales-order-shipments\n  method: post\n  operationId: post_erp_create_sales_order_shipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration-requests/flows\n  method: get\n  operationId: get_GET__integration-requests_flows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/orders/{order_id}\n  method: get\n  operationId:\
  \ get_wms_get_order\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/orders/{order_id}\n  method: put\n  operationId: put_wms_update_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wms/billing/{bill_id}\n  method: get\n  operationId: get_wms_get_bill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /carrier/invoice-line-items\n  method: get\n  operationId: get_carrier_get_invoice_line_items\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /magic-links/{magic_link_id}\n  method: get\n  operationId: get_get_magic_link_external\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /magic-links/{magic_link_id}\n  method: delete\n  operationId: delete_delete_magic_link_external\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/on-demand-syncs\n  method: get\n  operationId: get_list_on_demand_syncs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/on-demand-syncs\n  method: post\n  operationId: post_create_on_demand_sync\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cart/orders/{order_id}\n  method: get\n  operationId: get_cart_get_order\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erp/purchase-order-receipts\n  method: get\n  operationId: get_erp_get_purchase_order_receipts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erp/purchase-order-receipts\n  method: post\n  operationId: post_erp_create_purchase_order_receipt\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/simulate/cart/orders\n  method: post\n  operationId: post_POST__sandbox_simulate_cart_orders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wms/returns/{return_id}\n  method: get\n  operationId: get_wms_get_return\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/returns/{return_id}\n  method: put\n  operationId: put_wms_update_return\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /carrier/files/{file_id}\n  method: get\n  operationId: get_carrier_get_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erp/vendors/{vendor_id}\n  method: get\n  operationId: get_erp_get_vendor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sandbox/simulate/cart/products\n  method: post\n  operationId: post_POST__sandbox_simulate_cart_products\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/payloads/{payload_id}\n  method: get\n  operationId: get_get_webhook_payload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/products/{product_id}\n  method: get\n  operationId: get_wms_get_product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/products/{product_id}\n  method: put\n  operationId: put_wms_update_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/{integration_type}\n  method: get\n  operationId:\
  \ get_get_integration_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/orders/{order_id}/file\n  method: post\n  operationId: post_wms_attach_order_file\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wms/inbound-shipments/suppliers\n  method: get\n  operationId: get_wms_get_inbound_shipment_suppliers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cart/products/{product_id}\n  method: get\n  operationId: get_cart_get_product\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/{connection_id}\n  method: get\n  operationId: get_GET__connections_path_connection_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedules/{function_name}/toggle\n  method: patch\n  operationId: patch_toggle_schedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wms/orders/{order_id}/packs\n  method: get\n  operationId: get_wms_get_order_packs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erp/locations/{location_id}\n\
  \  method: get\n  operationId: get_erp_get_location\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erp/customers/{customer_id}\n  method: get\n  operationId: get_erp_get_customer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erp/employees/{employee_id}\n  method: get\n  operationId: get_erp_get_employee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/inventory/{inventory_id}\n  method: get\n  operationId: get_wms_get_inventory_item\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/inventory/{inventory_id}\n  method: put\n  operationId: put_wms_update_inventory_item\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wms/orders/{order_id}/cancel\n  method: put\n  operationId: put_wms_cancel_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erp/inventory/{inventory_id}\n  method: get\n  operationId: get_erp_get_inventory_item\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/warehouses/{warehouse_id}\n  method: get\n\
  \  operationId: get_wms_get_warehouse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/warehouses/{warehouse_id}\n  method: put\n  operationId: put_wms_update_warehouse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cart/orders/{order_id}/refund\n  method: post\n  operationId: post_cart_refund_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wms/returns/{return_id}/cancel\n\
  \  method: put\n  operationId: put_wms_cancel_return\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cart/warehouses/{warehouse_id}\n  method: get\n  operationId: get_cart_get_warehouse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wms/orders/{order_id}/shipments\n  method: post\n  operationId: post_wms_create_order_shipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /freight/shipments/{shipment_id}\n  method: get\n  operationId: get_freight_get_shipment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cart/products/batch-adjust-inventory\n  method: put\n  operationId: put_cart_batch_adjust_inventory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/on-demand-syncs/{sync_id}\n  method: get\n  operationId: get_get_on_demand_sync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cart/orders/{order_id}/shipments\n  method: post\n  operationId: post_cart_create_order_shipment\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erp/sales-orders/{sales_order_id}\n  method: get\n  operationId: get_erp_get_sales_order\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erp/sales-orders/{sales_order_id}\n  method: put\n  operationId: put_erp_update_sales_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erp/items/{item_id}/trackstar-tags\n\
  \  method: put\n  operationId: put_erp_update_item_trackstar_tags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wms/inventory/{inventory_id}/adjust\n  method: put\n  operationId: put_wms_adjust_inventory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wms/orders/{order_id}/trackstar-tags\n  method: put\n  operationId: put_wms_update_order_trackstar_tags\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/simulate/orders/{order_id}/fulfill\n  method: put\n  operationId: put_PUT__sandbox_simulate_orders_order_id_fulfill\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cart/orders/{order_id}/trackstar-tags\n  method: put\n  operationId: put_cart_update_order_trackstar_tags\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/generate-sandbox/{integration_type}\n  method: post\n  operationId: post_POST__sandbox_generate-sandbox_integration_type\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wms/returns/{return_id}/trackstar-tags\n  method: put\n  operationId: put_wms_update_return_trackstar_tags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erp/vendors/{vendor_id}/trackstar-tags\n  method: put\n  operationId: put_erp_update_vendor_trackstar_tags\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/on-demand-syncs/{sync_id}/cancel\n  method: post\n  operationId: post_cancel_on_demand_sync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (42 KB total) ---\n# Full source: https://artifacts.apis.io/trackstar/agentic-access/trackstar-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/trackstar/agentic-access/trackstar-agentic-access.yml
summary_line: 140 operations · 70 acting
tags:
- Company
- Supply Chain
- Logistics
- Warehouse Management
- E-Commerce
- Shipping
- Unified API
- Integrations
---
