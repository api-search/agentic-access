---
acting_count: 38
action_class_counts:
  acting: 38
  connected: 40
api_specs:
- filename: parcellab-events-api-openapi.yml
  format: yaml
  label: parcelLab Events API
  slug: parcellab-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-events-api-openapi.yml
- filename: parcellab-place-info-api-openapi.yml
  format: yaml
  label: parcelLab Place Info API
  slug: parcellab-place-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-place-info-api-openapi.yml
- filename: parcellab-promise-api-openapi.yml
  format: yaml
  label: parcelLab Promise API
  slug: parcellab-promise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-promise-api-openapi.yml
- filename: parcellab-agents-api-openapi.yml
  format: yaml
  label: parcelLab Agents API
  slug: parcellab-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-agents-api-openapi.yml
- filename: parcellab-apps-api-openapi.yml
  format: yaml
  label: parcelLab Apps API
  slug: parcellab-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-apps-api-openapi.yml
- filename: parcellab-campaign-api-openapi.yml
  format: yaml
  label: parcelLab Campaign API
  slug: parcellab-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-campaign-api-openapi.yml
- filename: parcellab-customer-portals-api-openapi.yml
  format: yaml
  label: parcelLab Customer Portals API
  slug: parcellab-customer-portals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-customer-portals-api-openapi.yml
- filename: parcellab-order-api-openapi.yml
  format: yaml
  label: parcelLab Order API
  slug: parcellab-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-order-api-openapi.yml
- filename: parcellab-order-status-page-theme-api-openapi.yml
  format: yaml
  label: parcelLab Order Status Page Theme API
  slug: parcellab-order-status-page-theme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-order-status-page-theme-api-openapi.yml
- filename: parcellab-return-configuration-set-api-openapi.yml
  format: yaml
  label: parcelLab Return Configuration Set API
  slug: parcellab-return-configuration-set-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-return-configuration-set-api-openapi.yml
- filename: parcellab-return-registration-api-openapi.yml
  format: yaml
  label: parcelLab Return Registration API
  slug: parcellab-return-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-return-registration-api-openapi.yml
- filename: parcellab-size-recommender-api-openapi.yml
  format: yaml
  label: parcelLab Size Recommender API
  slug: parcellab-size-recommender-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-size-recommender-api-openapi.yml
- filename: parcellab-survey-api-openapi.yml
  format: yaml
  label: parcelLab Survey API
  slug: parcellab-survey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-survey-api-openapi.yml
- filename: parcellab-theme-api-openapi.yml
  format: yaml
  label: parcelLab Theme API
  slug: parcellab-theme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-theme-api-openapi.yml
- filename: parcellab-translation-api-openapi.yml
  format: yaml
  label: parcelLab Translation API
  slug: parcellab-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-translation-api-openapi.yml
- filename: parcellab-voucher-api-openapi.yml
  format: yaml
  label: parcelLab Voucher API
  slug: parcellab-voucher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-voucher-api-openapi.yml
consequence_counts:
  physical: 12
  read: 40
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: parcelLab Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/apps/deployments/{uuid}/render/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/apps/deployments/{uuid}/webhook/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/returns/return-registrations/lookup-order/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/track/order-status-page-themes/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v4/track/order-status-page-themes/{external_id}/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v4/track/order-status-page-themes/{external_id}/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v4/track/order-status-page-themes/{external_id}/assets/{path}/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v4/track/order-status-page-themes/{external_id}/assets/{path}/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/track/order-status-page-themes/{external_id}/publish/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v4/track/orders/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/track/orders/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/track/orders/tracking-updates/
operation_count: 78
overview: 'parcelLab exposes 78 API operations that an AI agent could call, of which 38 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 40 read, 26 write, and 12 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: parcelLab
provider_slug: parcellab
slug: parcellab-agentic-access
source_filename: parcellab-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/parcellab-agents-api-openapi.yml, openapi/parcellab-apps-api-openapi.yml, openapi/parcellab-campaign-api-openapi.yml,\n  openapi/parcellab-customer-portals-api-openapi.yml, openapi/parcellab-events-api-openapi.yml,\n  openapi/parcellab-order-api-openapi.yml, openapi/parcellab-order-status-page-theme-api-openapi.yml,\n  openapi/parcellab-place-info-api-openapi.yml, openapi/parcellab-promise-api-openapi.yml, openapi/parcellab-return-configuration-set-api-openapi.yml,\n  openapi/parcellab-return-registration-api-openapi.yml, openapi/parcellab-size-recommender-api-openapi.yml,\n  openapi/parcellab-survey-api-openapi.yml, openapi/parcellab-theme-api-openapi.yml, openapi/parcellab-translation-api-openapi.yml,\n  openapi/parcellab-voucher-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents\
  \ — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 78\n  by_action_class:\n    acting: 38\n    connected: 40\n  by_consequence:\n    write: 26\n    read: 40\n    physical: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /v4/agents/{agent_id}/execute/\n  method: post\n  operationId: agents_execute_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/agents/{agent_id}/threads/{thread_ref}/\n  method: get\n  operationId: agents_threads_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/agents/{agent_id}/threads/{thread_ref}/messages/\n  method: post\n  operationId:\
  \ agents_threads_messages_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/apps/deployments/{uuid}/render/\n  method: post\n  operationId: apps_deployments_render_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/apps/deployments/{uuid}/webhook/\n  method: post\n  operationId: apps_deployments_webhook_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/campaign/evaluate/\n  method: get\n  operationId: campaign_evaluate_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/campaign/redirect/\n  method: get\n  operationId: campaign_redirect_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/customer-portals/{account}/\n  method: get\n  operationId: customer_portals_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/track/events/\n  method: post\n  operationId: track_events_create\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/track/orders/\n  method: get\n  operationId: track_orders_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/track/orders/\n  method: put\n  operationId: track_orders_update\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/track/orders/\n  method: post\n  operationId: track_orders_create\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/track/orders/{unique_id}/\n  method: get\n  operationId: track_orders_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/track/orders/info/\n  method: get\n  operationId: track_orders_info_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/track/orders/info-widget/\n  method: get\n  operationId: track_orders_info_widget_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v4/track/orders/tracking-updates/\n  method: post\n  operationId: track_orders_tracking_updates_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/track/order-status-page-themes/\n  method: get\n  operationId: track_order_status_page_themes_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/track/order-status-page-themes/\n  method: post\n  operationId: track_order_status_page_themes_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/track/order-status-page-themes/{external_id}/\n  method: get\n  operationId: track_order_status_page_themes_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/track/order-status-page-themes/{external_id}/\n  method: put\n  operationId: track_order_status_page_themes_update\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/track/order-status-page-themes/{external_id}/\n  method: patch\n  operationId: track_order_status_page_themes_partial_update\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/track/order-status-page-themes/{external_id}/assets/\n  method: get\n  operationId: track_order_status_page_themes_assets_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/track/order-status-page-themes/{external_id}/assets/{path}/\n  method: get\n  operationId: track_order_status_page_themes_assets_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/track/order-status-page-themes/{external_id}/assets/{path}/\n  method: put\n\
  \  operationId: track_order_status_page_themes_assets_update\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/track/order-status-page-themes/{external_id}/assets/{path}/\n  method: delete\n  operationId: track_order_status_page_themes_assets_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/track/order-status-page-themes/{external_id}/custom-assets/\n  method: get\n  operationId: track_order_status_page_themes_custom_assets_list\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/track/order-status-page-themes/{external_id}/publish/\n  method: post\n  operationId: track_order_status_page_themes_publish_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/track/place-info/\n  method: get\n  operationId: track_place_info_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/track/place-info/{external_id}/\n  method: get\n  operationId: track_place_info_retrieve\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/track/place-info/{external_id}/\n  method: delete\n  operationId: track_place_info_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/track/place-info/insert/\n  method: post\n  operationId: track_place_info_insert_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/track/place-info/lookup/\n  method: post\n  operationId: track_place_info_lookup_create\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/promise/prediction/predict/\n  method: get\n  operationId: promise_prediction_predict_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/returns/document-templates/\n  method: get\n  operationId: returns_document_templates_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/returns/returns-configurations/\n  method: get\n  operationId: returns_returns_configurations_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/returns/returns-configurations/{id}/\n  method: get\n  operationId: returns_returns_configurations_retrieve\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/returns/translations/{id}/\n  method: get\n  operationId: returns_translations_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/returns/translations/{id}/strings/\n  method: patch\n  operationId: returns_translations_strings_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/return-registrations/\n  method: get\n  operationId: returns_return_registrations_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v4/returns/return-registrations/\n  method: post\n  operationId: returns_return_registrations_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/return-registrations/{external_id}/\n  method: get\n  operationId: returns_return_registrations_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/returns/return-registrations/{external_id}/\n  method: put\n  operationId: returns_return_registrations_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/return-registrations/{external_id}/\n  method: patch\n  operationId: returns_return_registrations_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/return-registrations/{external_id}/add-label/\n  method: post\n  operationId: returns_return_registrations_add_label_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/return-registrations/{external_id}/article-info/\n  method: get\n  operationId:\
  \ returns_return_registrations_article_info_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/returns/return-registrations/{external_id}/article-info/\n  method: patch\n  operationId: returns_return_registrations_article_info_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/return-registrations/{external_id}/exchange-product-options/\n  method: post\n  operationId: returns_return_registrations_exchange_product_options_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/return-registrations/{external_id}/mutate/\n  method: post\n  operationId: returns_return_registrations_mutate_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/return-registrations/{external_id}/receive/\n  method: post\n  operationId: returns_return_registrations_receive_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/return-registrations/{external_id}/receive-label/\n  method:\
  \ post\n  operationId: returns_return_registrations_receive_label_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/return-registrations/{external_id}/return-options/\n  method: get\n  operationId: returns_return_registrations_return_options_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/returns/return-registrations/{external_id}/return-options/\n  method: post\n  operationId: returns_return_registrations_return_options_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/return-registrations/{external_id}/return-options/pickup-availability/\n  method: get\n  operationId: returns_return_registrations_return_options_pickup_availability_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/returns/return-registrations/{external_id}/status/\n  method: get\n  operationId: returns_return_registrations_status_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/returns/return-registrations/{external_id}/submit/\n  method: post\n  operationId: returns_return_registrations_submit_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/return-registrations/lookup-order/\n  method: post\n  operationId: returns_return_registrations_lookup_order_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/return-registrations/mutate/\n  method: post\n  operationId: mutate_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/size-recommender/articles/\n  method:\
  \ get\n  operationId: size_recommender_articles_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/size-recommender/recommendation/\n  method: get\n  operationId: size_recommender_recommendation_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/size-recommender/recommendation/{article_name}/\n  method: get\n  operationId: size_recommender_recommendation_by_article_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/survey/survey/{id}/\n  method: get\n  operationId: survey_survey_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/survey/survey/{id}/answer/\n\
  \  method: get\n  operationId: survey_survey_answer_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/survey/survey/{id}/answer/\n  method: post\n  operationId: survey_survey_answer_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/survey/survey/themes/\n  method: get\n  operationId: survey_survey_themes_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/returns/themes/\n  method: get\n  operationId: returns_themes_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/returns/themes/\n  method: post\n  operationId: returns_themes_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/themes/{external_id}/\n  method: get\n  operationId: returns_themes_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/returns/themes/{external_id}/\n  method: put\n  operationId: returns_themes_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v4/returns/themes/{external_id}/\n  method: patch\n  operationId: returns_themes_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/themes/{external_id}/assets/\n  method: get\n  operationId: returns_themes_assets_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/returns/themes/{external_id}/assets/{path}/\n  method: get\n  operationId: returns_themes_assets_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/returns/themes/{external_id}/assets/{path}/\n  method: put\n  operationId:\
  \ returns_themes_assets_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/themes/{external_id}/assets/{path}/\n  method: delete\n  operationId: returns_themes_assets_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/themes/{external_id}/custom-assets/\n  method: get\n  operationId: returns_themes_custom_assets_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/returns/themes/{external_id}/publish/\n\
  \  method: post\n  operationId: returns_themes_publish_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/returns/translations/{id}/\n  method: get\n  operationId: returns_translations_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/returns/translations/{id}/strings/\n  method: patch\n  operationId: returns_translations_strings_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/vouchers/availability/\n\
  \  method: get\n  operationId: vouchers_availability_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/parcellab/agentic-access/parcellab-agentic-access.yml
summary_line: 78 operations · 38 acting
tags:
- Post-Purchase
- E-Commerce
- Tracking
- Returns
- Shipping
- Delivery
- Customer Experience
- Logistics
- Communications
- Germany
---
