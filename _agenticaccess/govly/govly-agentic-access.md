---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 34
api_specs:
- filename: govly-awards-api-openapi.yml
  format: yaml
  label: Govly Awards API
  slug: govly-awards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-awards-api-openapi.yml
- filename: govly-documents-api-openapi.yml
  format: yaml
  label: Govly Documents API
  slug: govly-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-documents-api-openapi.yml
- filename: govly-follows-api-openapi.yml
  format: yaml
  label: Govly Follows API
  slug: govly-follows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-follows-api-openapi.yml
- filename: govly-inbox-api-openapi.yml
  format: yaml
  label: Govly Inbox API
  slug: govly-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-inbox-api-openapi.yml
- filename: govly-opportunities-api-openapi.yml
  format: yaml
  label: Govly Opportunities API
  slug: govly-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-opportunities-api-openapi.yml
- filename: govly-quote-submissions-api-openapi.yml
  format: yaml
  label: Govly Quote Submissions API
  slug: govly-quote-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-quote-submissions-api-openapi.yml
- filename: govly-saved-searches-api-openapi.yml
  format: yaml
  label: Govly Saved Searches API
  slug: govly-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-saved-searches-api-openapi.yml
- filename: govly-workspace-attachments-api-openapi.yml
  format: yaml
  label: Govly Workspace Attachments API
  slug: govly-workspace-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-workspace-attachments-api-openapi.yml
- filename: govly-workspace-comments-api-openapi.yml
  format: yaml
  label: Govly Workspace Comments API
  slug: govly-workspace-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-workspace-comments-api-openapi.yml
- filename: govly-workspace-members-api-openapi.yml
  format: yaml
  label: Govly Workspace Members API
  slug: govly-workspace-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-workspace-members-api-openapi.yml
- filename: govly-workspaces-api-openapi.yml
  format: yaml
  label: Govly Workspaces API
  slug: govly-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-workspaces-api-openapi.yml
- filename: govly-contacts-api-openapi.yml
  format: yaml
  label: Govly Contacts API
  slug: govly-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-contacts-api-openapi.yml
- filename: govly-organization-labels-api-openapi.yml
  format: yaml
  label: Govly Organization Labels API
  slug: govly-organization-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-organization-labels-api-openapi.yml
- filename: govly-organization-users-api-openapi.yml
  format: yaml
  label: Govly Organization Users API
  slug: govly-organization-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-organization-users-api-openapi.yml
- filename: govly-places-api-openapi.yml
  format: yaml
  label: Govly Places API
  slug: govly-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-places-api-openapi.yml
- filename: govly-product-catalogs-api-openapi.yml
  format: yaml
  label: Govly Product Catalogs API
  slug: govly-product-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-product-catalogs-api-openapi.yml
- filename: govly-shares-api-openapi.yml
  format: yaml
  label: Govly Shares API
  slug: govly-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-shares-api-openapi.yml
- filename: govly-signals-api-openapi.yml
  format: yaml
  label: Govly Signals API
  slug: govly-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-signals-api-openapi.yml
consequence_counts:
  read: 34
  write: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Govly Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 57
overview: 'Govly exposes 57 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 read and 23 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Govly
provider_slug: govly
slug: govly-agentic-access
source_filename: govly-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/govly-awards-api-openapi.yml, openapi/govly-contacts-api-openapi.yml, openapi/govly-documents-api-openapi.yml,\n  openapi/govly-follows-api-openapi.yml, openapi/govly-inbox-api-openapi.yml, openapi/govly-opportunities-api-openapi.yml,\n  openapi/govly-organization-labels-api-openapi.yml, openapi/govly-organization-users-api-openapi.yml,\n  openapi/govly-places-api-openapi.yml, openapi/govly-product-catalogs-api-openapi.yml, openapi/govly-quote-submissions-api-openapi.yml,\n  openapi/govly-saved-searches-api-openapi.yml, openapi/govly-shares-api-openapi.yml, openapi/govly-signals-api-openapi.yml,\n  openapi/govly-workspace-attachments-api-openapi.yml, openapi/govly-workspace-comments-api-openapi.yml,\n  openapi/govly-workspace-members-api-openapi.yml, openapi/govly-workspaces-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting\
  \ point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 57\n  by_action_class:\n    connected: 34\n    acting: 23\n  by_consequence:\n    read: 34\n    write: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /api/tools/v1/awards/{id}\n  method: get\n  operationId: show_award\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/awards/search\n  method: post\n  operationId: search_awards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/contacts/{id}\n  method: get\n  operationId: show_contact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/contacts/search\n\
  \  method: post\n  operationId: search_contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/documents/read\n  method: get\n  operationId: document_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/documents/download\n  method: get\n  operationId: document_download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/follows\n  method: post\n  operationId: follow_entity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/tools/v1/follows\n  method: delete\n  operationId: unfollow_entity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/inbox_views\n  method: get\n  operationId: list_inbox_views\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/inbox_items\n  method: get\n  operationId: list_inbox_items\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/inbox_items/search\n  method: post\n  operationId: search_inbox_items\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/inbox_items/{id}\n  method: get\n  operationId: show_inbox_item\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/inbox_items/{id}/accept\n  method: post\n  operationId: accept_inbox_item\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/inbox_items/{id}/dismiss\n  method: post\n  operationId: dismiss_inbox_item\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/tools/v1/inbox_items/{id}/decline\n  method: post\n  operationId: decline_inbox_item\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/inbox_items/{id}/restore\n  method: post\n  operationId: restore_inbox_item\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/opportunities\n  method: get\n  operationId: fetch_opportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/tools/v1/opportunities/{id}\n  method: get\n  operationId: show_opportunity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/opportunities/search\n  method: post\n  operationId: search_opportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/opportunities/{opportunityId}/not_interested\n  method: post\n  operationId: mark_opportunity_not_interested\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/opportunities/{opportunityId}/not_interested\n  method: delete\n\
  \  operationId: undo_opportunity_not_interested\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/organization_labels\n  method: get\n  operationId: list_organization_labels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/organization_labels\n  method: post\n  operationId: create_organization_label\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/organization_labels/{id}\n  method:\
  \ patch\n  operationId: update_organization_label\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/organization_labels/{id}\n  method: delete\n  operationId: delete_organization_label\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/organization_users\n  method: get\n  operationId: list_organization_users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/places/search\n  method:\
  \ post\n  operationId: search_places\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/places/list\n  method: post\n  operationId: list_places\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/product_catalogs\n  method: get\n  operationId: list_product_catalogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/product_catalogs/search\n  method: post\n  operationId: search_product_catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/quote/submissions/requirements\n  method: get\n  operationId: get_quote_submission_requirements\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/quote/submissions\n  method: get\n  operationId: list_quote_submissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/quote/submissions\n  method: post\n  operationId: create_quote_submission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/quote/submissions/{id}\n  method: get\n  operationId: show_quote_submission\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/tools/v1/awards/saved_searches\n  method: get\n  operationId: list_award_saved_searches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/awards/saved_searches\n  method: post\n  operationId: create_award_saved_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/awards/saved_searches/{id}\n  method: get\n  operationId: show_award_saved_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/awards/saved_searches/{id}\n  method: patch\n  operationId: update_award_saved_search\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/awards/saved_searches/{savedSearchId}/results\n  method: get\n  operationId: execute_award_saved_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/opportunities/saved_searches\n  method: get\n  operationId: list_opportunity_saved_searches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/opportunities/saved_searches\n  method: post\n  operationId: create_opportunity_saved_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/opportunities/saved_searches/{id}\n  method: get\n  operationId: show_opportunity_saved_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/opportunities/saved_searches/{id}\n  method: patch\n  operationId: update_opportunity_saved_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/opportunities/saved_searches/{savedSearchId}/results\n  method: get\n  operationId: list_opportunity_saved_search_results\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/shares\n  method: post\n  operationId: share_entity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/signals/{id}\n  method: get\n  operationId: show_signal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/signals/search\n  method: post\n  operationId: search_signals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/workspaces/{workspaceId}/attachments\n  method:\
  \ get\n  operationId: list_workspace_attachments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/workspaces/{workspaceId}/attachments\n  method: post\n  operationId: upload_workspace_attachments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/workspaces/{workspaceId}/comments\n  method: post\n  operationId: create_workspace_comment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/workspaces/{workspaceId}/members\n\
  \  method: post\n  operationId: add_workspace_member\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/workspaces/{workspaceId}/members\n  method: delete\n  operationId: remove_workspace_member\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/workspaces\n  method: get\n  operationId: list_workspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/workspaces\n  method: post\n\
  \  operationId: create_workspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/v1/workspaces/search\n  method: post\n  operationId: search_workspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/workspaces/{id}\n  method: get\n  operationId: show_workspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/v1/workspaces/{id}\n  method: patch\n  operationId: update_workspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/govly/agentic-access/govly-agentic-access.yml
summary_line: 57 operations · 23 acting
tags:
- Company
- Government
- Public Sector
- Procurement
- Government Contracting
- GovTech
- Market Intelligence
- Awards
- Opportunities
- Agents
---
