---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 36
api_specs:
- filename: arketa-classes-api-openapi.yml
  format: yaml
  label: Arketa Classes API
  slug: arketa-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-classes-api-openapi.yml
- filename: arketa-clients-api-openapi.yml
  format: yaml
  label: Arketa Clients API
  slug: arketa-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-clients-api-openapi.yml
- filename: arketa-content-api-openapi.yml
  format: yaml
  label: Arketa Content API
  slug: arketa-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-content-api-openapi.yml
- filename: arketa-discovery-api-openapi.yml
  format: yaml
  label: Arketa Discovery API
  slug: arketa-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-discovery-api-openapi.yml
- filename: arketa-locations-api-openapi.yml
  format: yaml
  label: Arketa Locations API
  slug: arketa-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-locations-api-openapi.yml
- filename: arketa-markdown-mirrors-api-openapi.yml
  format: yaml
  label: Arketa Markdown mirrors API
  slug: arketa-markdown-mirrors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-markdown-mirrors-api-openapi.yml
- filename: arketa-partner-api-api-openapi.yml
  format: yaml
  label: Arketa Partner API
  slug: arketa-partner-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-partner-api-api-openapi.yml
- filename: arketa-purchases-api-openapi.yml
  format: yaml
  label: Arketa Purchases API
  slug: arketa-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-purchases-api-openapi.yml
- filename: arketa-referrals-api-openapi.yml
  format: yaml
  label: Arketa Referrals API
  slug: arketa-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-referrals-api-openapi.yml
- filename: arketa-reservations-api-openapi.yml
  format: yaml
  label: Arketa Reservations API
  slug: arketa-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-reservations-api-openapi.yml
- filename: arketa-rooms-api-openapi.yml
  format: yaml
  label: Arketa Rooms API
  slug: arketa-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-rooms-api-openapi.yml
- filename: arketa-graph-ql-api-openapi.yml
  format: yaml
  label: Arketa Graph QL API
  slug: arketa-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-graph-ql-api-openapi.yml
consequence_counts:
  read: 36
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Arketa Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 42
overview: 'Arketa exposes 42 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 36 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Arketa
provider_slug: arketa
slug: arketa-agentic-access
source_filename: arketa-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/arketa-partner-openapi.yml, openapi/arketa-website-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    connected: 36\n    acting: 6\n  by_consequence:\n    read: 36\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /{partnerId}/locations\n  method: get\n  operationId: getPartnerLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{partnerId}/locations/{locationId}/rooms\n  method: get\n  operationId: getLocationRooms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /{partnerId}/classes\n  method: get\n  operationId: getPartnerClasses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{partnerId}/classes/{classId}\n  method: get\n  operationId: getPartnerClass\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{partnerId}/classes/{classId}/reservations\n  method: get\n  operationId: getClassReservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{partnerId}/classes/{classId}/reservations\n  method: post\n  operationId: createReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{partnerId}/classes/{classId}/reservations/{reservationId}\n  method: put\n  operationId: cancelReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{partnerId}/classes/{classId}/reservations/{reservationId}/check-in\n  method: post\n  operationId: checkInReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{partnerId}/clients\n  method: get\n  operationId: getPartnerClients\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{partnerId}/clients/{clientId}\n  method: get\n  operationId: getPartnerClient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{partnerId}/purchases\n  method: get\n  operationId: getPartnerPurchases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{partnerId}/referrals\n  method: get\n  operationId: getPartnerReferrals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: getLlmsFullTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId: getSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blog/feed.xml\n  method: get\n  operationId: getBlogFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developers\n  method: get\n  operationId: getDeveloperDocs\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /index.md\n  method: get\n  operationId: getHomepageMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{slug}.md\n  method: get\n  operationId: getPageMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{parent}/{slug}.md\n  method: get\n  operationId: getNestedPageMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blog/{slug}.md\n  method: get\n  operationId: getBlogPostMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/blog/posts\n\
  \  method: get\n  operationId: listBlogPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/blog-posts\n  method: get\n  operationId: queryBlogPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/blog-posts/{id}\n  method: get\n  operationId: getBlogPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pages\n  method: get\n  operationId: queryPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pages/{id}\n  method: get\n  operationId: getPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /api/blog-categories\n  method: get\n  operationId: listBlogCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/authors\n  method: get\n  operationId: listAuthors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/graphql\n  method: post\n  operationId: queryGraphql\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{partnerId}/locations\n  method: get\n  operationId: getPartnerLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{partnerId}/locations/{locationId}/rooms\n  method: get\n  operationId:\
  \ getLocationRooms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{partnerId}/classes\n  method: get\n  operationId: getPartnerClasses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{partnerId}/classes/{classId}\n  method: get\n  operationId: getPartnerClass\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{partnerId}/classes/{classId}/reservations\n  method: get\n  operationId: getClassReservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{partnerId}/classes/{classId}/reservations\n  method: post\n  operationId: createReservation\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{partnerId}/classes/{classId}/reservations/{reservationId}\n  method: put\n  operationId: cancelReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{partnerId}/classes/{classId}/reservations/{reservationId}/check-in\n  method: post\n  operationId: checkInReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /{partnerId}/clients\n  method: get\n  operationId: getPartnerClients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{partnerId}/clients/{clientId}\n  method: get\n  operationId: getPartnerClient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{partnerId}/purchases\n  method: get\n  operationId: getPartnerPurchases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{partnerId}/referrals\n  method: get\n  operationId: getPartnerReferrals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/arketa/agentic-access/arketa-agentic-access.yml
summary_line: 42 operations · 6 acting
tags:
- Company
- Fitness
- Wellness
- Studio Management
- Booking
- Payments
- Scheduling
- Marketing Automation
- MCP
---
