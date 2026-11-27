---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 24
api_specs:
- filename: amazon-outposts-catalog-api-openapi.yml
  format: yaml
  label: Amazon Outposts Catalog API
  slug: amazon-outposts-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-catalog-api-openapi.yml
- filename: amazon-outposts-connections-api-openapi.yml
  format: yaml
  label: Amazon Outposts Connections API
  slug: amazon-outposts-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-connections-api-openapi.yml
- filename: amazon-outposts-list-orders-api-openapi.yml
  format: yaml
  label: Amazon Outposts List Orders API
  slug: amazon-outposts-list-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-list-orders-api-openapi.yml
- filename: amazon-outposts-orders-api-openapi.yml
  format: yaml
  label: Amazon Outposts Orders API
  slug: amazon-outposts-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-orders-api-openapi.yml
- filename: amazon-outposts-outposts-api-openapi.yml
  format: yaml
  label: Amazon Outposts API
  slug: amazon-outposts-outposts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-outposts-api-openapi.yml
- filename: amazon-outposts-sites-api-openapi.yml
  format: yaml
  label: Amazon Outposts Sites API
  slug: amazon-outposts-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-sites-api-openapi.yml
- filename: amazon-outposts-tags-api-openapi.yml
  format: yaml
  label: Amazon Outposts Tags API
  slug: amazon-outposts-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-tags-api-openapi.yml
- filename: amazon-outposts-capacity-api-openapi.yml
  format: yaml
  label: Amazon Outposts Outposts Capacity API
  slug: amazon-outposts-capacity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-capacity-api-openapi.yml
- filename: amazon-outposts-operations-api-openapi.yml
  format: yaml
  label: Amazon Outposts Outposts Operations API
  slug: amazon-outposts-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-operations-api-openapi.yml
- filename: amazon-outposts-quotes-api-openapi.yml
  format: yaml
  label: Amazon Outposts Outposts Quotes API
  slug: amazon-outposts-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-quotes-api-openapi.yml
- filename: amazon-outposts-s3outposts-api-openapi.yml
  format: yaml
  label: Amazon Outposts Outposts S3Outposts API
  slug: amazon-outposts-s3outposts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-s3outposts-api-openapi.yml
consequence_counts:
  physical: 2
  read: 24
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Outposts Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{OrderId}/cancel
operation_count: 45
overview: 'Amazon Outposts exposes 45 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 19 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Outposts
provider_slug: amazon-outposts
slug: amazon-outposts-agentic-access
source_filename: amazon-outposts-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-outposts-capacity-api-openapi.yml, openapi/amazon-outposts-catalog-api-openapi.yml,\n  openapi/amazon-outposts-connections-api-openapi.yml, openapi/amazon-outposts-list-orders-api-openapi.yml,\n  openapi/amazon-outposts-operations-api-openapi.yml, openapi/amazon-outposts-orders-api-openapi.yml,\n  openapi/amazon-outposts-outposts-api-openapi.yml, openapi/amazon-outposts-quotes-api-openapi.yml,\n  openapi/amazon-outposts-sites-api-openapi.yml, openapi/amazon-outposts-tags-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    acting: 21\n    connected: 24\n  by_consequence:\n    write: 19\n    read: 24\n    physical: 2\n  human_in_the_loop_required:\
  \ 0\noperations:\n- path: /outposts/{OutpostIdentifier}/capacity/{CapacityTaskId}\n  method: post\n  operationId: CancelCapacityTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outposts/{OutpostIdentifier}/capacity/{CapacityTaskId}\n  method: get\n  operationId: GetCapacityTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capacity/tasks\n  method: get\n  operationId: ListCapacityTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outposts/{OutpostIdentifier}/capacity\n  method: post\n  operationId: StartCapacityTask\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /catalog/item/{CatalogItemId}\n  method: get\n  operationId: GetCatalogItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/items\n  method: get\n  operationId: ListCatalogItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/{ConnectionId}\n  method: get\n  operationId: GetConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections\n  method: post\n  operationId: StartConnection\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /list-orders\n  method: get\n  operationId: ListOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{OrderId}/cancel\n  method: post\n  operationId: CancelOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outposts/{OutpostId}/privateConnectivity\n  method: post\n  operationId: CreatePrivateConnectivityConfig\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outposts/{OutpostId}/privateConnectivity\n  method: get\n  operationId: GetPrivateConnectivityConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /renewals\n  method: post\n  operationId: CreateRenewal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outpost/{OutpostIdentifier}/billing-information\n  method: get\n  operationId: GetOutpostBillingInformation\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outposts/{OutpostId}/instanceTypes\n  method: get\n  operationId: GetOutpostInstanceTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instanceTypes\n  method: get\n  operationId: ListOrderableInstanceTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outposts/{OutpostIdentifier}/supportedInstanceTypes\n  method: get\n  operationId: GetOutpostSupportedInstanceTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outpost/{OutpostIdentifier}/renewal-pricing\n  method: get\n  operationId: GetRenewalPricing\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{SiteId}/address\n  method: get\n  operationId: GetSiteAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{SiteId}/address\n  method: put\n  operationId: UpdateSiteAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outposts/{OutpostIdentifier}/assetInstances\n  method: get\n  operationId: ListAssetInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outposts/{OutpostIdentifier}/assets\n\
  \  method: get\n  operationId: ListAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outposts/{OutpostIdentifier}/capacity/{CapacityTaskId}/blockingInstances\n  method: get\n  operationId: ListBlockingInstancesForCapacityTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outposts/{OutpostIdentifier}/decommission\n  method: post\n  operationId: StartOutpostDecommission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{SiteId}/rackPhysicalProperties\n  method: patch\n  operationId: UpdateSiteRackPhysicalProperties\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: post\n  operationId: CreateOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{OrderId}\n  method: get\n  operationId: GetOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outposts\n  method: post\n  operationId: CreateOutpost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outposts\n  method: get\n  operationId: ListOutposts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outposts/{OutpostId}\n  method: delete\n  operationId: DeleteOutpost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outposts/{OutpostId}\n  method: get\n  operationId: GetOutpost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outposts/{OutpostId}\n\
  \  method: patch\n  operationId: UpdateOutpost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quotes\n  method: post\n  operationId: CreateQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quotes\n  method: get\n  operationId: ListQuotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes/{QuoteIdentifier}\n  method: delete\n  operationId: DeleteQuote\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quotes/{QuoteIdentifier}\n  method: get\n  operationId: GetQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes/{QuoteIdentifier}\n  method: patch\n  operationId: UpdateQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites\n  method: post\n  operationId: CreateSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites\n  method: get\n  operationId: ListSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{SiteId}\n  method: delete\n  operationId: DeleteSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{SiteId}\n  method: get\n  operationId: GetSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{SiteId}\n  method: patch\n  operationId: UpdateSite\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{ResourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{ResourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{ResourceArn}\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-outposts/agentic-access/amazon-outposts-agentic-access.yml
summary_line: 45 operations · 21 acting
tags:
- Amazon Web Services
- Edge Computing
- Hybrid Cloud
- Infrastructure
- On-Premises
---
