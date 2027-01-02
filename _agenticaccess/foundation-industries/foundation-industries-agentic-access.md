---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 14
api_specs:
- filename: foundation-industries-buyer-dfm-discussions-api-openapi.yml
  format: yaml
  label: Foundation Industries Buyer DFM Discussions API
  slug: foundation-industries-buyer-dfm-discussions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundation-industries/openapi/foundation-industries-buyer-dfm-discussions-api-openapi.yml
- filename: foundation-industries-buyer-files-api-openapi.yml
  format: yaml
  label: Foundation Industries Buyer Files API
  slug: foundation-industries-buyer-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundation-industries/openapi/foundation-industries-buyer-files-api-openapi.yml
- filename: foundation-industries-buyer-materials-api-openapi.yml
  format: yaml
  label: Foundation Industries Buyer Materials API
  slug: foundation-industries-buyer-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundation-industries/openapi/foundation-industries-buyer-materials-api-openapi.yml
- filename: foundation-industries-buyer-part-types-api-openapi.yml
  format: yaml
  label: Foundation Industries Buyer Part Types API
  slug: foundation-industries-buyer-part-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundation-industries/openapi/foundation-industries-buyer-part-types-api-openapi.yml
- filename: foundation-industries-buyer-quotes-api-openapi.yml
  format: yaml
  label: Foundation Industries Buyer Quotes API
  slug: foundation-industries-buyer-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundation-industries/openapi/foundation-industries-buyer-quotes-api-openapi.yml
- filename: foundation-industries-buyer-rfqs-api-openapi.yml
  format: yaml
  label: Foundation Industries Buyer RFQs API
  slug: foundation-industries-buyer-rfqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundation-industries/openapi/foundation-industries-buyer-rfqs-api-openapi.yml
- filename: foundation-industries-health-api-openapi.yml
  format: yaml
  label: Foundation Industries Health API
  slug: foundation-industries-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundation-industries/openapi/foundation-industries-health-api-openapi.yml
- filename: foundation-industries-supplier-api-openapi.yml
  format: yaml
  label: Foundation Industries Supplier API
  slug: foundation-industries-supplier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundation-industries/openapi/foundation-industries-supplier-api-openapi.yml
consequence_counts:
  physical: 1
  read: 14
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Foundation Industries Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/supplier/rfqs/{rfq_id}/quotes/{quote_id}/acknowledge-po
operation_count: 29
overview: 'Foundation Industries exposes 29 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 14 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Foundation Industries
provider_slug: foundation-industries
slug: foundation-industries-agentic-access
source_filename: foundation-industries-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/foundation-industries-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 14\n    acting: 15\n  by_consequence:\n    read: 14\n    write: 14\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/buyer/rfqs\n  method: get\n  operationId: list_rfqs_api_buyer_rfqs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/buyer/rfqs\n  method: post\n  operationId: create_rfq_api_buyer_rfqs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/buyer/rfqs/{rfq_id}/complete\n  method: get\n  operationId: get_rfq_complete_api_buyer_rfqs__rfq_id__complete_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/buyer/rfqs/{rfq_id}/award\n  method: post\n  operationId: award_rfq_api_buyer_rfqs__rfq_id__award_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/buyer/rfqs/{rfq_id}/quotes/{quote_id}\n  method: get\n  operationId: get_quote_detail_api_buyer_rfqs__rfq_id__quotes__quote_id__get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/buyer/rfqs/{rfq_id}/quotes/{quote_id}/line-items/{line_item_id}\n  method: patch\n  operationId: update_line_item_status_api_buyer_rfqs__rfq_id__quotes__quote_id__line_items__line_item_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/buyer/rfqs/{rfq_id}/quotes/{quote_id}/line-items/{line_item_id}\n  method: get\n  operationId: get_line_item_detail_route_api_buyer_rfqs__rfq_id__quotes__quote_id__line_items__line_item_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/buyer/rfqs/{rfq_id}/quotes/{quote_id}/line-items/{line_item_id}/approve-price\n\
  \  method: post\n  operationId: approve_line_item_price_api_buyer_rfqs__rfq_id__quotes__quote_id__line_items__line_item_id__approve_price_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/buyer/rfqs/{rfq_id}/quotes/{quote_id}/line-items/{line_item_id}/messages\n  method: post\n  operationId: add_line_item_message_route_api_buyer_rfqs__rfq_id__quotes__quote_id__line_items__line_item_id__messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/buyer/rfqs/{rfq_id}/quotes/{quote_id}/line-items/{line_item_id}/attachments\n\
  \  method: post\n  operationId: replace_line_item_attachments_route_api_buyer_rfqs__rfq_id__quotes__quote_id__line_items__line_item_id__attachments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/buyer/discussions/rfqs/{rfq_id}\n  method: get\n  operationId: list_discussions_api_buyer_discussions_rfqs__rfq_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/buyer/discussions/rfqs/{rfq_id}\n  method: post\n  operationId: create_discussion_api_buyer_discussions_rfqs__rfq_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/buyer/files/upload\n  method: post\n  operationId: upload_file_api_buyer_files_upload_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/buyer/materials\n  method: get\n  operationId: list_materials_api_buyer_materials_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/buyer/part-types\n  method: get\n  operationId: list_part_types_api_buyer_part_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/supplier/rfqs\n  method: get\n  operationId: list_supplier_rfqs_api_supplier_rfqs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/supplier/metrics\n  method: get\n  operationId: fetch_supplier_metrics_api_supplier_metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/supplier/profile\n  method: get\n  operationId: fetch_supplier_profile_api_supplier_profile_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/supplier/profile\n  method: patch\n  operationId: update_supplier_profile_route_api_supplier_profile_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/supplier/rfqs/{rfq_id}\n  method: get\n  operationId: fetch_supplier_rfq_detail_api_supplier_rfqs__rfq_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/supplier/rfqs/{rfq_id}/quotes\n  method: post\n  operationId: create_supplier_quote_api_supplier_rfqs__rfq_id__quotes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/supplier/rfqs/{rfq_id}/quotes/{quote_id}\n  method: get\n  operationId: fetch_supplier_quote_detail_api_supplier_rfqs__rfq_id__quotes__quote_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/supplier/rfqs/{rfq_id}/quotes/{quote_id}/lead-time\n  method: post\n  operationId: update_supplier_lead_time_route_api_supplier_rfqs__rfq_id__quotes__quote_id__lead_time_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/supplier/rfqs/{rfq_id}/quotes/{quote_id}/line-items/{line_item_id}\n  method: get\n  operationId: fetch_supplier_line_item_detail_api_supplier_rfqs__rfq_id__quotes__quote_id__line_items__line_item_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/supplier/rfqs/{rfq_id}/quotes/{quote_id}/line-items/{line_item_id}/price\n\
  \  method: post\n  operationId: update_supplier_line_item_price_route_api_supplier_rfqs__rfq_id__quotes__quote_id__line_items__line_item_id__price_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/supplier/rfqs/{rfq_id}/quotes/{quote_id}/line-items/{line_item_id}/complete\n  method: post\n  operationId: complete_supplier_line_item_route_api_supplier_rfqs__rfq_id__quotes__quote_id__line_items__line_item_id__complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/supplier/rfqs/{rfq_id}/quotes/{quote_id}/line-items/{line_item_id}/messages\n\
  \  method: post\n  operationId: post_supplier_line_item_message_api_supplier_rfqs__rfq_id__quotes__quote_id__line_items__line_item_id__messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/supplier/rfqs/{rfq_id}/quotes/{quote_id}/acknowledge-po\n  method: post\n  operationId: acknowledge_purchase_order_route_api_supplier_rfqs__rfq_id__quotes__quote_id__acknowledge_po_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId:\
  \ healthcheck_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/foundation-industries/agentic-access/foundation-industries-agentic-access.yml
summary_line: 29 operations · 15 acting
tags:
- Manufacturing
- CNC
- Prototyping
- Hardware
- Y Combinator
---
