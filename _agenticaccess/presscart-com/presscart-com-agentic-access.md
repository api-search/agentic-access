---
acting_count: 69
action_class_counts:
  acting: 69
  connected: 78
api_specs:
- filename: presscart-com-agreements-api-openapi.yml
  format: yaml
  label: Presscart Agreements API
  slug: presscart-com-agreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-agreements-api-openapi.yml
- filename: presscart-com-article-comments-api-openapi.yml
  format: yaml
  label: Presscart Article Comments API
  slug: presscart-com-article-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-article-comments-api-openapi.yml
- filename: presscart-com-articles-api-openapi.yml
  format: yaml
  label: Presscart Articles API
  slug: presscart-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-articles-api-openapi.yml
- filename: presscart-com-auth-api-openapi.yml
  format: yaml
  label: Presscart Auth API
  slug: presscart-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-auth-api-openapi.yml
- filename: presscart-com-campaigns-api-openapi.yml
  format: yaml
  label: Presscart Campaigns API
  slug: presscart-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-campaigns-api-openapi.yml
- filename: presscart-com-comments-api-openapi.yml
  format: yaml
  label: Presscart Comments API
  slug: presscart-com-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-comments-api-openapi.yml
- filename: presscart-com-credits-api-openapi.yml
  format: yaml
  label: Presscart Credits API
  slug: presscart-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-credits-api-openapi.yml
- filename: presscart-com-files-api-openapi.yml
  format: yaml
  label: Presscart Files API
  slug: presscart-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-files-api-openapi.yml
- filename: presscart-com-folders-api-openapi.yml
  format: yaml
  label: Presscart Folders API
  slug: presscart-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-folders-api-openapi.yml
- filename: presscart-com-order-items-api-openapi.yml
  format: yaml
  label: Presscart Order Items API
  slug: presscart-com-order-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-order-items-api-openapi.yml
- filename: presscart-com-orders-api-openapi.yml
  format: yaml
  label: Presscart Orders API
  slug: presscart-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-orders-api-openapi.yml
- filename: presscart-com-outlet-disclaimers-api-openapi.yml
  format: yaml
  label: Presscart Outlet Disclaimers API
  slug: presscart-com-outlet-disclaimers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-outlet-disclaimers-api-openapi.yml
- filename: presscart-com-outlets-api-openapi.yml
  format: yaml
  label: Presscart Outlets API
  slug: presscart-com-outlets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-outlets-api-openapi.yml
- filename: presscart-com-product-types-api-openapi.yml
  format: yaml
  label: Presscart Product Types API
  slug: presscart-com-product-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-product-types-api-openapi.yml
- filename: presscart-com-products-api-openapi.yml
  format: yaml
  label: Presscart Products API
  slug: presscart-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-products-api-openapi.yml
- filename: presscart-com-profiles-api-openapi.yml
  format: yaml
  label: Presscart Profiles API
  slug: presscart-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-profiles-api-openapi.yml
- filename: presscart-com-publisher-api-openapi.yml
  format: yaml
  label: Presscart Publisher API
  slug: presscart-com-publisher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-publisher-api-openapi.yml
- filename: presscart-com-questionnaires-api-openapi.yml
  format: yaml
  label: Presscart Questionnaires API
  slug: presscart-com-questionnaires-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-questionnaires-api-openapi.yml
- filename: presscart-com-tags-api-openapi.yml
  format: yaml
  label: Presscart Tags API
  slug: presscart-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-tags-api-openapi.yml
- filename: presscart-com-teams-api-openapi.yml
  format: yaml
  label: Presscart Teams API
  slug: presscart-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presscart-com/openapi/presscart-com-teams-api-openapi.yml
consequence_counts:
  physical: 7
  read: 78
  write: 62
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Presscart Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /campaigns/{campaign_id}/order-items
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /order-items/{order_item_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /teams/{slug}/campaigns/{campaign_id}/order-items
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /teams/{slug}/campaigns/{campaign_id}/order-items
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /teams/{slug}/orders/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /teams/{team_slug}/funding/purchases
operation_count: 147
overview: 'Presscart exposes 147 API operations that an AI agent could call, of which 69 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 78 read, 62 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Presscart
provider_slug: presscart-com
slug: presscart-com-agentic-access
source_filename: presscart-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/presscart-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 147\n  by_action_class:\n    connected: 78\n    acting: 69\n  by_consequence:\n    read: 78\n    write: 62\n    physical: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /auth/token\n  method: get\n  operationId: getAuthToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agreements/{agreement_key}\n  method: get\n  operationId: getAgreementsByAgreementKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /teams/{slug}/attachments\n  method: post\n  operationId: postTeamsBySlugAttachments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/attachments/{attachment_id}\n  method: delete\n  operationId: deleteTeamsBySlugAttachmentsByAttachmentId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /comments/mentions/suggestions\n  method: get\n  operationId: getCommentsMentionsSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /comments/mentions/me\n  method: get\n  operationId: getCommentsMentionsMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comments/mentions/mark-read\n  method: post\n  operationId: postCommentsMentionsMarkRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{team_slug}/credits/total\n  method: get\n  operationId: getTeamsByTeamSlugCreditsTotal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_slug}/funding/purchases\n  method: post\n  operationId: postTeamsByTeamSlugFundingPurchases\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{team_slug}/funding/purchases\n  method: get\n  operationId: getTeamsByTeamSlugFundingPurchases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_slug}/funding/purchases/{purchase_id}\n  method: get\n  operationId: getTeamsByTeamSlugFundingPurchasesByPurchaseId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/orders/checkout\n  method: post\n  operationId: postTeamsBySlugOrdersCheckout\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/orders/approvals/{approval_id}\n  method: get\n  operationId: getTeamsBySlugOrdersApprovalsByApprovalId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/orders/{order_id}\n  method: get\n  operationId: getTeamsBySlugOrdersByOrderId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/orders/{order_id}/invoices/{invoice_id}/pdf\n  method: get\n  operationId: getTeamsBySlugOrdersByOrderIdInvoicesByInvoiceIdPdf\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product-types\n  method: get\n  operationId: getProductTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/profiles/{profile_id}\n  method: get\n  operationId: getTeamsBySlugProfilesByProfileId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/profiles/{profile_id}\n  method: patch\n  operationId: patchTeamsBySlugProfilesByProfileId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/profiles/{profile_id}/campaigns\n\
  \  method: get\n  operationId: getTeamsBySlugProfilesByProfileIdCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/profiles/{profile_id}/order-items\n  method: get\n  operationId: getTeamsBySlugProfilesByProfileIdOrderItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/profiles/{profile_id}/orders\n  method: get\n  operationId: getTeamsBySlugProfilesByProfileIdOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/campaigns\n  method: post\n  operationId: postTeamsBySlugCampaigns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/campaigns/upload-content\n  method: post\n  operationId: postTeamsBySlugCampaignsUploadContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/campaigns/{campaign_id}\n  method: get\n  operationId: getTeamsBySlugCampaignsByCampaignId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/campaigns/{campaign_id}\n  method: put\n  operationId: putTeamsBySlugCampaignsByCampaignId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/campaigns/{campaign_id}/profile\n  method: get\n  operationId: getTeamsBySlugCampaignsByCampaignIdProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/campaigns/{campaign_id}/articles\n  method: get\n  operationId: getTeamsBySlugCampaignsByCampaignIdArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/campaigns/{campaign_id}/articles/status-count\n  method: get\n  operationId: getTeamsBySlugCampaignsByCampaignIdArticlesStatusCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /teams/{slug}/campaigns/{campaign_id}/order-items\n  method: post\n  operationId: postTeamsBySlugCampaignsByCampaignIdOrderItems\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/campaigns/{campaign_id}/order-items\n  method: patch\n  operationId: patchTeamsBySlugCampaignsByCampaignIdOrderItems\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/files/upload\n\
  \  method: post\n  operationId: postTeamsBySlugFilesUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/files\n  method: get\n  operationId: getTeamsBySlugFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/files/{file_id}/download\n  method: get\n  operationId: getTeamsBySlugFilesByFileIdDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/files/move\n  method: post\n  operationId: postTeamsBySlugFilesMove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/files/{file_id}\n  method: get\n  operationId: getTeamsBySlugFilesByFileId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/files/{file_id}\n  method: delete\n  operationId: deleteTeamsBySlugFilesByFileId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/folders\n  method: post\n  operationId: postTeamsBySlugFolders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/folders\n  method: get\n  operationId: getTeamsBySlugFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/folders/{folder_id}\n  method: patch\n  operationId: patchTeamsBySlugFoldersByFolderId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/folders/{folder_id}\n  method: delete\n  operationId: deleteTeamsBySlugFoldersByFolderId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /articles/{article_id}/comments\n  method: get\n  operationId: getArticlesByArticleIdComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/{article_id}/comments\n  method: post\n  operationId: postArticlesByArticleIdComments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /articles/{article_id}/comments/{comment_id}\n  method: get\n  operationId: getArticlesByArticleIdCommentsByCommentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/{article_id}/comments/{comment_id}\n  method: put\n  operationId: putArticlesByArticleIdCommentsByCommentId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /articles/{article_id}/comments/{comment_id}/archive\n  method: delete\n  operationId: deleteArticlesByArticleIdCommentsByCommentIdArchive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/articles/{article_id}\n  method: get\n  operationId: getTeamsBySlugArticlesByArticleId\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/articles/{article_id}\n  method: put\n  operationId: putTeamsBySlugArticlesByArticleId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/articles/{article_id}/order-line-items\n  method: get\n  operationId: getTeamsBySlugArticlesByArticleIdOrderLineItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/articles/{article_id}/approve-brief\n  method: patch\n  operationId: patchTeamsBySlugArticlesByArticleIdApproveBrief\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/articles/{article_id}/approve-draft\n  method: patch\n  operationId: patchTeamsBySlugArticlesByArticleIdApproveDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/articles/{article_id}/upload-own-article\n  method: post\n  operationId: postTeamsBySlugArticlesByArticleIdUploadOwnArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/articles/{article_id}/replace-file\n  method: post\n  operationId: postTeamsBySlugArticlesByArticleIdReplaceFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/articles/{article_id}/submit\n  method: post\n  operationId: postTeamsBySlugArticlesByArticleIdSubmit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/articles/{article_id}/request-update\n  method: patch\n  operationId: patchTeamsBySlugArticlesByArticleIdRequestUpdate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/articles/{article_id}/request-update\n  method: post\n  operationId: postTeamsBySlugArticlesByArticleIdRequestUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/articles/{article_id}/request-writing\n  method: patch\n  operationId: patchTeamsBySlugArticlesByArticleIdRequestWriting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/articles/{article_id}/publish\n  method: patch\n  operationId: patchTeamsBySlugArticlesByArticleIdPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/articles\n  method: get\n  operationId: getTeamsBySlugArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/articles/{article_id}/reject\n  method: post\n  operationId: postTeamsBySlugArticlesByArticleIdReject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/outlets\n  method: get\n  operationId: getTeamsBySlugOutlets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/outlets\n  method: post\n  operationId: postTeamsBySlugOutlets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/outlets/stats\n  method: get\n  operationId: getTeamsBySlugOutletsStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/outlets/{outlet_id}/domain-verification\n\
  \  method: post\n  operationId: postTeamsBySlugOutletsByOutletIdDomainVerification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/outlets/{outlet_id}/domain-verification/verify\n  method: post\n  operationId: postTeamsBySlugOutletsByOutletIdDomainVerificationVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/outlets/{outlet_id}\n  method: get\n  operationId: getTeamsBySlugOutletsByOutletId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/outlets/{outlet_id}\n  method: put\n  operationId: putTeamsBySlugOutletsByOutletId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/outlets/{outlet_id}/niches/{niche}\n  method: patch\n  operationId: patchTeamsBySlugOutletsByOutletIdNichesByNiche\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/outlets/{outlet_id}/authorization\n  method: post\n  operationId: postTeamsBySlugOutletsByOutletIdAuthorization\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/outlets/{outlet_id}/authorization\n  method: get\n  operationId: getTeamsBySlugOutletsByOutletIdAuthorization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/outlets/{outlet_id}/channels\n  method: get\n  operationId: getTeamsBySlugOutletsByOutletIdChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/outlets/{outlet_id}/channels\n  method: post\n  operationId: postTeamsBySlugOutletsByOutletIdChannels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/outlets/{outlet_id}/channels/{channel_id}\n  method: patch\n  operationId: patchTeamsBySlugOutletsByOutletIdChannelsByChannelId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/outlets/{outlet_id}/channels/{channel_id}\n  method: delete\n  operationId: deleteTeamsBySlugOutletsByOutletIdChannelsByChannelId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/products/marketplace/listings\n  method: get\n  operationId: getTeamsBySlugProductsMarketplaceListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/marketplace/locations\n  method: get\n  operationId: getTeamsBySlugMarketplaceLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/products/marketplace/listings/{product_id}\n  method: get\n  operationId: getTeamsBySlugProductsMarketplaceListingsByProductId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/products/marketplace/categories\n  method: get\n  operationId: getTeamsBySlugProductsMarketplaceCategories\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/marketplace/disclaimers\n  method: get\n  operationId: getTeamsBySlugMarketplaceDisclaimers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/marketplace/tags\n  method: get\n  operationId: getTeamsBySlugMarketplaceTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/products/listings\n  method: get\n  operationId: getTeamsBySlugProductsListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/products/listings\n  method: post\n  operationId: postTeamsBySlugProductsListings\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/products/listings/{product_id}\n  method: get\n  operationId: getTeamsBySlugProductsListingsByProductId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/products/listings/{product_id}\n  method: put\n  operationId: putTeamsBySlugProductsListingsByProductId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/products/listings/{product_id}\n\
  \  method: patch\n  operationId: patchTeamsBySlugProductsListingsByProductId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/products/{product_id}/status\n  method: patch\n  operationId: patchTeamsBySlugProductsByProductIdStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/products/listings/outlets/{outlet_id}\n  method: get\n  operationId: getTeamsBySlugProductsListingsOutletsByOutletId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /teams\n  method: get\n  operationId: getTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/slug/{slug}\n  method: get\n  operationId: getTeamsSlugBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_id}/profiles\n  method: get\n  operationId: getTeamsByTeamIdProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{slug}/products\n  method: get\n  operationId: getTeamsBySlugProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_id}\n  method: patch\n  operationId: patchTeamsByTeamId\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{team_id}\n  method: get\n  operationId: getTeamsByTeamId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_id}\n  method: put\n  operationId: putTeamsByTeamId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{slug}/order-items\n  method: get\n  operationId: getTeamsBySlugOrderItems\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/{article_id}\n  method: get\n  operationId: getArticlesByArticleId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/{article_id}\n  method: put\n  operationId: putArticlesByArticleId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /articles/{article_id}/approve-brief\n  method: patch\n  operationId: patchArticlesByArticleIdApproveBrief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /articles/{article_id}/approve-draft\n  method: patch\n  operationId: patchArticlesByArticleIdApproveDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /articles/{article_id}/comments/{comment_reference}\n  method: put\n  operationId: putArticlesByArticleIdCommentsByCommentReference\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /articles/{article_id}/comments/{comment_reference}\n  method: delete\n  operationId: deleteArticlesByArticleIdCommentsByCommentReference\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns\n  method: get\n  operationId: getCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns\n  method: post\n  operationId: postCampaigns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (44 KB total) ---\n# Full source: https://artifacts.apis.io/presscart-com/agentic-access/presscart-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/presscart-com/agentic-access/presscart-com-agentic-access.yml
summary_line: 147 operations · 69 acting
tags:
- Media
- SEO
- Artificial Intelligence
- Marketing
- Platform
---
