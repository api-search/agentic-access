---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 12
api_specs:
- filename: vakantio-de-auth-api-openapi.yml
  format: yaml
  label: Vakantio Auth API
  slug: vakantio-de-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-auth-api-openapi.yml
- filename: vakantio-de-blog-api-openapi.yml
  format: yaml
  label: Vakantio Blog API
  slug: vakantio-de-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-blog-api-openapi.yml
- filename: vakantio-de-destination-api-openapi.yml
  format: yaml
  label: Vakantio Destination API
  slug: vakantio-de-destination-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-destination-api-openapi.yml
- filename: vakantio-de-destinations-api-openapi.yml
  format: yaml
  label: Vakantio Destinations API
  slug: vakantio-de-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-destinations-api-openapi.yml
- filename: vakantio-de-like-post-api-openapi.yml
  format: yaml
  label: Vakantio Like Post API
  slug: vakantio-de-like-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-like-post-api-openapi.yml
- filename: vakantio-de-mcp-api-openapi.yml
  format: yaml
  label: Vakantio MCP API
  slug: vakantio-de-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-mcp-api-openapi.yml
- filename: vakantio-de-posts-api-openapi.yml
  format: yaml
  label: Vakantio Posts API
  slug: vakantio-de-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-posts-api-openapi.yml
- filename: vakantio-de-search-api-openapi.yml
  format: yaml
  label: Vakantio Search API
  slug: vakantio-de-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-search-api-openapi.yml
- filename: vakantio-de-user-api-openapi.yml
  format: yaml
  label: Vakantio User API
  slug: vakantio-de-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-user-api-openapi.yml
consequence_counts:
  read: 12
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vakantio Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Vakantio exposes 18 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vakantio
provider_slug: vakantio-de
slug: vakantio-de-agentic-access
source_filename: vakantio-de-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/vakantio-de-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 12\n    acting: 6\n  by_consequence:\n    read: 12\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/geo\n  method: get\n  operationId: listPostsGeo\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blog/post\n  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - vakantio:full\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blog/post\n  method: post\n  operationId: createOrUpdatePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - vakantio:full\n- path: /blog/post/state\n  method: post\n  operationId: changePostState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - vakantio:full\n- path: /like-post\n  method: post\n  operationId: likePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - vakantio:full\n- path: /blog\n  method: get\n  operationId: getBlog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blog/posts\n  method: get\n  operationId: listBlogPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blog/drafts\n  method: get\n  operationId: listBlogDrafts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - vakantio:full\n- path: /blog/stats\n  method: get\n  operationId: getBlogStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - vakantio:full\n- path: /destinations\n  method: get\n  operationId: listDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destination/{destinationId}\n  method: get\n  operationId: getDestination\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blog/{blogPath}/trips\n  method: get\n  operationId: listTrips\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user\n  method: get\n  operationId: getCurrentUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - vakantio:full\n- path: /auth/device/code\n  method: post\n  operationId: startDeviceAuthorization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/device/token\n  method: post\n  operationId: pollDeviceToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - vakantio:full\n"
source_yaml_url: https://artifacts.apis.io/vakantio-de/agentic-access/vakantio-de-agentic-access.yml
summary_line: 18 operations · 6 acting
tags:
- Company
---
