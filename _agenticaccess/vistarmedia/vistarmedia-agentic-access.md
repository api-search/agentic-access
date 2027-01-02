---
acting_count: 45
action_class_counts:
  acting: 45
  connected: 51
api_specs:
- filename: vistarmedia-bidders-api-openapi.yml
  format: yaml
  label: Vistar Media Bidders API
  slug: vistarmedia-bidders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-bidders-api-openapi.yml
- filename: vistarmedia-campaigns-api-openapi.yml
  format: yaml
  label: Vistar Media Campaigns API
  slug: vistarmedia-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-campaigns-api-openapi.yml
- filename: vistarmedia-creative-instances-api-openapi.yml
  format: yaml
  label: Vistar Media Creative Instances API
  slug: vistarmedia-creative-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-creative-instances-api-openapi.yml
- filename: vistarmedia-flex-creatives-api-openapi.yml
  format: yaml
  label: Vistar Media Flex Creatives API
  slug: vistarmedia-flex-creatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-flex-creatives-api-openapi.yml
- filename: vistarmedia-insertion-orders-api-openapi.yml
  format: yaml
  label: Vistar Media Insertion Orders API
  slug: vistarmedia-insertion-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-insertion-orders-api-openapi.yml
- filename: vistarmedia-line-items-api-openapi.yml
  format: yaml
  label: Vistar Media Line Items API
  slug: vistarmedia-line-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-line-items-api-openapi.yml
- filename: vistarmedia-orders-api-openapi.yml
  format: yaml
  label: Vistar Media Orders API
  slug: vistarmedia-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-orders-api-openapi.yml
- filename: vistarmedia-publishers-api-openapi.yml
  format: yaml
  label: Vistar Media Publishers API
  slug: vistarmedia-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-publishers-api-openapi.yml
- filename: vistarmedia-seats-api-openapi.yml
  format: yaml
  label: Vistar Media Seats API
  slug: vistarmedia-seats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-seats-api-openapi.yml
- filename: vistarmedia-targeting-api-openapi.yml
  format: yaml
  label: Vistar Media Targeting API
  slug: vistarmedia-targeting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-targeting-api-openapi.yml
- filename: vistarmedia-venues-api-openapi.yml
  format: yaml
  label: Vistar Media Venues API
  slug: vistarmedia-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-venues-api-openapi.yml
- filename: vistarmedia-advertisers-api-openapi.yml
  format: yaml
  label: Vistar Media Advertisers API
  slug: vistarmedia-advertisers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-advertisers-api-openapi.yml
- filename: vistarmedia-creatives-api-openapi.yml
  format: yaml
  label: Vistar Media Creatives API
  slug: vistarmedia-creatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-creatives-api-openapi.yml
- filename: vistarmedia-networks-api-openapi.yml
  format: yaml
  label: Vistar Media Networks API
  slug: vistarmedia-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-networks-api-openapi.yml
consequence_counts:
  physical: 31
  read: 51
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vistar Media Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /insertion_orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /insertion_orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /insertion_orders/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /networks/{network_id}/flex-orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /networks/{network_id}/flex-orders/{order_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /networks/{network_id}/flex-orders/{order_id}/line-items
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /networks/{network_id}/flex-orders/{order_id}/line-items/{line_item_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /networks/{network_id}/loop-orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /networks/{network_id}/loop-orders/{order_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /networks/{network_id}/loop-orders/{order_id}/line-items
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /networks/{network_id}/loop-orders/{order_id}/line-items/{line_item_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /networks/{network_id}/loop-orders/{order_id}/line-items/{line_item_id}/creative-order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /networks/{network_id}/loop-orders/{order_id}/line-items/{line_item_id}/creatives
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /networks/{network_id}/loop-orders/{order_id}/line-items/{line_item_id}/creatives
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /networks/{network_id}/loop-orders/{order_id}/line-items/{line_item_id}/creatives/bulk-delete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /networks/{network_id}/loop-orders/{order_id}/line-items/{line_item_id}/creatives/creative-rotation
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /networks/{network_id}/loop-orders/{order_id}/line-items/{line_item_id}/creatives/{creative_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /networks/{network_id}/takeover-orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /networks/{network_id}/takeover-orders/{order_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /networks/{network_id}/takeover-orders/{order_id}/line-items
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /networks/{network_id}/takeover-orders/{order_id}/line-items/{line_item_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /networks/{network_id}/takeover-orders/{order_id}/line-items/{line_item_id}/creative-order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /networks/{network_id}/takeover-orders/{order_id}/line-items/{line_item_id}/creatives
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /networks/{network_id}/takeover-orders/{order_id}/line-items/{line_item_id}/creatives
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /networks/{network_id}/takeover-orders/{order_id}/line-items/{line_item_id}/creatives/bulk-delete
operation_count: 96
overview: 'Vistar Media exposes 96 API operations that an AI agent could call, of which 45 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 51 read, 14 write, and 31 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vistar Media
provider_slug: vistarmedia
slug: vistarmedia-agentic-access
source_filename: vistarmedia-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/vistarmedia-dsp-openapi.yml, openapi/vistarmedia-media-owner-openapi.yml, openapi/vistarmedia-order-management-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 96\n  by_action_class:\n    connected: 51\n    acting: 45\n  by_consequence:\n    read: 51\n    write: 14\n    physical: 31\n  human_in_the_loop_required: 0\noperations:\n- path: /campaigns\n  method: get\n  operationId: DSP_ListCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns\n  method: patch\n  operationId: DSP_UpdateCampaigns\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns\n  method: post\n  operationId: DSP_CreateCampaigns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{id}\n  method: get\n  operationId: DSP_GetCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}\n  method: patch\n  operationId: DSP_UpdateCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /insertion_orders\n  method: get\n  operationId: DSP_ListInsertionOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insertion_orders\n  method: patch\n  operationId: DSP_UpdateInsertionOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /insertion_orders\n  method: post\n  operationId: DSP_CreateInsertionOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /insertion_orders/{id}\n  method: get\n  operationId: DSP_GetInsertionOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insertion_orders/{id}\n  method: patch\n  operationId: DSP_UpdateInsertionOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign_id}/targetings\n  method: put\n  operationId: DSP_SetCampaignTargetings\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign_id}/targetings\n  method: get\n  operationId: DSP_GetCampaignTargetings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /advertisers\n  method: get\n  operationId: DSP_ListAdvertisers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /advertisers\n  method: post\n  operationId: DSP_CreateAdvertiser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /advertisers/{id}\n  method: get\n  operationId: DSP_GetAdvertiser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creatives\n  method: get\n  operationId: DSP_ListCreatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creatives\n  method: patch\n  operationId: DSP_UpdateCreatives\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /creatives/{id}\n  method: get\n  operationId: DSP_GetCreative\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /creatives/{id}\n  method: patch\n  operationId: DSP_UpdateCreative\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /creative_categories\n  method: get\n  operationId: DSP_ListCreativeCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creative_categories/{id}\n  method: get\n  operationId: DSP_GetCreativeCategory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /publishers\n  method: get\n  operationId: DSP_ListPublishers\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /publishers/{id}\n  method: get\n  operationId: DSP_GetPublisher\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /venues\n  method: get\n  operationId: DSP_ListVenues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /venues/{id}\n  method: get\n  operationId: DSP_GetVenue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /venue_types\n  method: get\n  operationId: DSP_ListVenueTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /venue_types/{id}\n  method: get\n  operationId: DSP_GetVenueType\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /advertisers\n  method: get\n  operationId: SSP_ListAdvertisers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /advertisers/{id}\n  method: get\n  operationId: SSP_GetAdvertiser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bidders\n  method: get\n  operationId: SSP_ListBidders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bidders/{id}\n  method: get\n  operationId: SSP_GetBidder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /creative_categories\n  method: get\n  operationId: SSP_ListCreativeCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creative_categories/{id}\n  method: get\n  operationId: SSP_GetCreativeCategory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creatives\n  method: get\n  operationId: SSP_ListCreatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creatives\n  method: patch\n  operationId: SSP_UpdateCreativesPatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /creatives/{id}\n  method: get\n  operationId: SSP_GetCreative\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creatives/{id}\n  method: patch\n  operationId: SSP_UpdateCreativePatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /creatives/{id}/assets\n  method: get\n  operationId: SSP_ListCreativeAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creatives/{id}/campaigns\n  method: get\n  operationId: SSP_ListCreativeCampaigns\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks\n  method: get\n  operationId: SSP_ListNetworks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{id}\n  method: get\n  operationId: SSP_GetNetwork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seats\n  method: get\n  operationId: SSP_ListSeats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seats/{id}\n  method: get\n  operationId: SSP_GetSeat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags\n  method: get\n  operationId: SSP_ListTags\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags\n  method: post\n  operationId: SSP_CreateTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{id}\n  method: get\n  operationId: SSP_GetTag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creative-instances\n  method: get\n  operationId: Creatives_ListCreativeInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flex-creatives\n  method: get\n  operationId: Creatives_ListFlexCreatives\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /line-items/activate\n  method: put\n  operationId: LineItems_ActivateLineItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /line-items/deactivate\n  method: put\n  operationId: LineItems_DeactivateLineItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/flex-orders\n  method: get\n  operationId: OrderManagementApiV1_ListFlexOrders\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{network_id}/flex-orders\n  method: post\n  operationId: OrderManagementApiV1_CreateFlexOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/flex-orders/{order_id}\n  method: get\n  operationId: OrderManagementApiV1_GetFlexOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{network_id}/flex-orders/{order_id}\n  method: put\n  operationId: OrderManagementApiV1_UpdateFlexOrder\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/flex-orders/{order_id}/line-items\n  method: get\n  operationId: OrderManagementApiV1_ListFlexLineItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{network_id}/flex-orders/{order_id}/line-items\n  method: post\n  operationId: OrderManagementApiV1_CreateFlexLineItem\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /networks/{network_id}/flex-orders/{order_id}/line-items/{line_item_id}\n  method: get\n  operationId: OrderManagementApiV1_GetFlexLineItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{network_id}/flex-orders/{order_id}/line-items/{line_item_id}\n  method: put\n  operationId: OrderManagementApiV1_UpdateFlexLineItem\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/loop-orders\n  method: get\n  operationId: OrderManagementApiV1_ListLoopOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{network_id}/loop-orders\n  method: post\n  operationId: OrderManagementApiV1_CreateLoopOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/loop-orders/{order_id}\n  method: get\n  operationId: OrderManagementApiV1_GetLoopOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{network_id}/loop-orders/{order_id}\n  method: put\n  operationId: OrderManagementApiV1_UpdateLoopOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/loop-orders/{order_id}/line-items/{line_item_id}/creatives/bulk-delete\n  method: put\n  operationId: Creatives_DeleteLoopLineItemCreatives\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/loop-orders/{order_id}/line-items/{line_item_id}/creatives/creative-rotation\n  method: put\n  operationId: Creatives_UpdateLoopLineItemCreativeRotation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/takeover-orders\n  method: get\n  operationId: OrderManagementApiV1_ListTakeoverOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{network_id}/takeover-orders\n  method: post\n  operationId: OrderManagementApiV1_CreateTakeoverOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/takeover-orders/{order_id}\n\
  \  method: get\n  operationId: OrderManagementApiV1_GetTakeoverOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{network_id}/takeover-orders/{order_id}\n  method: put\n  operationId: OrderManagementApiV1_UpdateTakeoverOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/takeover-orders/{order_id}/line-items/{line_item_id}/creatives/bulk-delete\n  method: put\n  operationId: Creatives_DeleteTakeoverLineItemCreatives\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/archive\n  method: put\n  operationId: Orders_ArchiveOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{order_id}/book\n  method: put\n  operationId: Orders_BookOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /orders/{order_id}/flex-creatives\n  method: post\n  operationId: Creatives_AddFlexCreativeToAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{order_id}/reopen\n  method: put\n  operationId: Orders_ReopenOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{order_id}/reserve\n  method: put\n  operationId: Orders_ReserveOrder\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /loop-creatives\n  method: get\n  operationId: LoopCreativesV1_ListLoopCreatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /loop-creatives\n  method: post\n  operationId: LoopCreativesV1_CreateLoopCreatives\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/loop-orders/{order_id}/line-items\n  method: get\n  operationId: LoopLineItemsV1_ListLoopLineItems\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{network_id}/loop-orders/{order_id}/line-items\n  method: post\n  operationId: LoopLineItemsV1_CreateLoopLineItem\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/loop-orders/{order_id}/line-items/{line_item_id}\n  method: get\n  operationId: LoopLineItemsV1_GetLoopLineItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{network_id}/loop-orders/{order_id}/line-items/{line_item_id}\n  method: put\n \
  \ operationId: LoopLineItemsV1_UpdateLoopLineItem\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/loop-orders/{order_id}/line-items/{line_item_id}/creative-order\n  method: put\n  operationId: LoopLineItemCreativesV1_ReorderLoopLineItemCreatives\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/loop-orders/{order_id}/line-items/{line_item_id}/creatives\n  method: get\n\
  \  operationId: LoopLineItemCreativesV1_ListLoopLineItemCreatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{network_id}/loop-orders/{order_id}/line-items/{line_item_id}/creatives\n  method: post\n  operationId: LoopLineItemCreativesV1_AssociateLoopLineItemCreativesPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/loop-orders/{order_id}/line-items/{line_item_id}/creatives\n  method: put\n  operationId: LoopLineItemCreativesV1_AssociateLoopLineItemCreativesPut\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/loop-orders/{order_id}/line-items/{line_item_id}/creatives/{creative_id}\n  method: put\n  operationId: LoopLineItemCreativesV1_UpdateLoopLineItemCreative\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/takeover-orders/{order_id}/line-items\n  method: get\n  operationId: TakeoverLineItemsV1_ListTakeoverLineItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /networks/{network_id}/takeover-orders/{order_id}/line-items\n  method: post\n  operationId: TakeoverLineItemsV1_CreateTakeoverLineItem\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/takeover-orders/{order_id}/line-items/{line_item_id}\n  method: get\n  operationId: TakeoverLineItemsV1_GetTakeoverLineItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{network_id}/takeover-orders/{order_id}/line-items/{line_item_id}\n  method: put\n  operationId: TakeoverLineItemsV1_UpdateTakeoverLineItem\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/takeover-orders/{order_id}/line-items/{line_item_id}/creative-order\n  method: put\n  operationId: TakeoverLineItemCreativesV1_ReorderTakeoverLineItemCreatives\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/takeover-orders/{order_id}/line-items/{line_item_id}/creatives\n  method: get\n  operationId: TakeoverLineItemCreativesV1_ListTakeoverLineItemCreatives\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{network_id}/takeover-orders/{order_id}/line-items/{line_item_id}/creatives\n  method: post\n  operationId: TakeoverLineItemCreativesV1_AssociateTakeoverLineItemCreativesPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/takeover-orders/{order_id}/line-items/{line_item_id}/creatives\n  method: put\n  operationId: TakeoverLineItemCreativesV1_AssociateTakeoverLineItemCreativesPut\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{network_id}/takeover-orders/{order_id}/line-items/{line_item_id}/creatives/{creative_id}\n  method: put\n  operationId: TakeoverLineItemCreativesV1_UpdateTakeoverLineItemCreative\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /takeover-creatives\n  method: get\n  operationId: TakeoverCreativesV1_ListTakeoverCreatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /takeover-creatives\n\
  \  method: post\n  operationId: TakeoverCreativesV1_CreateTakeoverCreatives\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/vistarmedia/agentic-access/vistarmedia-agentic-access.yml
summary_line: 96 operations · 45 acting
tags:
- Company
- Advertising
- Out-of-Home Advertising
- Digital Out Of Home
- Programmatic Advertising
- DSP
- Supply Side Platform
- AdTech
---
