---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 22
api_specs:
- filename: lumethic-com-api-keys-api-openapi.yml
  format: yaml
  label: Lumethic API Keys API
  slug: lumethic-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumethic-com/openapi/lumethic-com-api-keys-api-openapi.yml
- filename: lumethic-com-marketplace-api-openapi.yml
  format: yaml
  label: Lumethic Marketplace API
  slug: lumethic-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumethic-com/openapi/lumethic-com-marketplace-api-openapi.yml
- filename: lumethic-com-public-access-api-openapi.yml
  format: yaml
  label: Lumethic Public Access API
  slug: lumethic-com-public-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumethic-com/openapi/lumethic-com-public-access-api-openapi.yml
- filename: lumethic-com-requests-api-openapi.yml
  format: yaml
  label: Lumethic Requests API
  slug: lumethic-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumethic-com/openapi/lumethic-com-requests-api-openapi.yml
- filename: lumethic-com-tags-api-openapi.yml
  format: yaml
  label: Lumethic Tags API
  slug: lumethic-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumethic-com/openapi/lumethic-com-tags-api-openapi.yml
- filename: lumethic-com-verifications-api-openapi.yml
  format: yaml
  label: Lumethic Verifications API
  slug: lumethic-com-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumethic-com/openapi/lumethic-com-verifications-api-openapi.yml
consequence_counts:
  physical: 1
  read: 22
  safety-critical: 1
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Lumethic Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/apikeys/{key_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/marketplace/listings/{listing_id}/purchase
operation_count: 48
overview: 'Lumethic exposes 48 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 24 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lumethic
provider_slug: lumethic-com
slug: lumethic-com-agentic-access
source_filename: lumethic-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/lumethic-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 48\n  by_action_class:\n    connected: 22\n    acting: 26\n  by_consequence:\n    read: 22\n    write: 24\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/verifications/\n  method: get\n  operationId: list_verifications_v1_verifications__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications/\n  method: post\n  operationId: create_verification_v1_verifications__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/claim\n  method: post\n  operationId: claim_verifications_v1_verifications_claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/{verification_id}\n  method: get\n  operationId: get_verification_v1_verifications__verification_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications/{verification_id}\n  method: delete\n  operationId: delete_verification_v1_verifications__verification_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/{verification_id}/share\n  method: get\n  operationId: get_verification_share_v1_verifications__verification_id__share_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications/{verification_id}/share\n  method: post\n  operationId: create_or_update_verification_share_v1_verifications__verification_id__share_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/verifications/{verification_id}/share\n  method: delete\n  operationId: delete_verification_share_v1_verifications__verification_id__share_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/{verification_id}/share/invites\n  method: post\n  operationId: add_verification_invite_v1_verifications__verification_id__share_invites_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/{verification_id}/share/invites\n  method: delete\n  operationId: remove_verification_invite_v1_verifications__verification_id__share_invites_delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/{verification_id}/analytics/views\n  method: get\n  operationId: get_verification_view_analytics_v1_verifications__verification_id__analytics_views_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications/{verification_id}/renditions/thumbnail\n  method: get\n  operationId: get_verification_thumbnail_v1_verifications__verification_id__renditions_thumbnail_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications/{verification_id}/renditions/signed/original\n\
  \  method: get\n  operationId: get_verification_watermarked_image_v1_verifications__verification_id__renditions_signed_original_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications/{verification_id}/psd-export\n  method: post\n  operationId: request_psd_export_v1_verifications__verification_id__psd_export_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/{verification_id}/psd-export\n  method: get\n  operationId: get_psd_export_status_v1_verifications__verification_id__psd_export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/verifications/{verification_id}/psd-export/download\n  method: get\n  operationId: download_psd_export_v1_verifications__verification_id__psd_export_download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications/{verification_id}/image\n  method: get\n  operationId: get_verification_image_v1_verifications__verification_id__image_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications/{verification_id}/tags\n  method: put\n  operationId: set_verification_tags_v1_verifications__verification_id__tags_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/{verification_id}/tags\n  method: post\n  operationId: add_verification_tags_endpoint_v1_verifications__verification_id__tags_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/{verification_id}/tags/{tag_id}\n  method: delete\n  operationId: remove_verification_tag_endpoint_v1_verifications__verification_id__tags__tag_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/{verification_id}/comments\n\
  \  method: get\n  operationId: list_verification_comments_v1_verifications__verification_id__comments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications/{verification_id}/comments\n  method: post\n  operationId: create_verification_comment_v1_verifications__verification_id__comments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/{verification_id}/comments/{comment_id}\n  method: patch\n  operationId: update_verification_comment_v1_verifications__verification_id__comments__comment_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/{verification_id}/comments/{comment_id}\n  method: delete\n  operationId: delete_verification_comment_v1_verifications__verification_id__comments__comment_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apikeys/\n  method: post\n  operationId: create_api_key_v1_apikeys__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/apikeys/\n  method: get\n  operationId: list_api_keys_v1_apikeys__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apikeys/{key_id}\n  method: delete\n  operationId: revoke_api_key_v1_apikeys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/marketplace/listings\n  method: post\n  operationId: create_listing_v1_marketplace_listings_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/marketplace/listings\n  method: get\n  operationId: get_seller_listings_v1_marketplace_listings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/marketplace/listings/{listing_id}\n  method: put\n  operationId: update_listing_v1_marketplace_listings__listing_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/marketplace/listings/{listing_id}\n  method: delete\n  operationId: deactivate_listing_v1_marketplace_listings__listing_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/marketplace/listings/{listing_id}\n  method: get\n  operationId: get_listing_v1_marketplace_listings__listing_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/marketplace/sales\n  method: get\n  operationId: get_seller_sales_v1_marketplace_sales_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/marketplace/listings/{listing_id}/analytics/sales\n  method: get\n  operationId: get_listing_sales_analytics_v1_marketplace_listings__listing_id__analytics_sales_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/marketplace/listings/{listing_id}/purchase\n\
  \  method: post\n  operationId: initiate_purchase_v1_marketplace_listings__listing_id__purchase_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/marketplace/purchases\n  method: get\n  operationId: get_buyer_purchases_v1_marketplace_purchases_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/marketplace/purchases/{purchase_id}/download\n  method: get\n  operationId: download_purchased_image_v1_marketplace_purchases__purchase_id__download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/marketplace/listings/{listing_id}/download\n  method: get\n  operationId: download_listing_image_v1_marketplace_listings__listing_id__download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tags/\n  method: get\n  operationId: list_tags_v1_tags__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tags/\n  method: post\n  operationId: create_tag_v1_tags__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tags/{tag_id}\n  method: patch\n  operationId: update_tag_v1_tags__tag_id__patch\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tags/{tag_id}\n  method: delete\n  operationId: delete_tag_v1_tags__tag_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/requests\n  method: post\n  operationId: create_request_v1_requests_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/requests\n  method: get\n  operationId: list_requests_v1_requests_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/requests/{request_id}\n  method: get\n  operationId: get_request_v1_requests__request_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/requests/{request_id}\n  method: patch\n  operationId: update_request_v1_requests__request_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/requests/{request_id}\n  method: delete\n  operationId: delete_request_v1_requests__request_id__delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/public/health\n  method: get\n  operationId: health_check_v1_public_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lumethic-com/agentic-access/lumethic-com-agentic-access.yml
summary_line: 48 operations · 26 acting · 1 human-in-the-loop
tags:
- Photo Verification
- Image Authentication
- AI Detection
- Forensic Analysis
- Media Integrity
---
