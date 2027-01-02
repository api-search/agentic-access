---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 36
api_specs:
- filename: theothers-shop-agent-api-openapi.yml
  format: yaml
  label: The Others Agent API
  slug: theothers-shop-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theothers-shop/openapi/theothers-shop-agent-api-openapi.yml
- filename: theothers-shop-analytics-api-openapi.yml
  format: yaml
  label: The Others Analytics API
  slug: theothers-shop-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theothers-shop/openapi/theothers-shop-analytics-api-openapi.yml
- filename: theothers-shop-checkout-api-openapi.yml
  format: yaml
  label: The Others Checkout API
  slug: theothers-shop-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theothers-shop/openapi/theothers-shop-checkout-api-openapi.yml
- filename: theothers-shop-health-api-openapi.yml
  format: yaml
  label: The Others Health API
  slug: theothers-shop-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theothers-shop/openapi/theothers-shop-health-api-openapi.yml
- filename: theothers-shop-images-api-openapi.yml
  format: yaml
  label: The Others Images API
  slug: theothers-shop-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theothers-shop/openapi/theothers-shop-images-api-openapi.yml
- filename: theothers-shop-mcp-api-openapi.yml
  format: yaml
  label: The Others MCP API
  slug: theothers-shop-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theothers-shop/openapi/theothers-shop-mcp-api-openapi.yml
- filename: theothers-shop-order-success-api-openapi.yml
  format: yaml
  label: The Others Order Success API
  slug: theothers-shop-order-success-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theothers-shop/openapi/theothers-shop-order-success-api-openapi.yml
- filename: theothers-shop-orders-api-openapi.yml
  format: yaml
  label: The Others Orders API
  slug: theothers-shop-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theothers-shop/openapi/theothers-shop-orders-api-openapi.yml
- filename: theothers-shop-products-api-openapi.yml
  format: yaml
  label: The Others Products API
  slug: theothers-shop-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theothers-shop/openapi/theothers-shop-products-api-openapi.yml
- filename: theothers-shop-robots-txt-api-openapi.yml
  format: yaml
  label: The Others Robots.txt API
  slug: theothers-shop-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theothers-shop/openapi/theothers-shop-robots-txt-api-openapi.yml
- filename: theothers-shop-sitemap-xml-api-openapi.yml
  format: yaml
  label: The Others Sitemap.xml API
  slug: theothers-shop-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theothers-shop/openapi/theothers-shop-sitemap-xml-api-openapi.yml
- filename: theothers-shop-stripe-api-openapi.yml
  format: yaml
  label: The Others Stripe API
  slug: theothers-shop-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theothers-shop/openapi/theothers-shop-stripe-api-openapi.yml
- filename: theothers-shop-the-others-seller-agent-api-openapi.yml
  format: yaml
  label: The Others The Others Seller Agent API
  slug: theothers-shop-the-others-seller-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theothers-shop/openapi/theothers-shop-the-others-seller-agent-api-openapi.yml
- filename: theothers-shop-well-known-api-openapi.yml
  format: yaml
  label: The Others .well Known API
  slug: theothers-shop-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theothers-shop/openapi/theothers-shop-well-known-api-openapi.yml
consequence_counts:
  physical: 6
  read: 36
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: The Others Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout/session
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout/session
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /stripe/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /stripe/checkout
operation_count: 48
overview: 'The Others exposes 48 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 36 read, 6 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Others
provider_slug: theothers-shop
slug: theothers-shop-agentic-access
source_filename: theothers-shop-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/openapi.json, openapi/theothers-shop-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 48\n  by_action_class:\n    connected: 36\n    acting: 12\n  by_consequence:\n    read: 36\n    physical: 6\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /.well-known/agent-commerce-profile\n  method: get\n  operationId: capability_profile__well_known_agent_commerce_profile_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ucp-profile\n  method: get\n  operationId: ucp_profile__well_known_ucp_profile_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/server.json\n  method: get\n  operationId: mcp_server_discovery__well_known_mcp_server_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp-tools\n  method: get\n  operationId: mcp_tools__well_known_mcp_tools_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: get\n  operationId: list_products_products_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{product_id}\n  method: get\n  operationId: get_product_products__product_id__get\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{product_id}/inventory\n  method: get\n  operationId: product_inventory_products__product_id__inventory_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkout/session\n  method: post\n  operationId: create_checkout_session_checkout_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: post\n  operationId: place_order_orders_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{order_id}\n  method: get\n  operationId: track_order_orders__order_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/chat\n  method: post\n  operationId: agent_chat_agent_chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analytics\n  method: get\n  operationId: analytics_dashboard_analytics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /\n  method: get\n  operationId: homepage__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId: sitemap_sitemap_xml_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /robots.txt\n  method: get\n  operationId: robots_robots_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images/{filename}\n  method: get\n  operationId: proxy_image_images__filename__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent.json\n  method: get\n  operationId: a2a_manifest__well_known_agent_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stripe/checkout\n  method: post\n  operationId: stripe_checkout_stripe_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stripe/webhook\n  method: post\n  operationId: stripe_webhook_stripe_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /order-success\n  method: get\n  operationId: order_success_order_success_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stripe/publishable-key\n  method: get\n  operationId: stripe_publishable_key_stripe_publishable_key_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: get\n  operationId: mcp_sse_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp_post_mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/agent-commerce-profile\n  method: get\n  operationId: capability_profile__well_known_agent_commerce_profile_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ucp-profile\n  method: get\n  operationId: ucp_profile__well_known_ucp_profile_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/server.json\n  method: get\n  operationId: mcp_server_discovery__well_known_mcp_server_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /.well-known/mcp-tools\n  method: get\n  operationId: mcp_tools__well_known_mcp_tools_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: get\n  operationId: list_products_products_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{product_id}\n  method: get\n  operationId: get_product_products__product_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{product_id}/inventory\n  method: get\n  operationId: product_inventory_products__product_id__inventory_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /checkout/session\n  method: post\n  operationId: create_checkout_session_checkout_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: post\n  operationId: place_order_orders_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{order_id}\n  method: get\n  operationId: track_order_orders__order_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/chat\n  method: post\n  operationId: agent_chat_agent_chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analytics\n  method: get\n  operationId: analytics_dashboard_analytics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: homepage__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId: sitemap_sitemap_xml_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /robots.txt\n  method: get\n  operationId: robots_robots_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images/{filename}\n  method: get\n  operationId: proxy_image_images__filename__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent.json\n  method: get\n  operationId: a2a_manifest__well_known_agent_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /stripe/checkout\n  method: post\n  operationId: stripe_checkout_stripe_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stripe/webhook\n  method: post\n  operationId: stripe_webhook_stripe_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /order-success\n  method: get\n  operationId: order_success_order_success_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /stripe/publishable-key\n  method: get\n  operationId: stripe_publishable_key_stripe_publishable_key_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: get\n  operationId: mcp_sse_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp_post_mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/theothers-shop/agentic-access/theothers-shop-agentic-access.yml
summary_line: 48 operations · 12 acting
tags:
- Shirts
- AI Commerce
- Agentic Shopping
- E-Commerce
---
