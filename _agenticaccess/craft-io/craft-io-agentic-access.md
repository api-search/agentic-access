---
acting_count: 25
action_class_counts:
  acting: 25
  connected: 33
api_specs:
- filename: docs
  format: yaml
  label: Craft.io Workspace API
  slug: craftio-workspace-api
  spec_type: OpenAPI
  url: https://api.craft.io/docs
- filename: docs
  format: yaml
  label: Craft.io Portfolio API
  slug: craftio-portfolio-api
  spec_type: OpenAPI
  url: https://api.craft.io/docs
- filename: docs
  format: yaml
  label: Craft.io Feedback Portal API
  slug: craftio-feedback-portal-api
  spec_type: OpenAPI
  url: https://api.craft.io/docs
- filename: craft-io-feedback-items-api-openapi.yml
  format: yaml
  label: Craft.io Feedback items API
  slug: craft-io-feedback-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craft-io/openapi/craft-io-feedback-items-api-openapi.yml
- filename: craft-io-feedback-portals-api-openapi.yml
  format: yaml
  label: Craft.io Feedback Portals API
  slug: craft-io-feedback-portals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craft-io/openapi/craft-io-feedback-portals-api-openapi.yml
- filename: craft-io-introspection-api-openapi.yml
  format: yaml
  label: Craft.io Introspection API
  slug: craft-io-introspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craft-io/openapi/craft-io-introspection-api-openapi.yml
- filename: craft-io-portfolios-api-openapi.yml
  format: yaml
  label: Craft.io Portfolios API
  slug: craft-io-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craft-io/openapi/craft-io-portfolios-api-openapi.yml
- filename: craft-io-work-items-and-okrs-api-openapi.yml
  format: yaml
  label: Craft.io Work Items and OKRs API
  slug: craft-io-work-items-and-okrs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craft-io/openapi/craft-io-work-items-and-okrs-api-openapi.yml
- filename: craft-io-workspaces-api-openapi.yml
  format: yaml
  label: Craft.io Workspaces API
  slug: craft-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craft-io/openapi/craft-io-workspaces-api-openapi.yml
- filename: craft-io-views-api-openapi.yml
  format: yaml
  label: Craft.io Views API
  slug: craft-io-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craft-io/openapi/craft-io-views-api-openapi.yml
consequence_counts:
  read: 33
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Craft.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 58
overview: 'Craft.io exposes 58 API operations that an AI agent could call, of which 25 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 33 read and 25 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Craft.io
provider_slug: craft-io
slug: craft-io-agentic-access
source_filename: craft-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/craft-io-feedback-items-api-openapi.yml, openapi/craft-io-feedback-portals-api-openapi.yml,\n  openapi/craft-io-introspection-api-openapi.yml, openapi/craft-io-portfolios-api-openapi.yml,\n  openapi/craft-io-views-api-openapi.yml, openapi/craft-io-work-items-and-okrs-api-openapi.yml,\n  openapi/craft-io-workspaces-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 58\n  by_action_class:\n    connected: 33\n    acting: 25\n  by_consequence:\n    read: 33\n    write: 25\n  human_in_the_loop_required: 0\noperations:\n- path: /feedback_portal/{portalId}/feedback_items\n  method: get\n  operationId: GetIdeas\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - read:feedback:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback_item/{ideaId}\n  method: get\n  operationId: GetIdea\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:feedback:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback_item/{feedbackItemId}/connect\n  method: post\n  operationId: ConnectFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:feedback:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feedback_item/{feedbackItemId}/disconnect\n  method: post\n  operationId: DisconnectFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - write:feedback:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feedback_item/{feedbackItemId}/promote\n  method: post\n  operationId: PromoteFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:feedback:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feedback_item/{feedbackItemId}\n  method: patch\n  operationId: UpdateFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:feedback:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /feedback_item/{feedbackItemId}/comment\n  method: post\n  operationId: AddFeedbackComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:feedback:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feedback_items/bulk\n  method: post\n  operationId: UpdateFeedbackBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:feedback:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feedback_items/connections/bulk\n  method: post\n  operationId: ManageConnectionsBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - write:feedback:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feedback_portal/{portalId}/companies\n  method: get\n  operationId: GetPortalCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:feedback:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback_portal/{portalId}/plain_feedback\n  method: post\n  operationId: PostPlainIdea\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:feedback:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feedback_portal/{portalId}/feedback\n  method:\
  \ post\n  operationId: PostIdea\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:feedback:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feedback_portal/{portalId}/attachment\n  method: post\n  operationId: PostAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:feedback:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feedback_portals/{accountId}\n  method: get\n  operationId: GetPortals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:feedback:craft\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /feedback_portals\n  method: get\n  operationId: GetPortalsExtended\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:feedback:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback_portal/{portalId}/categories\n  method: get\n  operationId: GetCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:feedback:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback_portal/{portalId}/importances\n  method: get\n  operationId: GetImportances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:feedback:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback_portal/{portalId}/custom_fields\n  method: get\n  operationId: GetCustomFields\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - read:feedback:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback_portal/{portalId}/widget/{widgetId}/config\n  method: get\n  operationId: GetWidgetConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:feedback:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback_portal/{portalId}/widget/{widgetId}/events\n  method: post\n  operationId: PostWidgetEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:feedback:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feedback_portal/{portalId}/forms\n  method: get\n  operationId: GetForms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    scope:\n    - read:feedback:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/api-key\n  method: get\n  operationId: GetMyApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolios/{accountId}\n  method: get\n  operationId: GetPortfolios\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:portfolios:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio/{portfolioId}/portfolio_fields\n  method: get\n  operationId: GetPortfolioCustomFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:portfolios:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio/{portfolioId}/terminology\n  method: get\n  operationId: GetPortfolioTerminology\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:portfolios:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio/{portfolioId}/statuses\n  method: get\n  operationId: GetPortfolioStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:portfolios:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{workspaceId}/views\n  method: get\n  operationId: ListWorkspaceViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:workspace-meta:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{workspaceId}/views\n  method: post\n  operationId: CreateWorkspaceView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - read:workspace-meta:craft\n    - write:items:craft\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspace/{workspaceId}/views/{viewId}\n  method: get\n  operationId: GetWorkspaceView\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:workspace-meta:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{workspaceId}/views/{viewId}\n  method: patch\n  operationId: UpdateWorkspaceView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - read:workspace-meta:craft\n    - write:items:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspace/{workspaceId}/views/{viewId}\n  method: delete\n  operationId: DeleteWorkspaceView\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - delete:items:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspace/{workspaceId}/view\n  method: get\n  operationId: FindWorkspaceView\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:workspace-meta:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio/{portfolioId}/views\n  method: get\n  operationId: ListPortfolioViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:portfolios:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio/{portfolioId}/views\n  method: post\n  operationId: CreatePortfolioView\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - read:portfolios:craft\n    - write:portfolios:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portfolio/{portfolioId}/views/{viewId}\n  method: get\n  operationId: GetPortfolioView\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:portfolios:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio/{portfolioId}/views/{viewId}\n  method: patch\n  operationId: UpdatePortfolioView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - read:portfolios:craft\n    - write:portfolios:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /portfolio/{portfolioId}/views/{viewId}\n  method: delete\n  operationId: DeletePortfolioView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - delete:portfolios:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portfolio/{portfolioId}/view\n  method: get\n  operationId: FindPortfolioView\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:portfolios:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /item/{itemId}\n  method: get\n  operationId: GetItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:items:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /item/{itemId}\n\
  \  method: delete\n  operationId: DeleteItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - delete:items:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /item/{itemId}/flat\n  method: get\n  operationId: GetItemFlat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:items:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{workspaceId}/items\n  method: get\n  operationId: GetItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:items:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{workspaceId}/items/flat\n  method: get\n  operationId: GetItemsFlat\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:items:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio_item/{itemId}\n  method: get\n  operationId: GetInitiative\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:portfolios:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio_item/{itemId}\n  method: delete\n  operationId: DeletePortfolioItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - delete:portfolios:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portfolio/{portfolioId}/items\n  method: get\n  operationId: GetInitiatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - read:portfolios:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /item\n  method: post\n  operationId: CreateItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:items:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /item\n  method: put\n  operationId: UpdateItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:items:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /item/{itemId}/comment\n  method: post\n  operationId: AddItemComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - write:items:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /item/{itemId}/dependency\n  method: post\n  operationId: ManageItemDependency\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:items:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /items\n  method: post\n  operationId: CreateItemsBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:items:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /items\n  method: put\n  operationId: UpdateItemsBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:items:craft\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{accountId}\n  method: get\n  operationId: GetWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:workspace-meta:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces\n  method: get\n  operationId: GetWorkspacesByKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:workspace-meta:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{workspaceId}/custom_fields\n  method: get\n  operationId: GetCustomFields\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:workspace-meta:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{workspaceId}/terminology\n  method: get\n  operationId: GetTerminology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:workspace-meta:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{workspaceId}/statuses\n  method: get\n  operationId: GetWorkspaceStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:workspace-meta:craft\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{workspaceId}/capacity\n  method: get\n  operationId: GetWorkspaceCapacity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:workspace-meta:craft\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/craft-io/agentic-access/craft-io-agentic-access.yml
summary_line: 58 operations · 25 acting
tags:
- Product Management
- Roadmaps
- OKRs
- Backlog
- Feedback
- Portfolio
- Specification
---
